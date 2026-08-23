Here are the basic commands to run BigTranslate. Imagine you had a large dataset of TSV files, where each file contains thousands of lines, and each line represents a data record you'd like to translate some or all of.
Let's say this TSV data lives in `$HOME/untranslated`.

1. Start Apache&trade; OODT:  
   `$BIGTRANSLATE_HOME/bin/oodt start`

### Automated method
1. Translate!  
   `$BIGTRANSLATE_HOME/bin/bigtranslate translate $HOME/untranslated`  
   This will crawl the TSV data, split it into several parts in a Map Reduce fashion, and then use Apache&trade; Tika and its translation API to translate specific columns of the data. Once the data is translated, it is indexed into Apache&trade; Solr.

### Other information
Please see `$BIGTRANSLATE_HOME/bin/bigtranslate` for the specifics of each command. Once finished, shut down OODT by running `$BIGTRANSLATE_HOME/bin/oodt stop`. For information on how to interact with BigTranslate, see [this](https://github.com/chrismattmann/bigtranslate/wiki/Interacting-with-BigTranslate) wiki page.