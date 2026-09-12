# Installation

Runtime: **JDK 21**, **Maven 3**, and a **Python between 3.10 and 3.12**.
A source build also needs **Node 18+** so Maven can compile [Gloss](Gloss),
the Vue 3 GUI. BigTranslate is a RADiX deployment of
[Mnemosyne](https://github.com/chrismattmann/mnemosyne) `1.11.0`. Do not mix
`org.apache.oodt:*` onto the classpath.

The Python ceiling is real: Pantogloss needs TensorFlow 2.18, which publishes
no wheels above 3.12. On a machine whose `python3` is newer, the install fails
with `No matching distribution found for tensorflow<2.19,>=2.18`.

You also need:

- a [Pantogloss](https://github.com/chrismattmann/pantogloss) checkout or wheel.
  The PGE runs `pantogloss-translatejson --offline`, so cache the
  `pantogloss-500-en` model on this machine first (see the Pantogloss README)

## Build and unpack

```bash
git clone https://github.com/chrismattmann/bigtranslate.git
cd bigtranslate
mvn clean install
mkdir -p ~/bigtranslate/deploy
tar -C ~/bigtranslate/deploy -xzf distribution/target/bigtranslate-distribution-0.1-bin.tar.gz
```

## Install the Python tools

Do this **after** unpacking — the setup script reads `requirements.txt` from the
deployment.

```bash
cd ~/bigtranslate/deploy
PANTOGLOSS_SOURCE=~/git/pantogloss bin/bigtranslate-setup
```

That creates `.venv` beside the services and installs Pantogloss into it.

Pantogloss is the only thing to install. The pipeline's own stages —
`bt-extract-strings`, `bt-translate-chunk`, `bt-join-index`,
`bt-build-translation-db` — import nothing outside the Python standard library,
and reach the translation over HTTP. `requirements.txt` is empty for that
reason.

ETLLib used to be installed here. `tsvtojson`, `repackage` and `poster` were
the W1 pipeline, removed in
[#98](https://github.com/chrismattmann/bigtranslate/pull/98); nothing calls
them now.

`PANTOGLOSS_SOURCE` takes a checkout, a wheel, or any pip specifier. It is
separate because Pantogloss is not published, and it must land in the
interpreter the PGE will use: `pantogloss-translatejson` runs under
`#!/usr/bin/env python3`, which takes whichever interpreter is first on
`PATH`.

The script prefers `python3.12` and works down through `3.11` and `3.10`. Set
`PYTHON` to choose a different one.

**Restart the services afterwards.** The tools are run by the PGE, which the
workflow manager starts, so it is the workflow manager's environment that needs
them — putting them on your own `PATH` does nothing. `bin/env.sh` adds
`$BIGTRANSLATE_HOME/.venv/bin` when the services start.

```bash
bin/oodt restart
```

`bin/bigtranslate translate` checks Pantogloss imports before it does
anything. Without that check a missing tool only ever showed up as
`command not found` inside a per-step log, while the workflow still reported
`FINISHED` — a run that looked successful and translated nothing.

The tarball must contain `bin/pantogloss-translatejson` (executable) and
`conf/glossary.es-en.tsv`. CI checks that.

## Solr

Solr is bundled. It runs as its own application on port 8983 with its own
Jetty, started and stopped by `bin/oodt` alongside everything else, and is no
longer a war inside BigTranslate's Tomcat.

That was forced rather than chosen: Solr deprecated the war in 5.x and removed
it in 6.0, so the 4.7.0 war BigTranslate used could not be moved forward. It
now ships Solr 10.

| | |
|---|---|
| `solr-server/` | the engine -- `bin/solr`, `server/`, its Jetty. Replaceable wholesale |
| `solr/` | the Solr home -- the `bigtranslate` core, its configuration and its data |

`SOLR_PORT` overrides the default 8983.

**Existing indexes cannot be opened.** Lucene reads one major version back and
this is 4.x to 10, so an old `solr/bigtranslate/data` will not load. What is in
Solr is the output of a translation run, so this means re-running `bigtranslate
translate` rather than losing anything that cannot be regenerated. Delete the
old `data` directory and let the pipeline rebuild it.

## Environment

```bash
export JAVA_HOME=/path/to/jdk-21
export BIGTRANSLATE_HOME=$HOME/bigtranslate/deploy
export FILEMGR_URL=http://localhost:9000
export WORKFLOW_URL=http://localhost:9001
export RESMGR_URL=http://localhost:9002
export WORKFLOW_HOME=$BIGTRANSLATE_HOME/workflow
export FILEMGR_HOME=$BIGTRANSLATE_HOME/filemgr
export PGE_ROOT=$BIGTRANSLATE_HOME/pge
export PCS_HOME=$BIGTRANSLATE_HOME/pcs
export PATH=$JAVA_HOME/bin:$BIGTRANSLATE_HOME/bin:$PATH
```

`GANGLIA_URL` still appears in some launchers. Leave it unset unless you have a
Ganglia host.

## Input data

BigTranslate takes a directory of TSV files, one record per line, with the
column order given by `conf/colheaders.txt`.

No corpus ships with the repository. `testdata/` is in `.gitignore`: the slices
used for development are scraped third-party job postings that carry contact
names and phone numbers for real people, and that is not something to publish
in a public repository. Bring your own TSV, or take a slice off the archive
drive and drop it in `testdata/` locally.

## Next

[How to Run](How-to-Run).


## More than one machine

Each node needs the same deployment at the **same absolute path**, because the
batch stub builds tasks from the same policy files. `bin/bt-cluster deploy`
does the install and the Python environment for you:

```bash
bin/bt-cluster deploy --node gpu --pantogloss ~/git/pantogloss
```

See [Architecture](Architecture) for the queues, and
[How to Run](How-to-Run#distributed) for the rest of the sequence.
