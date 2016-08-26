This is a quick writeup showing how to load up the schema.org data dumps into Blazegraph, one of several implementations of the W3C SPARQL query language.

### Install Blazegraph

You will need Java. For me on OSX all I then needed was to download their blazegraph.jar file and run it from the commandline on my chosen port:

java -Djetty.port=7777 -jar blazegraph.jar 

This brings up an empty database server on my local machine, accessible at http://localhost:9999/blazegraph/

