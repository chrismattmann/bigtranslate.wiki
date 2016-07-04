##If you want to analyze an entirely new code base, run
   `$BIGTRANSLATE_HOME/bin/oodt stop`  
   `$BIGTRANSLATE_HOME/bin/bigtranslate reset`  
   `$BIGTRANSLATE_HOME/bin/oodt start`

**You shouldn't need to run these**, but the manual version of `bigtranslate reset` is:

1. Blow away the following dirs:  
   `rm -rf $BIGTRANSLATE_HOME/data/workflow`  
   `rm -rf $BIGTRANSLATE_HOME/filemgr/catalog`  
   `rm -rf $BIGTRANSLATE_HOME/solr/bigtranslate/data`
   
2. Blow away files in following dirs:  
   `rm -rf $BIGTRANSLATE_HOME/data/archive/*`  