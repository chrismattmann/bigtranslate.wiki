# Installation

Runtime: **JDK 21**, **Maven 3**, **Python 3.10+**. BigTranslate is a RADiX
deployment of [Mnemosyne](https://github.com/chrismattmann/mnemosyne) `1.11.0`.
Do not mix `org.apache.oodt:*` onto the classpath.

You also need:

- [ETLLib](https://github.com/chrismattmann/etllib) on your `PATH`
  (`tsvtojson`, `repackage`, `poster`) — install with the `translate` extra
- [Pantogloss](https://github.com/chrismattmann/pantogloss) importable
  (`from pantogloss import Translator`). The PGE runs
  `pantogloss-translatejson --offline`, so cache the `pantogloss-500-en` model
  on this machine first (see the Pantogloss README)
- **libmagic** (`brew install libmagic` or `apt-get install libmagic1`)

```bash
python3 -m pip install "etllib[translate] @ git+https://github.com/chrismattmann/etllib.git"
tsvtojson -h
```

That is also `requirements.txt` in this repo (`python3 -m pip install -r requirements.txt`).
`[translate]` pulls **hirlite** for etllib's `translatejson` CLI. The PGE itself
uses `pantogloss-translatejson`. If hirlite fails to build (common on current
Python), `python3 -m pip install "etllib @ git+https://github.com/chrismattmann/etllib.git"`
still puts `tsvtojson`, `repackage`, and `poster` on your `PATH`.

```bash
git clone https://github.com/chrismattmann/bigtranslate.git
cd bigtranslate
mvn clean install
mkdir -p ~/bigtranslate/deploy
tar -C ~/bigtranslate/deploy -xzf distribution/target/bigtranslate-distribution-0.1-bin.tar.gz
```

The tarball must contain `bin/pantogloss-translatejson` (executable) and
`conf/glossary.es-en.tsv`. CI checks that.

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

## Next

[How to Run](How-to-Run). Sample TSV:
[`testdata/computrabajo-do-20121106.tsv`](https://github.com/chrismattmann/bigtranslate/blob/master/testdata/computrabajo-do-20121106.tsv).
