If you want to run MetaCPAN locally (why not?), here are a few tips to get you started:

## Install ElasticSearch
You can download ElasticSearch at [[http://www.elasticsearch.org/download/]].  After you unzip it, run the following command: 

```sh
bin/elasticsearch -f
```

## Install cpanminus

If you haven't installed cpanminus already, see [[http://search.metacpan.org/#/showpod/App::cpanminus]]

## Manually Install Some Modules

```sh
cpanm Dist::Zilla::PluginBundle::JQUELIN
cpanm --force MooseX::Attribute::Deflator
```

## Clone the Git Repositories

```sh
git clone https://github.com/CPAN-API/cpan-api.git
cd cpan-api
git submodule init
git submodule update
```

## Install Dependencies 

```sh
dzil listdeps  | cpanm
```

## Create the ElasticSearch Index

```sh
bin/metacpan index --create --mapping
```
## Begin Indexing Your Modules

```sh
bin/metacpan release /path/to/cpan/authors/id/
```

You should note that you can index either your CPAN mirror or a minicpan mirror.  You can even index just parts of a mirror:

```sh
bin/metacpan release /path/to/cpan/authors/id/A
```

## Tag the Latest Releases

```sh
bin/metacpan latest
```

## Set Up Custom URL Endpoints

```sh
bin/metacpan server --port 5001 --cpan /
```

## Notes

For a full list of options:

```sh
bin/metacpan index --help
```

EV may seem to take forever to install because the test suite hangs, so you may have to install it without first running the test suite:

```sh
cpanm --notest EV
```