# Architecture

BigTranslate is a [RADiX](https://github.com/chrismattmann/mnemosyne/wiki/RADiX-Powered-By-OODT)
deployment of [Mnemosyne](https://github.com/chrismattmann/mnemosyne). TSV goes
in at the top; a searchable English index and the provenance of how it got
there come out at the bottom, and [Gloss](Gloss) reads both.

```mermaid
flowchart TB
    TSV["TSV corpus<br/>119.4M rows, Spanish"]
    MGR["Mnemosyne managers<br/>crawl · workflow · resources"]
    WORK["The work<br/>extract · translate · join"]
    SOLR[("Solr<br/>119.4M English docs")]
    PROV[("Provenance<br/>catalogue · instances · translations")]
    GLOSS["Gloss<br/>map · table · facets · analytics"]

    TSV --> MGR
    MGR --> WORK
    WORK --> SOLR
    MGR --> PROV
    WORK --> PROV
    SOLR --> GLOSS
    PROV --> GLOSS
    GLOSS -.->|"Translate button"| MGR

    classDef data fill:#e8f0fb,stroke:#4e79a7,stroke-width:2px
    classDef ui fill:#eef7ee,stroke:#59a14f,stroke-width:2px
    classDef svc fill:#fff6e8,stroke:#e1a03c,stroke-width:2px
    class TSV,SOLR,PROV data
    class GLOSS ui
    class MGR,WORK svc
```

Gloss reads the index for content and the provenance for run state, and its
Translate button starts the same run the command line does.

The managers and the nodes, in more detail:

```mermaid
flowchart TB
    CRAWL["Crawler"]
    FM["File Manager"]
    WM["Workflow Manager"]
    RM["Resource Manager"]
    STUB["Batch stub :2001<br/>one per node"]
    PG["pantogloss serve<br/>one per node"]

    CRAWL -->|"catalogues each TSV"| FM
    FM -->|"chunk ingest events"| WM
    WM -->|"submits a task"| RM
    RM -->|"picks a node by queue"| STUB
    STUB -->|"runs the stage"| PG

    classDef svc fill:#fff6e8,stroke:#e1a03c,stroke-width:2px
    class CRAWL,FM,WM,RM,STUB,PG svc
```

## What each piece does

| | |
| --- | --- |
| **Crawler** | Walks the TSV directory and catalogues each file as an `EmploymentJobAggregatesTsv` product. Nothing is translated here. |
| **File Manager** | Holds products and their metadata. The extract reads the catalogue rather than the directory, so a re-run sees exactly what was ingested. |
| **Workflow Manager** | Runs the three W2 stages and the conditions that gate them. See [Pipeline](Pipeline). |
| **Resource Manager** | Decides which machine runs a task, from a queue. `managers` is the manager's own node only, because extract reads the corpus disk and join writes the Solr index. `translate` is every node. `conditions` is a separate node id on the manager so gating traffic cannot exhaust the slots the work needs. |
| **Batch stub** | A small server on each node, port `2001`. The Resource Manager hands it a task; it instantiates and runs it. Every node needs the same deployment at the same absolute path, because the stub builds the task from the same policy files. |
| **Pantogloss** | The translation service, `pantogloss serve`, one per node. Local TensorFlow/Keras — no hosted API. `--device cpu` or `gpu`. |
| **Solr** | The output. One document per posting-day: 119.4M rows over 2.1M distinct jobs. |
| **Gloss** | The GUI. Reads Solr for content and the managers for run state. Its Translate button runs the same `bin/bigtranslate translate` the CLI does. |

## Local or distributed

One setting, in `conf/site.sh`:

```sh
export WORKFLOW_RUNNER=resource   # or: local
```

**Local** runs each task in the Workflow Manager's own thread pool. One
machine, nothing to provision, and the translate stage is as fast as that
machine.

**Distributed** submits each task to the Resource Manager, which gives it to a
node with capacity in the task's queue. `bin/bigtranslate translate` is the
same command either way; what changes is where the translate tasks land.

```mermaid
flowchart TB
    W["Workflow Manager<br/>has a task to run"]
    T1["run it here, in a thread"]
    RM["Resource Manager"]
    S0["manager node<br/>extract and join"]
    S1["node A"]
    S2["node B"]

    W -->|"local"| T1
    W -->|"resource"| RM
    RM -->|"queue: managers"| S0
    RM -->|"queue: translate"| S1
    RM -->|"queue: translate"| S2
```

Adding a node is a line in `conf/nodes.conf` and then:

```bash
bin/bt-cluster policy                       # write nodes.xml and the queue map
bin/bt-cluster deploy --node gpu --pantogloss ~/git/pantogloss
bin/bt-cluster stage  --node gpu            # conf, scripts, policy, chunks
bin/bt-cluster start  --node gpu            # batch stub and translation service
bin/oodt restart                            # so the Resource Manager reads the new policy
```

Chunks are copied to each node before any translate task exists, and each
node's manifest is recorded. The `ChunkStaged` condition holds a chunk's
translate task until the node that would run it actually has the file.

## Provenance

Three things record what happened, and they answer different questions:

- **The File Manager catalogue** — which products exist, where they came from,
  and what metadata each carries. `EmploymentJobAggregatesTsv` for the input,
  `EmploymentStringChunk` for the extract's output, `EmploymentTranslatedChunk`
  for the translations, `EmploymentIndexedShard` for the join.
- **Workflow instances** — every task and condition that ran, its state, when
  it started and finished, and the metadata it was given. Browsable in
  [OPSUI](Interacting-with-BigTranslate).
- **`data/translations.sqlite`** — the source string and its English, one row
  per distinct string, with a record of how many chunks went into it.

The chunk counts are what let a stage know the one before it is finished:
`TranslationsSettled` passes when the translated chunk count reaches the
extracted chunk count, which is a fact in the catalogue rather than a timer.

## Ports

Defaults, all movable in `conf/site.sh`:

| Service | Default |
| --- | --- |
| File Manager | `9000` |
| Workflow Manager | `9001` |
| Resource Manager | `9002` |
| Tomcat (Gloss, OPSUI) | `8080` |
| Solr | `8983` |
| Batch stub, per node | `2001` |

Set the **ports** and `BIGTRANSLATE_HOST`; the URLs are worked out from them
once, in `bin/setenv.sh`. Two machines sharing a port do not fail loudly — the
second one's clients talk to the first one's services.
