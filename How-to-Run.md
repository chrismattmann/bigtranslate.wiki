# How to Run

`$BIGTRANSLATE_HOME` is the unpacked distribution from
[Installation](Installation). Point it at a directory of TSV files with the
shape the deployment is configured to read — see
[The Employment Dataset](Employment-Dataset) for what that means.

## Start the services

```bash
$BIGTRANSLATE_HOME/bin/oodt start
```

Wait until File Manager (`9000`), Workflow (`9001`), Resource Manager (`9002`),
Tomcat (`8080`) and Solr (`8983`) are up. A running manager answers
`Method GET not implemented (try POST)` on a browser request — that is a
manager, not an error.

Ports move in `conf/site.sh`; see [Architecture](Architecture#ports).

## Translate

```bash
$BIGTRANSLATE_HOME/bin/bigtranslate translate $HOME/corpus
```

Or open [http://localhost:8080/gloss/](http://localhost:8080/gloss/), paste the
directory into the control bar and press **Translate**. Both run the same
command. [Gloss](Gloss) then shows the run as it goes.

Skip names in the tree:

```bash
$BIGTRANSLATE_HOME/bin/bigtranslate translate --exclude .git $HOME/corpus
```

### What that does

1. **Crawls** the directory, cataloguing each TSV in the File Manager.
2. **Sends `EmploymentCorpusReady`**, which starts the extract.
3. **Extract** reads the catalogued corpus once and writes length-sorted chunks
   of distinct translatable strings.
4. **Translate** runs one workflow instance per chunk — locally, or across
   nodes if `WORKFLOW_RUNNER=resource`.
5. **Join** folds the translations into one table, re-reads the corpus, and
   posts English documents to Solr in shards.

[Pipeline](Pipeline) has the full data flow and what each stage reads and
writes.

The command waits for the workflow to drain and then says so. Interrupting it
leaves the run going in the Workflow Manager — the marker stays up on purpose,
because the translation really is still happening.

## Before it will start

`bigtranslate translate` refuses early rather than half-way:

- the path exists, is a directory, is readable, and holds `.tsv` files
- **the TSVs have the column count `conf/colheaders.txt` names.** The files are
  headerless and columns are read by position, so unrelated TSVs would be
  translated in whatever the salary and title positions happened to hold, and
  the run would look completely successful
- `pantogloss` imports in the interpreter the PGE will use

## Distributed

One line in `conf/site.sh`:

```sh
export WORKFLOW_RUNNER=resource
```

and a node list in `conf/nodes.conf`. Then:

```bash
bin/bt-cluster policy      # nodes.xml and the queue map
bin/bt-cluster deploy      # BigTranslate and its python env, on each node
bin/bt-cluster stage       # conf, scripts, policy
bin/bt-cluster start       # batch stub and translation service
bin/bt-cluster preflight   # what is actually listening, per node
bin/oodt restart           # so the Resource Manager reads the new policy
```

`bt-cluster status` says what is up. [Architecture](Architecture) explains the
queues and why extract and join stay on the manager.

## Watching it

| | |
| --- | --- |
| [Gloss](Gloss) | progress, the map filling, and [Analytics](Analytics) when it is done |
| OPSUI | every workflow instance and its state |
| `data/gloss_output.log` | the driver's own log |
| `*/logs/` | per-service logs |
| `data/jobs/*/logs/` | per-task logs, which is where a PGE's own output goes |

## Stopping

```bash
$BIGTRANSLATE_HOME/bin/oodt stop
$BIGTRANSLATE_HOME/bin/bt-cluster stop     # if you started nodes
```

Next dataset: [Re-running](Re-running-BigTranslate).
