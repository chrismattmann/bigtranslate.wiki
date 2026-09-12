# Pipeline

Three stages, chained by what each one produces. This is the Workflow 2
(`PrioritizedQueueBasedWorkflowEngine`) pipeline: the run scales with chunks
rather than with files.

## Why it is shaped like this

Translating every cell of a 38GB corpus is **836 million** model calls.
Translating every *distinct* string is **2.3 million**. That 365x difference is
the whole design, and it is why there is an extract stage at all: deduplicate
globally first, translate once, join the answers back.

## The data flow

```mermaid
flowchart TB
    EV0(["event: <b>EmploymentCorpusReady</b><br/><i>sent by bin/bigtranslate after its crawl</i>"])

    subgraph S1["Stage 1 — Extract"]
        direction TB
        E["<b>Extract_Strings_Task</b><br/>bt-extract-strings<br/><i>queue: managers</i>"]
        EIN["<b>in</b> · the TSV corpus<br/>conf/colheaders.txt<br/>conf/translate.cols<br/>conf/encoding.txt"]
        EOUT["<b>out</b> · 458 chunk files<br/>2,286,371 distinct strings<br/><i>length sorted</i>"]
        EIN --> E --> EOUT
    end

    STAGE["<b>bt-cluster stage-chunks</b><br/><i>copy every chunk to every node,<br/>record what each node has</i>"]

    subgraph S2["Stage 2 — Translate · one instance per chunk"]
        direction TB
        C1{{"<b>ChunkStaged</b><br/><i>is this chunk on the node?</i>"}}
        T["<b>Translate_Chunk_Task</b><br/>bt-translate-chunk<br/><i>queue: translate</i>"]
        TIN["<b>in</b> · one chunk<br/>conf/glossary.es-en.tsv<br/>the pantogloss service"]
        TOUT["<b>out</b> · one translated chunk"]
        C1 -->|"yes"| T
        C1 -.->|"not yet — hold"| C1
        TIN --> T --> TOUT
    end

    subgraph S3["Stage 3 — Join and index"]
        direction TB
        C2{{"<b>TranslationsSettled</b><br/><i>translated chunks == extracted chunks?</i>"}}
        B["<b>bt-build-translation-db</b><br/><i>every chunk into one table</i>"]
        J["<b>Join_Index_Task</b><br/>bt-join-index, 4 shards<br/><i>queue: managers</i>"]
        JIN["<b>in</b> · the TSV corpus again<br/>data/translations.sqlite"]
        JOUT["<b>out</b> · 119,453,210 documents"]
        C2 -->|"yes"| B --> J
        C2 -.->|"not yet — hold"| C2
        JIN --> J --> JOUT
    end

    FM[("File Manager<br/><i>catalogue + provenance</i>")]
    SOLR[("Solr")]

    EV0 --> S1
    EOUT --> STAGE
    EOUT -->|"catalogued as<br/>EmploymentStringChunk"| FM
    FM -.->|"one EmploymentStringChunkIngest<br/>per chunk starts a translate"| S2
    STAGE --> C1
    TOUT -->|"catalogued as<br/>EmploymentTranslatedChunk"| FM
    FM --> C2
    JOUT --> SOLR

    classDef task fill:#fff6e8,stroke:#e1a03c,stroke-width:2px
    classDef io fill:#f4f6f8,stroke:#9aa5b1,stroke-width:1px
    classDef gate fill:#fdeeee,stroke:#d1615d,stroke-width:2px
    classDef store fill:#e8f0fb,stroke:#4e79a7,stroke-width:2px
    class E,T,J,B,STAGE task
    class EIN,EOUT,TIN,TOUT,JIN,JOUT io
    class C1,C2 gate
    class FM,SOLR store
```

## What actually happens, stage by stage

### Extract

Reads every TSV once. For each row it takes only the columns named in
`conf/translate.cols` — `salary`, `title`, `duration`, `start`, `applications`,
`jobtype` — and collects the **distinct** values across the whole corpus.

`department` is deliberately **not** in that list. It holds the administrative
department or province, and the model translates proper nouns: *Lima* came back
as *Five*, *Antioquia* as *Antioch*, *Valle* as *Valais*. Place names are the
one thing that has to survive unchanged, because every geographic question
groups by them.

The output is 458 chunk files, **sorted by string length**. That matters: a
batch of similar-length strings pads almost nothing, and padding is what a
transformer spends its time on.

Each chunk is catalogued, and each catalogue event starts one translate
workflow.

### Translate

One workflow instance per chunk, so 458 of them, each independent. A chunk
carries no state beyond its own output file, which is what lets any node take
any chunk.

Order of resolution for each string:

1. **The glossary** (`conf/glossary.es-en.tsv`) — authoritative overrides,
   consulted before the model. The model is inconsistent across casings of the
   same term: on one country-day it left *Inmediato* untranslated in 151 of 211
   records while rendering *inmediato* correctly.
2. **The untranslatable rule** — a value with fewer than four letters is not
   language. `"!"` came back as *"- I'm sorry."*; `"$ 12000 - $ 13000"` as
   *"Table 1"*; `"Sqe"` as *"& Left"*. These pass through unchanged.
3. **The model**, over HTTP to that node's `pantogloss serve`.

`ChunkStaged` gates each task: it holds until the node that would run it
actually has the chunk file. Without it a task can be scheduled onto a node
that has nothing to read.

### Join and index

`bt-build-translation-db` folds all 458 translated chunks into one SQLite
table — 2,286,371 rows, about 241MB, in eight seconds. Backed by a database
rather than a dict because eight shards each holding their own copy was three
and a half gigabytes of the same data.

`bt-join-index` then reads the **original corpus again**, replaces the
translatable cells with their English, and posts to Solr. Four shards in
parallel, about 6,000 documents a second each.

The join reads the corpus rather than the chunks because the chunks are
*distinct strings*, not rows — the row structure only exists in the original
files.

## The gates

Both conditions are re-asked until they pass; a condition that answers "not
yet" goes back in the queue rather than failing.

| Gate | Passes when | Why it exists |
| --- | --- | --- |
| `ChunkStaged` | the chunk file is on the node that would run the task | a translate task on a node with no chunk fails instantly and looks like a node that will not saturate |
| `TranslationsSettled` | `EmploymentTranslatedChunk` count reaches `EmploymentStringChunk` count | it used to wait for two minutes of quiet instead. On a 458-chunk run there were seventeen gaps of two minutes or more, the first with 155 chunks still to do |

## Timings from a full run

Two nodes — an M3 Mac on CPU and an RTX 3080 Ti — against 5,612 TSV files:

| Stage | Time | Produced |
| --- | --- | --- |
| Crawl | 10 min | 5,616 products catalogued |
| Extract | 11 min | 458 chunks, 2,286,371 distinct strings |
| Translate | 5 h 00 | ~1.5 chunks/min, 16 concurrent |
| Join | 1 h 24 | 119,453,210 documents, 0 skipped |

The GPU node carried about 85% of the translate throughput.

## Running it

See [How to Run](How-to-Run). One command does all of it:

```bash
bin/bigtranslate translate /path/to/tsv
```
