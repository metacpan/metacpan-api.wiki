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

### How to deploy a new version of MetaCPAN-API and MetaCPAN-Web?


## Network/high level issues

### What is the procedure if the server is unreachable?

### Where are system monitoring reports stored?

Is there a munin monitor or something?

web
api
watcher

### Where are backups stored



