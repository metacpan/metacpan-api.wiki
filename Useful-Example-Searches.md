## Find All Distributions that shipped/provide a given Module/Package Name.

Blah 

    my $results = $es->search(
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
      index => 'v0',
      type  => 'file',
      size  => 1024,
    );

### Excluding the places we expected to find it to find _nefarious_ namespace intruders

Blah

    my $results = $es->search(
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
      index => 'v0',
      type  => 'file',
      size  => 1024,
    );
