# BigTranslate

**BigTranslate** is a MapReduce pipeline that machine-translates large TSV
corpora into English and indexes the result in
[Apache Solr](https://lucene.apache.org/solr/).

Translation is local. [Pantogloss](https://github.com/chrismattmann/pantogloss)
is a TensorFlow/Keras many-to-English library — no Lingo24, Microsoft, or
Google Translate APIs. [ETLLib](https://github.com/chrismattmann/etllib) turns
each TSV row into JSON. [Mnemosyne](https://github.com/chrismattmann/mnemosyne)
1.11.0 splits the work across jobs. It has been run on up to 190 million rows
on 16-core nodes.

The corpus it was built for is DARPA XDATA employment data (Computrabajo
country-day TSVs). A Spanish→English glossary and SQLite cache sit in front of
the model so formulaic terms (`Tiempo Completo`, `Inmediato`, `Correo
Electrónico`) stay consistent.

```
TSV → split → tsvtojson → repackage → pantogloss-translatejson → Solr
```

Source and issues: <https://github.com/chrismattmann/bigtranslate>

Website: <https://chrismattmann.github.io/bigtranslate/>

# Getting started

1. [Installation](Installation) — JDK 21, Maven 3, Python 3.10–3.12, Node 18+ to build Gloss, then `bin/bigtranslate-setup` for ETLLib and Pantogloss
2. [How to Run](How-to-Run) — `oodt start` then Gloss or `bigtranslate translate`
3. [Gloss](Gloss) — Vue 3 GUI at `/gloss/`
4. [Interacting with BigTranslate](Interacting-with-BigTranslate) — Gloss, OPSUI, Solr
5. [Re-running](Re-running-BigTranslate) — `bigtranslate reset` before the next tree

Working deployments: this repo. It is a
[RADiX](https://github.com/chrismattmann/mnemosyne/wiki/RADiX-Powered-By-OODT)
stack on Mnemosyne, same family as [DRAT](https://github.com/chrismattmann/drat).

# Heritage

Apache OODT-era pages that talk about Tika's hosted translation APIs live under
[Old](Old). Launcher names such as `oodt start` are unchanged on purpose.
