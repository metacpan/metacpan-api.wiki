## Information about the booking server setup

After a long period of it not really being in a good shape, we now have a new server at booking (bk.metacpan.org), which can serve as a backup. It is hosted and maintained by the booking.com staff, but several metacpan developers have user-level access.

#### Contacting the booking staff

Dennis Kaarsemaker (Seveas) hangs out in #metacpan-cabal. Also reachable via [email](mailto:dennis.kaarsemaker@booking.com), and via phone for more urgent issues (+31207153409)

#### Users with access

```
$ ldapsearch -LLL -x '(gidNumber=1005)' uid | sed -ne s/uid:.//p ;\
   getent group mcp | sed -e s/.*:// -e s/,/\nn/g
mo
clinton
leo
olaf
rafl
```
These users do not have root-level access, but can restart the elasticsearch and metacpan daemons via sudo. Sudo can also be used to become the metacpan or perlbrew users and work on the code or install packages. Note that new dependencies will be automatically installed by puppet, which runs `cpanm --installdeps` on the www and api directories each run.

#### Server, OS and configuration details

The server runs CentOS 6. The booking admins have their own puppet setup, which is incompatible with the metacpan-puppet repository for various reasons, but Dennis volunteers to maintain metacpan specific configs based on that repository.

Some hardware details:

* HP BL460c G7
* 4x hex-core Intel Xeon L5640
* 48GB memory
* 2x300GB disks in raid 1

Some software details:
* There is a CPAN mirror in /srv/CPAN, which is also used as a CPAN mirror for other machines in this network.
* Metacpan lives in /srv/metacpan
* Elastic search is on version 1.1, and its data lives in /var/lib/elasticsearch
* Perlbrew is maintained by puppet, including all dependencies for the metacpan code
* All other packages that are puppetized on other servers are also available on this one, albeit in the versions that CentOS and EPEL make available

#### Network setup

The bk.metacpan server does not have a public IP address. That IP address lives on the firewall, which does a NAT to a 10.0.0.0/8 address that lives on the bk.metacpan server. There is no SNAT on incoming connections though, so nginx sees the normal client IP.

The firewall doesn't allow many outgoing connections. Notable exceptions are git and ssh for cloning repos. For http, https, ftp and rsync you can set `http_proxy`  and the like in your shell. The proxy lives on a host called webproxy, port 3128

#### Old host

The bk.metacpan.org IP address now points to the new host. The old host will remain accessible from the new one for a few more weeks, its name is mcp-1 and can be contacted via SSH.