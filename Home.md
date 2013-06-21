# What is MetaCPAN?

The CPAN is one of the best things about Perl.  [[http://search.cpan.org]] goes a long way towards making the CPAN searchable, but it could be so much better.  The code behind [[http://search.cpan.org]] is not open source (that we know of), so we're not able to contribute back to it.  Instead of coding a replacement for search.cpan.org, we're proposing a free, open web service which will provide useful data about CPAN distributions, modules and authors.  

Take [[http://cpanratings.perl.org]] as an example.  There is no simple way (which we know of) to query a web service in order to get a module's rating.  As it stands, you need to download a .csv file, parse it and then extract the data you're looking for.  This would be much easier to use if you could simply query a web service, receive a JSON data structure and then be on your way.  

## Get to Know the Project

We're just in the very early stages, but if you want to play with it, check out the [[Beta API documentation|Beta-API-docs]].  

## Installation

[[How to Install MetaCPAN|Installation]]

## Upload author meta data

[Screencast by szabgab](http://szabgab.com/blog/2011/07/metacpan-is-awesome.html)

[[How to Upload Author Meta Data]]

## Roadmap

Currently, MetaCPAN is developed as part of a Google Summer of Code project. The project'S roadmap can be found at https://www.pivotaltracker.com/projects/252059 (enable the ICEBOX to see upcoming tasks).

Please contribute to the spec on [[tagging]].

## Join the Discussion

You can also join us on our mailing list: [[http://lists.scsys.co.uk/cgi-bin/mailman/listinfo/metacpan]]
([old list archive](http://groups.google.com/group/cpan-api))

And on irc: #metacpan on irc.perl.org

[[Add your ideas here|Ideas]]

## Getting Started

Initially this project was proposed as a web service which could be used specifically by iCPAN, an iPhone application which keeps an offline version of most CPAN modules.  Here's [[a brief synopsis|iCPAN]] of what we were thinking.

Here's a loosely organized list of topics which merit further discussion:

* [[Minutes|minutes-2010-10-28]] from the first proper meeting to discuss this new web service 
* [[Minutes|minutes-2010-11-25]] from the second meeting
* [[Sponsors]] and expense tracking
* [[Sample JSON Objects|JSON]] which this service will consume and expose
* [[Brainstorming]] of ideas of setup
* [[Installing ElasticSearch]] - How to get your own copy of ElasticSearch up-and-running