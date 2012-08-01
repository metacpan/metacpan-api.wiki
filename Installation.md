If you want to run MetaCPAN locally (why not?), here are a few tips to get you started:

## Install ElasticSearch
You can download ElasticSearch at [[http://www.elasticsearch.org/download/]].  Make sure you download the latest version. After you unzip it, run the following command: 

```sh
bin/elasticsearch
```

If you are unable to access [[http://localhost:9200]] (give it a few seconds) you should kill the elasticsearch process and run it in foreground to see the debug output

```sh
bin/elasticsearch -f
```

If you get a "Can't start up: not enough memory" error when trying to start ElasticSearch, you likely need to update your JRE.  On Ubuntu:

```sh
# fixes "not enough memory" errors
sudo apt-get install openjdk-6-jre
```

(Note: If you intend to try indexing a full mini-cpan, you may find that ElasticSearch wants to use more open filehandles than your system allows by default. [This script](https://gist.github.com/3230962) can be used to start ES with the appropriate ulimit adjustment).

## Install cpanminus

If you haven't installed cpanminus already, see [[https://metacpan.org/module/App::cpanminus]]

## Clone the Git Repositories

```sh
git clone https://github.com/CPAN-API/cpan-api.git
cd cpan-api
git submodule init
git submodule update
```

Create a new file `metacpan_server_local.conf` having following content:
```
cpan /full/path/to/cpan
```

## Install Dependencies 

```sh
dzil authordeps --missing | cpanm
dzil listdeps --missing | cpanm
```

## Run the test suite

The test suite accesses ElasticSearch on port 9900:
```sh
bin/elasticsearch -f -Des.http.port=9900 -Des.cluster.name=testing
```

```sh
prove -lv t/
```

The test suite has to pass all tests.

## Create the ElasticSearch Index

```sh
bin/metacpan mapping --delete
```

`--delete` will drop all indices first to clear the index from test data.

## Begin Indexing Your Modules

```sh
bin/metacpan release /path/to/cpan/authors/id/
```

You should note that you can index either your CPAN mirror or a minicpan mirror.  You can even index just parts of a mirror:

```sh
bin/metacpan release /path/to/cpan/authors/id/{A,B}
```

## Tag the Latest Releases

```sh
bin/metacpan latest --cpan /path/to/cpan/
```

## Index Author Data

```sh
bin/metacpan author --cpan /path/to/cpan/
```

Note that minicpan doesn't provide the 00whois.xml file which is used to generate the index; you will have to download it manually (it is in the authors/ directory) in order to index authors.

    wget -O /path/to/cpan/authors/00whois.xml cpan.cpantesters.org/authors/00whois.xml

It also doesn't include author.json files, so that data will also be missing unless you get it from somewhere else.

## Set Up Proxy in Front of ElasticSearch

Start API server on port 5000

```sh
plackup
```

This will start a single-threaded test server. If you need extra performance, use `starman` instead.

## Notes

For a full list of options:

```sh
bin/metacpan release --help
```

EV may seem to take forever to install because the test suite hangs, so you may have to install it without first running the test suite:

```sh
cpanm --notest EV
```