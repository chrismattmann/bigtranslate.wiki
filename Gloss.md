# Gloss

**Gloss** is the GUI for BigTranslate. Vue 3 at
[http://localhost:8080/gloss/](http://localhost:8080/gloss/), talking to CXF
services at `/gloss-services/`. Same idea as
[Proteus](https://github.com/chrismattmann/drat/wiki/Proteus---A-GUI-for-DRAT)
for DRAT: drive the pipeline from the browser, watch it, and look at what
landed in Solr. The CLI still starts runs too.

```
$BIGTRANSLATE_HOME/bin/oodt start
# open http://localhost:8080/gloss/
```

Tomcat's root redirects there.

Four tabs: **Map**, **Table**, **Facets** and **[Analytics](Analytics)**.

Screenshots below are a small live run of a Computrabajo country-day file
(211 rows). The glossary turned `Tiempo Completo` into Full Time; the map uses
the coordinates the corpus carries.

![Gloss map of postings](images/gloss-map.png)

![Gloss table of postings](images/gloss-table.png)

![Gloss Solr record](images/gloss-record.png)

![Gloss facets](images/gloss-facets.png)

## What v1 does

- **Translate** and **Reset** from the control bar. Translate is
  `bin/bigtranslate translate <path>`. Reset from the browser is a live wipe
  (Solr, File Manager products, `data/archive`, `data/jobs`) so Tomcat can
  stay up. The CLI `bigtranslate reset [--yes]` still wants the services
  stopped, because it deletes catalogs on disk.
- A **summary** of Solr documents, distinct locations, translation-cache size,
  glossary size, and whether File Manager / Workflow / Resource Manager / Solr
  are up.
- An **in-progress** log while a run is going.
- A **D3 density-bubble map** of postings. Solr is faceted on `location`;
  bubbles sit on real `latitude`/`longitude` when those fields are numbers,
  otherwise on country and city centroids (Computrabajo rows usually have the
  country name and empty coordinates). Size is the number of postings.
- A **table** of postings (title, company, location, job type, salary, time)
  with search, paging, and sortable headings (first click is ascending).
  Clicking a title opens the Solr record in Gloss, not the original job board.
  The original URL is a field on that record page.
- **Facets** on location, department, job type, company, salary, start,
  duration, and how to apply. A click on a value filters the table and the
  other facet lists.

A glossary editor can follow those.

## Services

All JSON unless noted. Origin is `http://localhost:8080/gloss-services`.

| Method | Path | What |
|---|---|---|
| `POST` | `/bt/translate` | Body `{ "path": "/dir/of/tsv", "exclude": ".git" }`. `exclude` is optional. Starts `bin/bigtranslate translate` in the background. |
| `POST` | `/bt/reset` | Live reset. Translation cache is kept. |
| `GET` | `/bt/status` | `{ status, path, exclude, message, startedAt }`. `status` is `IDLE`, `TRANSLATING`, `RESETTING`, or `ERROR`. |
| `GET` | `/bt/log` | Plain text. Tail of `$BIGTRANSLATE_HOME/data/gloss_output.log`. |
| `GET` | `/bt/currentpath` | Plain text. Path of the current or last translate. |
| `GET` | `/service/status/oodt` | Port checks: `fm` 9000, `wm` 9001, `rm` 9002, `tomcat` 8080, `solr` 8983. |
| `GET` | `/service/progress` | Status plus `jobDirs` and `solrDocs`. |
| `GET` | `/service/summary` | Solr count, location count, cache, glossary. |
| `GET` | `/service/map` | `{ solrDocs, bubbles: [{ location, lat, lng, count, source }], unlocated }`. `source` is `solr` or `geocoder`. |
| `GET` | `/service/table` | Page of postings. `q`, `start`, `rows`, `sort`, `dir` (`asc`/`desc`), plus parallel `field` / `value` query params for filters. |
| `GET` | `/service/record` | One Solr document, all stored fields. `id` is the unique key. |
| `GET` | `/service/facets` | Counts for location, department, jobtype, company, salary, start, duration, applications. Same `q` and filters as the table. |
| `GET` | `/service/glossary` | Parsed `conf/glossary.es-en.tsv`. |
| `GET` | `/service/cache` | SQLite cache path, size, row count. |
| `GET` | `/solr/bigtranslate/select` | Read-only Solr passthrough. Same-origin, because Solr is on 8983. |

## CLI alongside the browser

```bash
$BIGTRANSLATE_HOME/bin/bigtranslate translate $HOME/untranslated
$BIGTRANSLATE_HOME/bin/oodt stop
$BIGTRANSLATE_HOME/bin/bigtranslate reset --yes
$BIGTRANSLATE_HOME/bin/oodt start
```

`--yes` skips the confirmation prompt. Gloss uses the live reset instead, so
you do not have to bounce Tomcat.

## Building it

Gloss is a Vue 3 + Vite app. A source build needs **Node 18+** (`npm`) as well
as JDK 21 and Maven. `mvn package` runs `npm ci` and `npm run build` in
`webapps/gloss`, then unpacks the wars into Tomcat as `/gloss` and
`/gloss-services`.

OPSUI remains at `/opsui/` if you want the Mnemosyne workflow browser.


## Analytics

The fourth tab answers the challenge questions that came with
[the Employment Dataset](Employment-Dataset) — full time against part time
over the collection, how long a posting stays up, what each region advertises
for, where each sector is heading, and where a growing sector is thin — and
then checks itself against what actually happened in the twelve years since.

Every panel is one `json.facet` request against the Solr core Gloss already
exposes. See [Analytics](Analytics).
