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
    EV(["event: EmploymentCorpusReady"])
    EX["1 · Extract<br/>458 chunks, 2.29M strings"]
    STG["stage chunks to every node"]
    G1{{"gate: ChunkStaged"}}
    TR["2 · Translate<br/>one instance per chunk"]
    G2{{"gate: TranslationsSettled"}}
    JN["3 · Join and index<br/>4 shards"]
    SOLR[("Solr<br/>119,453,210 docs")]

    EV --> EX --> STG --> G1 --> TR --> G2 --> JN --> SOLR

    classDef task fill:#fff6e8,stroke:#e1a03c,stroke-width:2px
    classDef gate fill:#fdeeee,stroke:#d1615d,stroke-width:2px
    classDef store fill:#e8f0fb,stroke:#4e79a7,stroke-width:2px
    class EX,TR,JN,STG task
    class G1,G2 gate
    class SOLR store
```

Each stage's input and output:

```mermaid
flowchart LR
    subgraph E["1 · Extract"]
        direction TB
        EI["the TSV corpus<br/>colheaders · translate.cols"]
        EO["458 chunk files<br/>length sorted"]
        EI --> EO
    end

    subgraph T["2 · Translate"]
        direction TB
        TI["one chunk<br/>glossary · pantogloss"]
        TO["one translated chunk"]
        TI --> TO
    end

    subgraph J["3 · Join"]
        direction TB
        JI["the corpus again<br/>translations.sqlite"]
        JO["119.4M documents"]
        JI --> JO
    end

    E --> T --> J

    classDef io fill:#f4f6f8,stroke:#9aa5b1,stroke-width:1px
    class EI,EO,TI,TO,JI,JO io
```

The File Manager is what chains them: the extract catalogues each chunk, and
each catalogue event starts one translate instance. The join's gate counts
catalogued translations against catalogued chunks, so a stage knows the one
before it finished from a fact rather than a timer.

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
