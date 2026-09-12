# How to Run

> **Archived.** This page describes the **W1** pipeline: one task per TSV
> file, running ETLLib's `tsvtojson`, `repackage` and `poster` around the
> translation. W1 was removed from BigTranslate in
> [#98](https://github.com/chrismattmann/bigtranslate/pull/98) and none of the
> commands below exist any more. Kept so old links resolve and so the shape of
> the original pipeline is on the record.
>
> Current documentation starts at **[Home](Home)**; the pipeline that replaced
> this one is **[Pipeline](Pipeline)**.

`$BIGTRANSLATE_HOME` is the unpacked distribution from [Installation](Installation).
Point it at a directory of TSV files, one record per line (Computrabajo
country-day files are the usual input).

If you have not run `bin/bigtranslate-setup` on this deployment yet, do that
first — see [Installation](Installation). The Python tools have to be installed
before the services start, because the PGEs inherit their environment from the
workflow manager.

```bash
$BIGTRANSLATE_HOME/bin/oodt start
```

Wait until File Manager (`9000`), Workflow (`9001`), Resource Manager (`9002`),
Tomcat (`8080`), and Solr (`8983`) are up. A running manager at
`http://localhost:9000/` answers `Method GET not implemented (try POST)`.

## Gloss

Open [http://localhost:8080/gloss/](http://localhost:8080/gloss/). Paste a
directory of TSV files into the control bar and click **Translate**. The map
fills as Solr receives translated postings. [Gloss](Gloss) is the GUI page.

The CLI below does the same crawl; use whichever you like. They share
`bin/bigtranslate`.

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
5. **`poster`** — POST translated JSON to Solr (`http://localhost:8983/solr/bigtranslate`)

Skip names in the tree:

```bash
$BIGTRANSLATE_HOME/bin/bigtranslate translate --exclude .git $HOME/untranslated
```

```
$BIGTRANSLATE_HOME/bin/bigtranslate help
```

When you are done: `$BIGTRANSLATE_HOME/bin/oodt stop`.

UIs: [Interacting with BigTranslate](Interacting-with-BigTranslate).
Another dataset: [Re-running](Re-running-BigTranslate).
