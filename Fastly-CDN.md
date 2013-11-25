### What do we need?

We can leave the standard HTTP headers as they are, and use Surrogate-Control (http://www.w3.org/TR/edge-arch) to control how fastly CDN caches content. We can also use their API to purge their systems as we require. We could setup two HTTP header tags, one for assets and static content and one for everything else so we can purge by tag, probably easiest to call a full purge on api.metacpan. 

### https://www.metacpan.org/

```
/_asset/ - 365 days cache

/static/ - ?

/search  - ?
```

### http(s)://api.metacpan.org

```
/api/user - set no cache header

/         - set cache
```