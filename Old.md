# Old

Superseded documentation, kept so old links resolve and so the shape of what
came before is on the record. **None of it describes BigTranslate as it runs
today.** Current documentation starts at [Home](Home).

## The W1 pipeline

One task per TSV file, running [ETLLib](https://github.com/chrismattmann/etllib)'s
`tsvtojson`, `repackage` and `poster` around the translation step. It
translated every cell of every file.

W2 replaced it by deduplicating globally first — 836 million model calls became
2.3 million — and W1 was removed in
[#98](https://github.com/chrismattmann/bigtranslate/pull/98). ETLLib went with
it in [#104](https://github.com/chrismattmann/bigtranslate/pull/104); nothing
in the pipeline imports anything outside the Python standard library now.

The pipeline that replaced it is [Pipeline](Pipeline).

- [How to Run (W1)](Old/How-to-Run-W1)
- [Installation (W1)](Old/Installation-W1)
- [Interacting with BigTranslate (W1)](Old/Interacting-with-BigTranslate-W1)
- [Re-running BigTranslate (W1)](Old/Re-running-BigTranslate-W1)

## The Tika hosted-translator era

These describe BigTranslate when translation went through Apache Tika's hosted
translator facade — Lingo24, Microsoft and Google Translate APIs. Translation
has been local since [Pantogloss](https://github.com/chrismattmann/pantogloss).

- [Home (2016)](Old/Home)
- [Installation (2016)](Old/Installation)
- [How to Run (Tika translation APIs)](Old/How-to-Run)
- [Interacting with BigTranslate (2016)](Old/Interacting-with-BigTranslate)
- [Re-running BigTranslate (2016)](Old/Re-running-BigTranslate)
