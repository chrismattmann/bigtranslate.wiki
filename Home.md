# BigTranslate

**BigTranslate** is a MapReduce pipeline that machine-translates large TSV
corpora into English and indexes the result in
[Apache Solr](https://lucene.apache.org/solr/).

Translation is local. [Pantogloss](https://github.com/chrismattmann/pantogloss)
is a TensorFlow/Keras many-to-English library — no Lingo24, Microsoft, or
Google Translate APIs. [Mnemosyne](https://github.com/chrismattmann/mnemosyne)
1.11.0 runs the stages, on one machine or across a cluster.

The corpus it was built for is
[DARPA XDATA employment data](Employment-Dataset) — Computrabajo country-day
TSVs. A Spanish→English glossary sits in front of the model so formulaic terms
(`Tiempo Completo`, `Inmediato`, `Correo Electrónico`) stay consistent.

```
TSV → extract distinct strings → translate each chunk → join back → Solr
```

Translating every cell of a 38GB corpus is 836 million model calls.
Translating every *distinct* string is 2.3 million. That 365x difference is
the design — see [Pipeline](Pipeline).

A full run of the XDATA corpus: **5,612 TSV files → 119,453,210 documents**,
in about seven hours across two machines.

Source and issues: <https://github.com/chrismattmann/bigtranslate>

Website: <https://chrismattmann.github.io/bigtranslate/>

# Getting started

1. [Installation](Installation) — JDK 21, Maven 3, Python 3.10–3.12, Node 18+ to build Gloss, then `bin/bigtranslate-setup` for Pantogloss
2. [How to Run](How-to-Run) — `oodt start` then Gloss or `bigtranslate translate`
3. [Architecture](Architecture) — how the pieces fit, local and distributed
4. [Pipeline](Pipeline) — the three stages, what each reads and writes
5. [Gloss](Gloss) — Vue 3 GUI at `/gloss/`
6. [Analytics](Analytics) — the dataset's challenge questions, answered
7. [Interacting with BigTranslate](Interacting-with-BigTranslate) — Gloss, OPSUI, Solr
8. [Re-running](Re-running-BigTranslate) — `bigtranslate reset` before the next tree

Working deployments: this repo. It is a
[RADiX](https://github.com/chrismattmann/mnemosyne/wiki/RADiX-Powered-By-OODT)
stack on Mnemosyne, same family as [DRAT](https://github.com/chrismattmann/drat).

# Heritage

[The Employment Dataset](Employment-Dataset) preserves the DARPA XDATA
handout this was built for: the fields, the scrape, the map, and the fourteen
challenge questions.

[Old](Old) holds superseded documentation — the Apache OODT pages that used
Tika's hosted translation APIs, and the W1 pipeline pages. Launcher names such
as `oodt start` are unchanged on purpose.
