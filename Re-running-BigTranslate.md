# Re-running BigTranslate

`reset` deletes previous translations. Confirm when it asks, or pass `--yes`
to skip the prompt (Gloss and scripts use that).

From Gloss, **Reset** on the control bar does a live wipe (Solr, File Manager
products, archive, jobs) and leaves Tomcat running. The CLI reset below still
wants the services stopped, because it deletes catalogs on disk.

```bash
$BIGTRANSLATE_HOME/bin/oodt stop
$BIGTRANSLATE_HOME/bin/bigtranslate reset --yes
$BIGTRANSLATE_HOME/bin/oodt start
$BIGTRANSLATE_HOME/bin/bigtranslate translate $HOME/next-dataset
```

`bin/bt-reset` is the current one and clears everything a run derives:

- `data/strings`, `data/translated`, `data/translated-catalog`
- `data/jobs`
- `data/winstdb` — the workflow instances
- `data/run` — the run marker, which is why Gloss otherwise goes on saying
  TRANSLATING
- `filemgr/catalog`
- the Solr index at `$SOLR_DATA_DIR`

It refuses to run while the stack is up: HSQLDB in file mode is single-process
and Lucene holds a write lock, so clearing either underneath a running manager
corrupts rather than resets.

**The corpus is never touched.**

```bash
bin/oodt stop
bin/bt-reset            # --force to skip the prompt, --keep-solr to leave the index
bin/oodt start
```

## Why a reset matters

A run that begins on top of the last one does not fail, which is worse than
failing. Chunk products from a previous run make the translate stage's lookup
return several comma-joined paths, so the PGE dies on an argument error that
says nothing about stale catalogue entries. Leftover translated chunks make the
join's count reach its target before this run has produced anything, so it
indexes the previous run's translations and reports success.

On a cluster, clear each node too — `data/translated` is a stable path, and
`bt-translate-chunk` skips a chunk whose output already exists.
