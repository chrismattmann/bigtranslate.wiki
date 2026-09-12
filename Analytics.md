# Analytics

The **Analytics** tab in [Gloss](Gloss) answers the challenge questions that
shipped with [the Employment Dataset](Employment-Dataset), from the index
rather than from a sample, and then checks itself against what actually
happened.

Ten of the fourteen questions can be answered from the corpus alone. Two need
datasets that no longer exist (the WDC hyperlink graph, Twitter); two are
limited by what the corpus records.

## The panels

| Panel | Question | What it shows |
| --- | --- | --- |
| Full time against part time | **Q12** | each job type's share of its month, stacked |
| How long a posting stays up | **Q2, Q10** | mean days per job, by job type |
| What each place advertises for | **Q14** | sector mix per region, and which sector leads |
| Where each sector is heading | **Q1** | each sector's share over the collection, projected |
| Growing everywhere but thin here | **Q5** | region × sector openings |
| How well did it do? | — | the panels above against the historical record |

Everything is one `json.facet` request against the Solr core Gloss already
exposes — nine sectors crossed with eighteen months crossed with twelve
regions, in about six seconds over 119 million documents. Plus one collapsed
query for posting lifetimes.

## Three things that would have looked like results

These are worth knowing before reading any number on the page, because each
was wrong in a way that produced a confident, plausible chart.

**The end months are partial.** Collection began 31 July 2012 and stopped 13
December 2013, so those buckets hold one day and thirteen — 4,410 and 234,620
postings against a ~3 million median. A trend line that kept them reads the
end of the scrape as a collapse in hiring. They are dropped.

**Counts measure the scraper, not the market.** Postings per month fall about
**7% a month** across the corpus as collection wound down, so every sector's
raw count falls with it and every sector reads as declining. Measured that way
all nine were negative, no region qualified as an opening anywhere, and the
openings panel drew an empty box. Everything is measured on a category's
**share of its month** instead.

**A row is a posting-day, not a posting.** The corpus holds 119.4M rows over
2.1M jobs — about 57 rows each, one per day the posting was up. Averaging
days-up over rows weights every posting by its own length and answers *100
days*. Collapsed to one row per URL it answers *13*.

## What the sectors are

The corpus has 1,012,292 distinct job titles and no taxonomy, so a sector is
inferred from words in the title. The words are English because the pipeline
translated them, which is what makes the list short enough to read.

Nine sectors: office and admin, retail and sales, industry and trades,
software and IT, health, transport and logistics, education, food and
hospitality, construction.

Sector matching wants a **tokenised** field. `title` is a Solr `string`, so
`title:Sales` matches only the posting titled exactly *"Sales"* — that reached
1.9% of the corpus. The catch-all `text` field tokenises and reaches 42.9%, but
copies every column, so a match may have come from a company name. A tokenised
`title_txt` was added to the schema; the panel detects which is indexed, uses
it, and says which it used.

## Modelling, and its limits

Two panels model rather than count, and both say so on the page.

**Q1** fits a least-squares line through eighteen monthly points and continues
it three months, drawn dashed, with its R² printed. It has no seasonality, no
saturation, and no notion that a job market can turn.

**Q5** scores an opening as a sector's shortfall against its corpus-wide share,
multiplied by that sector's growth. Both have to be true: a booming sector
already saturated locally scores nothing, and so does an absent sector going
nowhere. Regions under 5,000 postings are excluded, because a handful of
postings is a shortfall in every sector at once.

## How well did it do?

The last panel is the point of the other five. The corpus ends in November
2013; the record since is a matter of fact. Each check states what the index
claims — measured live, not written down — what happened, and cites a source.

### Held up

**Construction had the fastest rising share.** Colombia's construction sector
grew **9.8% in 2013** against 3.6% in 2012, driven by *Vivienda Gratuita*:
100,000 free homes, 98,500 delivered by November 2015. Cundinamarca is the
second-largest region in this index.
[OBG Colombia 2014](https://oxfordbusinessgroup.com/reports/colombia/2014-report/economy/homebuilding-and-ambitious-infrastructure-plans-drive-expansion)

**Full time work held ~84% and did not move.** Consistent with the regional
record: formal full-time employment is stable over short horizons, and what
moves is the informal share — which a job board does not advertise. A board of
formal vacancies is the wrong instrument for the part of this labour market
that actually changes.
[ILO](https://www.ilo.org/sites/default/files/wcmsp5/groups/public/@americas/@ro-lima/@sro-port_of_spain/documents/genericdocument/wcms_819029.pdf)

### Partly

**Nuevo León and Puebla were the strongest openings.** Both expanded sharply.
Kia broke ground at Pesquería in August 2014 — nine months after the corpus
ends — growing past **US$2.19bn** and pulling an estimated US$1.5bn of supplier
investment after it. Audi built **US$1.3bn** at San José Chiapa near Puebla
over 2013–2016. The index named *office and admin*; what arrived was an
automotive cluster, which brings both.
[Kia Pesquería](https://mexicobusiness.news/automotive/news/kia-pesqueria-nuevo-leon) ·
[Mexican automotive investment](https://www.tecma.com/foreign-investment-in-the-mexican-automotive-sector/)

### Missed

**The projection continued construction upward.** It did not continue. Peru's
construction sector grew 8.9% in 2013 and then slowed to **3.1%** year-on-year
in the first half of 2014 as the commodity supercycle ended and GDP growth fell
to 3.1%. The corpus stops two months before that turn.
[OBG Peru 2015](https://oxfordbusinessgroup.com/reports/peru/2015-report/economy)

**Buenos Aires retail read as an opening.** The opposite arrived. The peso was
devalued about **20% in January 2014**, its largest fall since 2002; private
consumption fell 1.2% in the first quarter and Argentina entered recession. A
thin retail share ahead of a currency crisis is the leading edge of a
contraction, not a gap in the market.
[Bloomberg](https://www.bloomberg.com/news/articles/2014-01-23/argentina-s-peso-plunges-17-as-central-bank-scales-back-support) ·
[Brookings](https://www.brookings.edu/articles/argentinas-currency-devaluation-back-to-the-future/)

### Not testable

**A posting stays up about a fortnight.** Nothing published tracks
Computrabajo posting lifetimes, so this is reported as a measurement of the
corpus rather than a finding about the labour market.

### What that adds up to

The **descriptive** questions — what the corpus contains, how it is
distributed, how long things last — hold up well. The **predictive** ones
break, and they break in the same place: a straight line through eighteen
months cannot see an exogenous shock two months after the data ends, and there
were two of them. Argentina devalued in January 2014; the commodity supercycle
ended across the Andes in the same year.

That is not a flaw in the arithmetic. It is what a projection is, and it is why
the panel draws it dashed and prints its R².

## Asking the index yourself

Gloss exposes the core, which is how every panel works:

```
/gloss-services/solr/bigtranslate/select?q=*:*&rows=0&wt=json&json.facet={...}
```

Anything Solr accepts goes through.

## See also

- [The Employment Dataset](Employment-Dataset) — the handout and its questions
- [Pipeline](Pipeline) — how the index is built
- [Gloss](Gloss) — the rest of the GUI
