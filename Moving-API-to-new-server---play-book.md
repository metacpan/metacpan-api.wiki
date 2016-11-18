# Play book for moving v1 API into production

## Backup live custom data
```
ssh bm-mc-01.metacpan.org
sudo su - metacpan
cd /home/metacpan/metacpan-api
~/bin/metacpan-api-carton-exec  ./bin/metacpan backup --index cpan --type favorite
~/bin/metacpan-api-carton-exec  ./bin/metacpan backup --index cpan --type author
~/bin/metacpan-api-carton-exec  ./bin/metacpan backup --index user
```

## Copy to lw-mc-03
```
cd /home/metacpan/metacpan-api/var/backup
scp 2016-11-18-* leo@lw-mc-03.metacpan.org:/tmp/
```

## Import to lw-mc-03
```
ssh lw-mc-03.metacpan.org
sudo su - metacpan
cd ~/metacpan-api
~/bin/metacpan-api-carton-exec ./bin/metacpan backup --type author --restore /tmp/2016-11-18-cpan-author.json.gz
~/bin/metacpan-api-carton-exec ./bin/metacpan backup --type favorite --restore /tmp/2016-11-18-cpan-favorite.json.gz
~/bin/metacpan-api-carton-exec ./bin/metacpan backup --type user --restore /tmp/2016-11-18-user.json.gz
```

## Update Github OAuth token

Switch over in the config repo

## Update Fastly

## Update clientinfo.metacpan.org

