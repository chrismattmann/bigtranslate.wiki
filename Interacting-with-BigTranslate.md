BigTranslate UIs are accessible at:

`http://localhost:8080/opsui/` - main cockpit, [Apache OODT OPSUI](https://cwiki.apache.org/confluence/display/OODT/Quick+Start+for+PCS+OPSUI)  
`http://localhost:8080/solr/` - [Solr4 Admin UI](https://cwiki.apache.org/confluence/display/solr/Overview+of+the+Solr+Admin+UI)

BigTranslate publishes its translated data to Solr. You can gauge what data has been translated by examining what TSV origin files have made it into the archive:

`$BIGTRANSLATE_HOME/data/archive/*.tsv/`

Each of these files is actually a folder that during processing contains split TSV datasets that are being translated line by line.
