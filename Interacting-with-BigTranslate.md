# Interacting with BigTranslate

With `$BIGTRANSLATE_HOME/bin/oodt start` up:

| URL | What |
|---|---|
| <http://localhost:8080/gloss/> | **Gloss** — Translate/Reset, summary, density-bubble map of postings |
| <http://localhost:8080/opsui/> | Mnemosyne OPSUI |
| <http://localhost:8983/solr/> | Solr admin (`bigtranslate` core) |

Tomcat at `/` redirects to `/gloss/`. The map and control bar are documented
on [Gloss](Gloss).

## On disk

| | |
| --- | --- |
| `data/jobs/extract/<run>/output/` | the chunks the extract wrote, plus `manifest.json` |
| `data/strings/` | chunks staged for this node to translate |
| `data/translated/` | this node's translated chunks |
| `data/translated-catalog/` | translated chunks as catalogued products |
| `data/translations.sqlite` | every distinct string and its English, and how many chunks went in |
| `data/jobs/*/logs/` | per-task logs — where a stage's own output goes |
| `filemgr/catalog/` | the product catalogue |
| `data/winstdb/` | workflow instances |

The corpus itself is never copied: the crawler catalogues it in place.

Columns that get translated are listed in
[`conf/translate.cols`](https://github.com/chrismattmann/bigtranslate/blob/master/distribution/src/main/resources/conf/translate.cols).
The glossary that wins over the model is
[`conf/glossary.es-en.tsv`](https://github.com/chrismattmann/bigtranslate/blob/master/distribution/src/main/resources/conf/glossary.es-en.tsv).
The glossary is consulted **before** the model and before the untranslatable
rule, so an entry always wins. Edit it and re-run.

Columns holding place names — `location` and `department` — are deliberately
absent from `translate.cols`. The model translates proper nouns: *Lima* came
back as *Five*.

## Asking Solr directly

Gloss exposes the core, which is how its [Analytics](Analytics) panels work:

```
/gloss-services/solr/bigtranslate/select?q=*:*&rows=0&wt=json
```

Anything Solr accepts goes through, including `json.facet`.

Older wording for this page is under [Old](Old).
