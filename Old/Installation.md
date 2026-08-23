Build
===
First, set the  
* `BIGTRANSLATE_HOME` (e.g. `~/bigtranslate/deploy`),  
* `JAVA_HOME` (e.g. `readlink -f /usr/bin/java | sed "s:bin/java::"`), and  
* `GANGLIA_URL` (e.g. `http://zipper.jpl.nasa.gov/ganglia/`)  
environment variables. You should also set the variables below, but they aren't mandatory.

Then, you can build BigTranslate in a few steps, substituting `~/bigtranslate/` with your preferred install directory:

1. `mkdir -p ~/bigtranslate/deploy`
2. `mkdir -p ~/bigtranslate/src`
3. `cd ~/bigtranslate/src`
4. `git clone https://github.com/chrismattmann/bigtranslate.git .`
5. `mvn install`
6. `tar -C ../deploy/ -xvzf distribution/target/bigtranslate-distribution-0.1-bin.tar.gz`
7. See the wiki on [how to run BigTranslate](https://github.com/chrismattmann/bigtranslate/wiki/How-to-Run).  

Useful Environment Variables
===
The following useful environment variables are set by RADIX but can be overwritten
on a per BigTranslate install basis. Here's the default config, feel free to change/override
in your own environment.

```
setenv BIGTRANSLATE_HOME ~/bigtranslate/deploy
setenv GANGLIA_URL http://zipper.jpl.nasa.gov/ganglia/
setenv FILEMGR_URL http://localhost:9000
setenv WORKFLOW_URL http://localhost:9001
setenv RESMGR_URL http://localhost:9002
setenv WORKFLOW_HOME $BIGTRANSLATE_HOME/workflow
setenv FILEMGR_HOME $BIGTRANSLATE_HOME/filemgr
setenv PGE_ROOT $BIGTRANSLATE_HOME/pge
setenv PCS_HOME $BIGTRANSLATE_HOME/pcs
setenv FMPROD_HOME $BIGTRANSLATE_HOME/tomcat/webapps/fmprod/WEB-INF/classes/
```