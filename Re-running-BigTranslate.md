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

`reset` removes:

- `$BIGTRANSLATE_HOME/data/workflow`
- `$BIGTRANSLATE_HOME/filemgr/catalog`
- `$BIGTRANSLATE_HOME/solr/bigtranslate/data`
- `$BIGTRANSLATE_HOME/data/archive/*`
- `$BIGTRANSLATE_HOME/data/jobs/*`
- leftover manager PID files under `workflow/run`, `filemgr/run`, `resmgr/run`

The SQLite translation cache used by `pantogloss-translatejson` is **not** that
list. Re-runs skip strings already translated unless you delete the cache file
or change the glossary (glossary entries are re-seeded and win).
