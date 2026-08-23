# How to Run

`$BIGTRANSLATE_HOME` is the unpacked distribution from [Installation](Installation).
Point it at a directory of TSV files, one record per line (Computrabajo
country-day files are the usual input).

```bash
$BIGTRANSLATE_HOME/bin/oodt start
```

Wait until File Manager (`9000`), Workflow (`9001`), Resource Manager (`9002`),
and Tomcat (`8080`) are up. A running manager at `http://localhost:9000/`
answers `Method GET not implemented (try POST)`.

## Translate

```bash
$BIGTRANSLATE_HOME/bin/bigtranslate translate $HOME/untranslated
```

That crawls the TSV directory. A post-ingest workflow then, per file:

1. **Split** into ~1000-line chunks
2. **`tsvtojson`** — column headers in `conf/colheaders.txt`, encodings in
   `conf/encoding.txt`, wrapper key `employmentjobs`
3. **`repackage`** — one JSON document per job
4. **`pantogloss-translatejson`** — translate the columns in
   `conf/translate.cols` (title, salary, job type, duration, start,
   applications, department) Spanish→English, glossary first, then SQLite
   cache, then the local model
5. **`poster`** — POST translated JSON to Solr (`http://localhost:8080/solr/bigtranslate`)

Skip names in the tree:

```bash
$BIGTRANSLATE_HOME/bin/bigtranslate translate --exclude .git $HOME/untranslated
```

```
$BIGTRANSLATE_HOME/bin/bigtranslate help
```

(`train` is printed in that help text and is **not** wired up. Ignore it.)

When you are done: `$BIGTRANSLATE_HOME/bin/oodt stop`.

UIs: [Interacting with BigTranslate](Interacting-with-BigTranslate).
Another dataset: [Re-running](Re-running-BigTranslate).
