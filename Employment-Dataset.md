# The Employment Dataset

The corpus BigTranslate was built for, and the challenge questions it was
built to answer. Preserved here because the original handout is a slide, and
slides go missing.

> **Source.** *Employment Dataset Description and Challenges*, DARPA XDATA
> Summer Camp 2014. Reproduced below; the quotations are the handout's own
> words.

![The Employment Dataset handout](images/employment-dataset-page.png)

## What it is

> This set consists of employment opportunities posted from
> <http://www.computrabajo.com> affiliate sites which primarily serve Mexico
> and South American countries. Postings are temporary and may be taken down at
> any time due to a number of factors so this data set is an attempted
> persistence of these postings for analysis over a long period of time.
> Employment analysis can be important to determine how populations, economies,
> and cultures are changing and can easily complement social media analysis.

Eight affiliate sites are colour-coded on the original map: Argentina,
Colombia, the Dominican Republic, Honduras, Mexico, Peru and Venezuela.

![Map of jobs, coloured by country](images/employment-dataset-map.png)

*Figure 1 from the handout: Map of Jobs (Colored by Country).*

Note the scatter outside Latin America — across the United States, a distinct
cluster over Spain, and a few points in Europe and central Asia. Those are real
coordinates in the data, and they are **geocoding artefacts rather than jobs**.
See [What the stray dots are](#what-the-stray-dots-are).

## Scale

> The dataset consists of **119+ Million jobs** and is about **40 GB** in size.
> There are approximately **2.1 Million unique jobs** in the set as many records
> are duplicates.

Both numbers are confirmed by the index BigTranslate produces:

| | The handout | Our index |
| --- | --- | --- |
| jobs | 119+ million | **119,453,210** |
| unique jobs | ~2.1 million | **2,107,374** distinct URLs |
| size | ~40 GB | 5,612 TSV files |

The ratio is about **57 rows per job**, which the handout explains.

## How it was scraped

> Every page of job postings from each affiliate site is parsed once per day.
> Each employment record has a first-seen and last-seen date. When a posting is
> seen for the first time, its first-seen and last-seen dates are set. Then
> every day that the posting still appears, its last-seen date is updated. If a
> posting stops appearing, it's last-seen date stops being updated.

This is the single most important sentence for anyone analysing the corpus.
**A row is a posting-day, not a posting.** Averaging anything over rows weights
each posting by how long it lasted. Mean days-up over rows answers *100 days*;
over distinct jobs it answers *13*.

> As expected, lots of textual entries are in Spanish.

Which is why BigTranslate exists.

> The Translated Location field is parsed out from the data and run through a
> geo-fixing service to estimate a rough latitude and longitude. When entries
> are missing at scale for a given day, one can assume the scraper wasn't
> running and the entries were missed.

Also load-bearing. Collection wound down over the period, so **raw counts fall
about 7% a month for every category at once** — that is the scraper stopping,
not the job market turning. Any trend has to be measured on a category's
*share* of its month. See [Analytics](Analytics).

## The fields

![The data fields](images/employment-dataset-fields.png)

| Field | Example | In our index |
| --- | --- | --- |
| Posted Date | `2012-10-23` | `postedDate` |
| Location | `Capital Federal` | `location` — city, not translated |
| Department | `Capital Federal` | `department` — province, **not** translated |
| Title | `Desarrollador plataforma SalesForce CRM.` | `title` — translated |
| Salary | `A convenir` | `salary` — translated |
| Start | `Inmediato` | `start` — translated |
| Duration | `Indeterminada` | `duration` — translated |
| Job Type | `Tiempo Completo` | `jobtype` — translated |
| Applications | `Enviar Cv con Ref…` | `applications` — translated |
| Company | `Softtek` | `company` |
| Contact | `Belen Lavinia` | `contactPerson` |
| Phone / Fax | | `phoneNumber:` / `faxNumber:` |
| Translated Location | `Buenos Aires, Argentina` | folded into `location` |
| Latitude / Longitude | `-34.6037232` / `-58.3815931` | `latitude` / `longitude` |
| Date First Seen | `2012-10-29` | `firstSeenDate` |
| Date Last Seen | `2012-11-06` | `lastSeenDate` |
| URL | `http://www.computrabajo.com.ar/bt-ofrd-softtek-21444.htm` | `url` — the job identity |

**The files are headerless.** The first line is data; the column names come
positionally from `conf/colheaders.txt`. That is why `bin/bigtranslate` checks
the column *count* of a sample before it will start a run: pointed at unrelated
TSVs it would translate whatever sat in the salary and title positions and
index the result, and the run would look entirely successful.

> **Locations.** The data is available for local copy onsite, is in HDFS at
> `/SummerCamp2014/employment/`, and is also accessible via the
> `employment_computrabajo` Hive table.

Those locations are historical. BigTranslate reads a directory of TSV files.

## The challenge questions

![The challenge questions](images/employment-dataset-challenges.png)

1. Predict which geospatial areas will have which job types in the future.
2. Predict how long job postings will exist based on job type.
3. Discover temporal or geospatial trends or anomalies in job postings. Can you find events which correlate to the localized job offerings?
4. Join job URL's with WDC Hyperlink, Akamai data, and/or Net Scan data to find affiliations and interesting observations. Benchmarking joining processes.
5. Predict areas and times where new business domains might succeed based on surrounding (or lack thereof) job postings.
6. Detect areas of economic uptrend — detect major new development areas in developing countries and quantify the growing economy in that region.
7. Detect areas of economic downtrend — detect areas losing working population and experiencing stagnated growth.
8. How are profession's compensations changing over time and by locale?
9. Correlate employment data with twitter to determine job satisfaction per region.
10. Compare jobs in terms of how quickly they're filled specifically in regards to region.
11. Split the job data into different levels of required academic skill to perform the job. Plot the education level breakdown for every community / region / country.
12. What are the trends as it relates to full time vs part time employment in South America?
13. What can we learn about transport services in South America from this data?
14. Can you classify and zone cities based on the jobs data (E.G. commercial shopping region, industrial, residential, business offices, medical, etc)?

### Which of them this index answers

| | Question | Status |
| --- | --- | --- |
| 1 | areas → job types | **answered**, [Analytics](Analytics) |
| 2 | how long postings last | **answered** |
| 3 | temporal and geospatial trends | **answered** |
| 4 | join with WDC Hyperlink / Akamai / Net Scan | *needs data we do not have* |
| 5 | where new domains might succeed | **answered** |
| 6 | economic uptrend | **answered** |
| 7 | economic downtrend | **answered** |
| 8 | compensation over time and locale | *partial* — `salary` is free text and needs parsing |
| 9 | correlate with Twitter | *needs data we do not have* |
| 10 | how quickly jobs fill | **answered** |
| 11 | academic skill levels | *weak* — nothing in the corpus carries education |
| 12 | full time vs part time | **answered** |
| 13 | transport services | **answered** |
| 14 | zone cities by their jobs | **answered** |

Ten of the fourteen, from the corpus alone. Two need datasets that are no
longer available; two are limited by what the corpus records.

## What the stray dots are

The handout's map shows postings well outside Latin America. They are in the
data, and they are the geo-fixing service resolving ambiguous Spanish place
names to identically-named places elsewhere:

| In the corpus | Geocoded to | What it actually is |
| --- | --- | --- |
| `S Lima St, Spring Grove, Iowa` | Iowa | **Lima**, Peru |
| `Pasco, Washington` | Washington State | **Pasco**, a Peruvian province |
| `Antioquia Pentecostal Church, Illinois` | Illinois | **Antioquia**, Colombian department |
| `Bolívar, Nueva York 14715` | New York | **Bolívar**, Venezuela/Colombia |
| `Santander, Cantabria, España` | Spain | **Santander**, Colombian department |
| `Meta, Provincia de Nápoles, Italia` | Italy | **Meta**, Colombian department |
| `Córdoba, Andalucía, España` | Spain | **Córdoba**, Argentina/Mexico |
| `Oficina Federal de Investigación, 935 Pennsylvania Ave` | FBI HQ, Washington DC | Spanish for **"FBI"** |

That last one is the clearest: the service was handed the Spanish name of the
FBI and resolved it to the FBI's actual building.

Measured across all 20,673 distinct coordinate pairs:

| Region | Postings | Share | Points |
| --- | --- | --- | --- |
| South America | 39,305,852 | 50.53% | 6,986 |
| Mexico | 30,242,980 | 38.88% | 10,781 |
| Central America / Caribbean | 7,921,467 | 10.18% | 2,650 |
| Continental USA | 141,673 | 0.18% | 199 |
| Europe | 103,485 | 0.13% | 177 |
| Asia / Oceania | 60,623 | 0.08% | 28 |
| Africa / Middle East | 5,151 | 0.01% | 16 |
| Canada | 980 | 0.001% | 6 |

99.6% is where it should be. The original map plotted its data faithfully — the
coordinates were already wrong.

## See also

- [Architecture](Architecture) — how the pieces fit together
- [Pipeline](Pipeline) — the three stages and what they produce
- [Analytics](Analytics) — the challenge questions, answered against this index
