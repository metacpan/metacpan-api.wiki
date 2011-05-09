You can extend the information that is available for your PAUSE ID by uploading a file `author-1.0.json` to the root directory of your PAUSE ID. The following is an example file which can be used as a template:

````
{
    "blog": [{
        "feed": "http://blogs.perl.org/users/brian_d_foy/atom.xml",
        "url": "http://blogs.perl.org/users/brian_d_foy/"
    }],
    "city": "Chicago",
    "country": "US",
    "donation": [{
        "id": "brian.d.foy@gmail.com",
        "name": "paypal"
    }],
    "email": ["brian.d.foy@gmail.com", "bdfoy@cpan.org"],
    "extra": {
        "some": "Stuff"
    },
    "location": {lat: 12.23, lon: 8.324},
    "name": "Allows utf8 in names",
    "openid": "someurl",
    "perlmongers": {
        "name": "Frankfurt.pm",
        "url": "http://frankfurt.pm"
    },
    "profile": [{
        "id": "B002MRC39U",
        "name": "amazon"
    },
    {
        "id": 1337,
        "name": "stackoverflow"
    },
    {
        "id": 1337,
        "name": "meta.stackoverflow"
    },
    {
        "id": "brad-gilbert",
        "name": "careers.stackoverflow"
    },
    {
        "id": "1071",
        "name": "oreilly"
    },
    {
        "id": "mo",
        "name": "irc.perl.org"
    }],
    "region": "IL",
    "website": ["http://www.pair.com/comdog", "http://about.me/brian_d_foy"]
}
````

Please save it in a file  called `author-1.0.json` and upload it 
to the root directory of your PAUSE 
directory. We are going to index these files once a day. Since you cannot
overwrite files, you need to supply a new version number when you do
changes. Please remove the old file to reduce the inode load on the CPAN
mirrors.

If you wish to add new fields please contact us. The "extra" field can
be used to store an arbitrary object. It is being serialized and then
stored in the backend and is available for full-text search.

If you already provided a `author.json` file to us, you can download the
transformed file from https://github.com/CPAN-API/cpan-api/tree/3ad5ad8506c18e4bc3caa6c1489db694e600dcb5/conf/authors/id
and upload it to your PAUSE directory.