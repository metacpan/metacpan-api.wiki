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

## Comparing responses (testing against uncached backend)

Caching is hard, and has introduced problems in the past.  If you need to test requests against the real, uncached backends, you can use a proxy and a static IP.  For example, api.metacpan.org (as of 25 Nov 2013):

```
plackup -p 9200 -MPlack::App::Proxy -e '
    my $p = Plack::App::Proxy->new(remote => "http://46.43.35.68", preserve_host_header => 1)->to_app;
    sub {
        $_[0]->{HTTP_HOST} = "api.metacpan.org:80";
        $p->(@_);
    }
' 
```