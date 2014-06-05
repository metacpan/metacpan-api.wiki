## Find All Distributions that shipped/provide a given Module/Package Name.
 
```perl
    my $results = $es->search(
      body  => {
        query  => { match_all => {}, },
        fields => [ 'file.path', 'file.author', 'file.release', 'file.date', '_source.module', 'file.distribution' ],
        filter => {
          and => [
            { term => { 'file.module.authorized' => 1 } },
            { term => { 'file.module.indexed'    => 1 } },
            { term => { 'file.module.name'       => 'HTTP::Request::Common' } },
          ]
        },
        sort  => { 'file.date' => 'desc' },
      },
      index => 'v0',
      type  => 'file',
      size  => 1024,
    );
```
Sample Output Record
```js
         {
            "_score" : null,
            "sort" : [
               1300623146000
            ],
            "_index" : "cpan_v3",
            "fields" : {
               "date" : "2011-03-20T12:12:26.000Z",
               "path" : "lib/HTTP/Request/Common.pm",
               "author" : "GAAS",
               "release" : "HTTP-Message-6.02",
               "_source.module" : [
                  {
                     "authorized" : true,
                     "indexed" : true,
                     "version" : "6.00",
                     "name" : "HTTP::Request::Common",
                     "version_numified" : 6
                  }
               ],
               "distribution" : "HTTP-Message"
            },
            "_id" : "5s5oFC_HxnXMlPJfzFpBGBdwwgc",
            "_type" : "file"
         }
```
### Excluding the places we expected to find it to find _nefarious_ namespace intruders

```perl
    my $results = $es->search(
      body  => {
        query  => { match_all => {}, },
        fields => [ 'file.path', 'file.author', 'file.release', 'file.date', '_source.module', 'file.distribution' ],
        filter => {
          and => [
            { term => { 'file.module.authorized' => 1 } },
            { term => { 'file.module.indexed'    => 1 } },
            { term => { 'file.module.name'       => 'HTTP::Request::Common' } },
            { not  => 
              { terms  => {
                'file.distribution' => [qw( libwww-perl HTTP-Message )]
              } }
            },
          ]
        },
        sort  => { 'file.date' => 'desc' },
      },
      index => 'v0',
      type  => 'file',
      size  => 1024,
    );
```
Sample Output Record ( yes, really )
```js
 {
            "_score" : null,
            "sort" : [
               1297121496000
            ],
            "_index" : "cpan_v3",
            "fields" : {
               "date" : "2011-02-07T23:31:36.000Z",
               "path" : "Apache-Test/lib/Apache/TestRequest.pm",
               "author" : "PHRED",
               "release" : "mod_perl-2.0.5",
               "_source.module" : [
                  {
                     "authorized" : true,
                     "indexed" : true,
                     "name" : "Apache::TestRequest",
                     "version_numified" : 0
                  },
                  {
                     "authorized" : false,
                     "indexed" : true,
                     "name" : "HTTP::Request::Common",
                     "version_numified" : 0
                  }
               ],
               "distribution" : "mod_perl"
            },
            "_id" : "Y_s7kcOdE_gl_CFn4zt8kOfybMM",
            "_type" : "file"
         },
```