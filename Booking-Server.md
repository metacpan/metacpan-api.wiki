## Information about the booking server setup

### Proxy Setup

The box doesn't pass a reverse proxy (it does get NAT'ed by the firewall though). But you cannot connect directly to outside hosts from the box, for that one must use a proxy.

git:// urls do work, for https?:// urls you set https?_proxy in your environment.
