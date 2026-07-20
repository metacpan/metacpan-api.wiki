If you have a feature suggestion, but don't have accompanying code, you can post it here for tracking and further discussion.

## Searching

#### Searches input formats (e.g. regexes)
 * [Regex search](/CPAN-API/metacpan-web/issues/953)
 * [Regex like string](/CPAN-API/metacpan-web/issues/109)
 * [Type-based searches nicht à la search.cpan.org](/CPAN-API/metacpan-web/issues/287)
 * [CPAN test report format](/CPAN-API/metacpan-web/issues/547)

#### Elastic search
 * [Don't use prefix queries/filters](/CPAN-API/metacpan-web/issues/740)
 * [Index 06perms](/CPAN-API/metacpan-web/issues/641) | [see also 462](/CPAN-API/metacpan-web/issues/462) | [see also 952](/CPAN-API/metacpan-web/issues/952)
 * [split out the pause ID, email address and put them in separate fields](/CPAN-API/metacpan-web/issues/826) - so can list author's contributions on author page

#### SEO
 * [Support http](/CPAN-API/metacpan-web/issues/714) - for stumbleupon etc

## Results

#### Not expected results
 * [FCGI has unusual setup; search results show version.pm](/CPAN-API/metacpan-web/issues/709) 

#### Improved results / links
 * [Flag unauthorised releases](/CPAN-API/metacpan-web/issues/706)
 * [Orphan dists get presented with a wrong / confusing link](/CPAN-API/metacpan-web/issues/707)
 * [Wrong previous versions and not found links](/CPAN-API/metacpan-web/issues/982)
 * [Find license / abstract even when not in META](/CPAN-API/cpan-api/issues/328)
 * [Change log parser improvement](/CPAN-API/metacpan-web/issues/1474) 

#### RSS / Subscription
 * [Add changes to RSS](/CPAN-API/metacpan-web/issues/989)
 * [Subscribe to modules for notification](/CPAN-API/metacpan-web/issues/327)

#### New searches
 * [List of new modules](/CPAN-API/metacpan-web/issues/326)
 * [CPAN News: Following modules, authors, and author blogs](/CPAN-API/metacpan-web/issues/799)

## Account
 * ['star' dists](/CPAN-API/metacpan-web/issues/413) - to flag interest instead of approval
 * [More info on account links](/CPAN-API/metacpan-web/issues/961)
 * [Login via OpenID](/CPAN-API/metacpan-web/issues/254)
 * [Delete all information](/CPAN-API/metacpan-web/issues/1040) associated with an account
 * [Merge two accounts](/CPAN-API/metacpan-web/issues/1040)

## User pages - a public page for every user (even non-authors)
 * Links to favs
 * Other meta info
 * [Users who have X profile, e.g. twitter](/CPAN-API/metacpan-web/issues/1099)
 * [Filter favs](https://github.com/CPAN-API/metacpan-web/issues/1408)

## Author
 * [Show releases superceded by newer releases of other authors](/CPAN-API/metacpan-web/issues/458) 
 * [Author newsfeed mashup of github and twitter activity](/CPAN-API/metacpan-web/issues/110)
 * [Show who ++'ed my modules](/CPAN-API/metacpan-web/issues/814)
 * [Google Analytics For Module Pages](/CPAN-API/metacpan-web/issues/888)
 * [Add bitcoin and paypal donations](/CPAN-API/metacpan-web/issues/675)
 * Add link to CPANTS (e.g. http://cpants.cpanauthors.org/author/ETHER) and include Kwalitee ranking - small
 * [Notify the author (by E-mail/etc.) when MetaCPAN was unable to index a new release of the distribution, while mentioning the error](/CPAN-API/metacpan-web/issues/1051) 
 * CPANTester pass/fail count on each listed module (helps the author see especially on old/stable modules, helps others quickly assess trustworthiness of authors)
 * Show IRC nickname of author on profile page

## UI

 * [Mobile / print friendly UI](/CPAN-API/metacpan-web/issues/748)
 * [Rating UI](/CPAN-API/metacpan-web/issues/542)
 * [Font too small](/CPAN-API/metacpan-web/issues/997)
 * [Link to changes](/CPAN-API/metacpan-web/issues/1511)

#### Profile
 * [No warning about leaving page profile page with unsaved edits](/CPAN-API/metacpan-web/issues/804)

#### Recent pages
 * ["Recent" page with more precise timing?](/CPAN-API/metacpan-web/issues/780)
 
#### Changes file

 * [use anchor tags in Changes file for each version](/CPAN-API/metacpan-web/issues/718)
 * [Handle GNU style files vs Changlog](/CPAN-API/metacpan-web/issues/754)
 * [BLOG feed](/CPAN-API/metacpan-web/issues/1555) - more than just changes (should be discussed with #toolchain)

#### Search results
 * [when a search only returns one item, just display that item](/CPAN-API/metacpan-web/issues/777)
 * [Show reverse dependency count in list](/CPAN-API/metacpan-web/issues/793) | [see also 913](/CPAN-API/metacpan-web/issues/913) | [see also 922](/CPAN-API/metacpan-web/issues/922) | [see also 764](/CPAN-API/metacpan-web/issues/764) | [see also 883](/CPAN-API/metacpan-web/issues/883)
 * Split reverse dependencies out by phase (configure, build, runtime, test, develop)
 * [Anchor to code examples](/CPAN-API/metacpan-web/issues/833)
 * [order date - e.g. author page](/CPAN-API/metacpan-web/issues/241)

#### Distribution
 * [Include author from META in the "Contributors" Section](https://github.com/CPAN-API/metacpan-web/issues/1090)
 * ["Ignore Whitespace" switch in diff view](/CPAN-API/metacpan-web/issues/813) - small
 * [Link to site that generates epub/pdf from pod](/CPAN-API/metacpan-web/issues/473) - http://perlybook.org/
 * [List all authors with comaint](/CPAN-API/metacpan-web/issues/739)
   * Here's a [mock-up](http://buzzword.org.uk/2014/credits-stuff/MooseX-Types.html) for how it could look.
 * [Show if abandoned](/CPAN-API/metacpan-web/issues/653)
 * [Track and report on views/downloads](/CPAN-API/metacpan-web/issues/794) - Large - maybe via fastly and streaming logs?
 * [Display primary author](/CPAN-API/metacpan-web/issues/940)
   * Here's a [mock-up](http://buzzword.org.uk/2014/credits-stuff/MooseX-Types.html) for how it could look.
 * [Pod -> syntax highlighting hints for code blocks](/CPAN-API/metacpan-web/issues/605)
 * [provide and show status images](/CPAN-API/metacpan-web/issues/890)
 * [unhelpful =head1 NAME fix?](/CPAN-API/metacpan-web/issues/885)
 * [source with Line directives to show multiple line number columns](/CPAN-API/metacpan-web/issues/958)
 * [prereq diff](/CPAN-API/metacpan-web/issues/995)
 * Show CPANTS score (percentage) next to the CPANTS link in left sidebar - small
 * in the page https://metacpan.org/release/RJBS/perl-5.18.0 , the "Go to version" select box in the left sidebar lists numerified entries like "5.018001 DEV (RJBS on 2013-08-04)". change this to display the full version number string, such as "perl-5.18.1-RC2 DEV (RJBS on 2013-08-04)" please.
 * indicate whether the distribution is marked as needing help (comaint held by the PAUSE id NEEDHELP, ADOPTME or HANDOFF)
* Show minimum required perl version for a module/distribution somewhere, if it is retrievable, so that one can see it without looking at the source. (If you are like me you will look at the source anyway sooner or later, but still! :-)
 * [Reverse dependency count](https://github.com/CPAN-API/metacpan-web/issues/1496)
 * Provide OS and package information if the distribution is packaged ([Linux](/CPAN-API/cpan-api/issues/154), [Debian](/CPAN-API/metacpan-web/issues/919), [ActiveState](/CPAN-API/metacpan-web/issues/391), RedHat, etc).
 * The MD5 (or option to see it) for each distribution should be displayed, ideally close to the download link.
 * When a new distribution is seen in the CPAN Index for the first time, set its river data to zero dependencies.
 
## Misc


* Add a `/repository/<dist name>` to [redirect to the current repo for an dist](/CPAN-API/metacpan-web/issues/1512)
- [x] Host [github-meets-cpan](http://github.com/plu/github-meets-cpan).  Low traffic.
* Help [Make CPAN better](/CPAN-API/metacpan-web/issues/1108)
* [SEOLinks](SEOLinks) - What we'd like to get switched over to help people find MetaCPAN in the first place
* Prominent button to [Create your own CPAN module] - could link to other information, tips to get started, how to use PAUSE.   Basically lots of people browse, give an obvious entry point to get tips, or learn how to create and upload a module.
* Include an upcoming Perl Events calendar on the metacpan home page as a way to encourage participation in Perl workshops and conferences.
* Add a pod2html page similar to [search.cpan's pod2html]( http://search.cpan.org/pod2html) so people can see what their POD will look like on metacpan.
* Allow to view `.html` files in dist. Like `search.cpan.org` allow [link1](http://cpansearch.perl.org/src/RURBAN/illguts-0.49/slides/s1.html), [link2](http://cpansearch.perl.org/src/RURBAN/illguts-0.49/index.html)
* Make [metadata available as RDF](https://github.com/metacpan/metacpan-web/issues/2222)