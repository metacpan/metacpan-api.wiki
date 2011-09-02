# SysAdmin FAQ

## Manual maintenance issues

### How to reindex a missing module?

### Restarting services

The follwing services are set up:

````
metacpan-web
metacpan-api
metacpan-rrr
metacpan-watcher
elasticsearch
````

Each of those services can be restarted by calling `service $name restart` (as superuser). Both `metacpan-web` and `metacpan-api` can also be restarted by the `metacpan` user using the `rc` command, e.g. `rcmetacpan-web restart`.

### What is MySQL used for?

MetaCPAN uses Piwik for web analytics. It stores user logs and aggregated data in MySQL. The stats can be accessed via https://metacpan.org/piwik/.

### How to deploy a new version of MetaCPAN-API and MetaCPAN-Web?

Log in as the `metacpan` user (which loads perlbrew automatically), go to the appropriate folder (~/metacpan.org or ~/api.metacpan.org), pull from github and restart the service (`rcmetacpan-web restart` or `rcmetacpan-api restart`).

## Network/high level issues

### What is the procedure if the server is unreachable?

### Where are system monitoring reports stored?

The ElasticSearch status can be queried from within the box:

    $ curl localhost:9200/cpan/_status?pretty

http://munin.metacpan.org/org/metacpan.org/

http://nagios.omega.pqpq.de/

web
api
watcher

### Where are backups stored



