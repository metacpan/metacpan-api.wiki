* Check for Java with 'java -version'  If you get '-bash: java: command not found' you'll need to install it (or the open source alternative)
* Update apt repository with 'sudo apt-get update'
* Download and install (the open source alternative to) java with 'sudo apt-get install openjdk-6-jre'
* Now the command 'java -version' should produce a version number, e.g.: java version "1.6.0_18"
* Download the latest stable version of ElasticSearch (0.20.x): wget http://github.com/downloads/elasticsearch/elasticsearch/elasticsearch-$VERSION.zip
* Unzip ElasticSearch 'sudo unzip elasticsearch-$VERSION.zip' (You'll need zip to unzip it.)
* Run it: 'sudo  elasticsearch-$VERSION/bin/elasticsearch -f' (foreground) or just  'sudo  elasticsearch-$VERSION/bin/elasticsearch' (background)
* Read the docs: http://www.elasticsearch.org/guide/reference/setup/installation.html