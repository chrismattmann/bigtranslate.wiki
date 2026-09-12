# Architecture

BigTranslate is a [RADiX](https://github.com/chrismattmann/mnemosyne/wiki/RADiX-Powered-By-OODT)
deployment of [Mnemosyne](https://github.com/chrismattmann/mnemosyne). TSV goes
in on the left, a searchable English index and the provenance of how it got
there come out on the right, and [Gloss](Gloss) reads both.

```mermaid
flowchart LR
    subgraph IN[" "]
        direction TB
        TSV["<b>TSV corpus</b><br/>5,612 files<br/>119.4M rows<br/>2.1M distinct jobs<br/><i>Spanish</i>"]
    end

    subgraph MN["Mnemosyne — the managers"]
        direction TB
        CRAWL["Crawler<br/><i>catalogues each TSV</i>"]
        FM["File Manager<br/><i>products + metadata</i>"]
        WM["Workflow Manager<br/><i>W2 engine, conditions</i>"]
        RM["Resource Manager<br/><i>queues: managers,<br/>translate, conditions</i>"]
        CRAWL --> FM
        FM -.->|"EmploymentStringChunkIngest"| WM
        WM <--> RM
    end

    subgraph RUN["Where the work runs"]
        direction TB
        LOCAL["<b>Local mode</b><br/>WORKFLOW_RUNNER=local<br/><i>tasks run in the manager's<br/>own threads</i>"]
        DIST["<b>Distributed mode</b><br/>WORKFLOW_RUNNER=resource<br/><i>tasks go to the Resource<br/>Manager, which hands them<br/>to a node's batch stub</i>"]
        N1["Node: manager<br/><i>batch stub :2001</i><br/><i>pantogloss serve</i>"]
        N2["Node: GPU box<br/><i>batch stub :2001</i><br/><i>pantogloss serve</i>"]
        DIST --> N1
        DIST --> N2
    end

    subgraph OUT[" "]
        direction TB
        SOLR[("<b>Solr</b><br/>119,453,210 docs<br/><i>English, searchable</i>")]
        PROV[("<b>Provenance</b><br/>File Manager catalogue<br/>workflow instances<br/>translations.sqlite")]
    end

    GLOSS["<b>Gloss</b><br/><i>Vue 3 + D3 at /gloss/</i><br/>Map · Table · Facets · Analytics"]
    OPSUI["<b>OPSUI</b><br/><i>workflow and product browser</i>"]

    TSV --> CRAWL
    RM --> LOCAL
    RM --> DIST
    N1 --> SOLR
    N2 -.->|"translated chunks<br/>back to the manager"| N1
    WM --> PROV
    FM --> PROV
    SOLR --> GLOSS
    PROV --> GLOSS
    PROV --> OPSUI
    GLOSS -.->|"Translate / Reset<br/>runs bin/bigtranslate"| CRAWL

    classDef data fill:#e8f0fb,stroke:#4e79a7,stroke-width:2px
    classDef ui fill:#eef7ee,stroke:#59a14f,stroke-width:2px
    classDef svc fill:#fff6e8,stroke:#e1a03c,stroke-width:1.5px
    class TSV,SOLR,PROV data
    class GLOSS,OPSUI ui
    class CRAWL,FM,WM,RM,N1,N2 svc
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
    W["Workflow Manager<br/><i>has a task to run</i>"]
    W -->|"local"| T1["run it here,<br/>in a thread"]
    W -->|"resource"| RM["Resource Manager"]
    RM -->|"queue: translate"| S1["batch stub, node A"]
    RM -->|"queue: translate"| S2["batch stub, node B"]
    RM -->|"queue: managers"| S0["batch stub, manager<br/><i>extract and join only</i>"]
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
