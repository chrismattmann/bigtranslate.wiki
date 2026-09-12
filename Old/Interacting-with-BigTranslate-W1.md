# Interacting with BigTranslate

> **Archived.** This page describes the **W1** pipeline: one task per TSV
> file, running ETLLib's `tsvtojson`, `repackage` and `poster` around the
> translation. W1 was removed from BigTranslate in
> [#98](https://github.com/chrismattmann/bigtranslate/pull/98) and none of the
> commands below exist any more. Kept so old links resolve and so the shape of
> the original pipeline is on the record.
>
> Current documentation starts at **[Home](Home)**; the pipeline that replaced
> this one is **[Pipeline](Pipeline)**.

With `$BIGTRANSLATE_HOME/bin/oodt start` up:

| URL | What |
|---|---|
| <http://localhost:8080/gloss/> | **Gloss** — Translate/Reset, summary, density-bubble map of postings |
| <http://localhost:8080/opsui/> | Mnemosyne OPSUI |
| <http://localhost:8983/solr/> | Solr admin (`bigtranslate` core) |

Tomcat at `/` redirects to `/gloss/`. The map and control bar are documented
on [Gloss](Gloss).

Translated JSON is posted to Solr. On disk, origin TSVs land under:

```
$BIGTRANSLATE_HOME/data/archive/
```

Job working directories (split TSV, aggregate JSON, per-job JSON, translated
JSON, logs) are under `$BIGTRANSLATE_HOME/data/jobs/`. The PGE cleans most of
that after a successful Solr post.

Columns that get translated are listed in
[`conf/translate.cols`](https://github.com/chrismattmann/bigtranslate/blob/master/distribution/src/main/resources/conf/translate.cols).
The glossary that wins over the model is
[`conf/glossary.es-en.tsv`](https://github.com/chrismattmann/bigtranslate/blob/master/distribution/src/main/resources/conf/glossary.es-en.tsv).
Edit the glossary and re-run: it is seeded into the cache on every translation
job.

Tika-API-era wording for this page is under [Old](Old/Interacting-with-BigTranslate).
