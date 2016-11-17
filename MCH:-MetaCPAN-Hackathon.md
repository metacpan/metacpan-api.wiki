Nov 17 - 20 @ ServerCentral in Chicago

- ServerCentral 111 W. Jackson Blvd. Suite 1600 Chicago, IL 60604

- [Apartments 402 and 408, 1540 W Fullerton Ave, Chicago](http://www.booking.com/directions.en-us.html?hotel_id=1683473)  | [Street view](https://www.google.co.uk/maps/place/1540+W+Fullerton+Ave,+Chicago,+IL+60614,+USA/@41.9251541,-87.6673284,3a,75y,347.87h,96.9t/data=!3m7!1e1!3m5!1s5DDSjhdIiuwamddQrwPq9Q!2e0!6s%2F%2Fgeo0.ggpht.com%2Fcbk%3Fpanoid%3D5DDSjhdIiuwamddQrwPq9Q%26output%3Dthumbnail%26cb_client%3Dmaps_sv.tactile.gps%26thumb%3D2%26w%3D203%26h%3D100%26yaw%3D24.113106%26pitch%3D0%26thumbfov%3D100!7i13312!8i6656!4m5!3m4!1s0x880fd2e551e19067:0xe1561325679bf4e3!8m2!3d41.9253631!4d-87.667363)
- Check in: November 16, 2016  from 4:00 PM
- Check out: November 20, 2016  11:00 AM

- Dinner Wednesday take-away from - http://pequodspizza.com/chicago/ | or some people might want to go to it [map](https://www.google.com/maps/place/2207+N+Clybourn+Ave,+Chicago,+IL+60614/@41.9239137,-87.6674701,17z/data=!4m5!3m4!1s0x880fd2e43fdc337f:0x25a52a204b03fa40!8m2!3d41.921931!4d-87.6643075?hl=en) 

# Goals / plans for the MetaCPAN Hackathon

- [API Tickets](https://github.com/metacpan/metacpan-api/issues?q=is%3Aissue+is%3Aopen+label%3Ameta%3A%3Ahack)
- [Web Tickets](https://github.com/metacpan/metacpan-web/issues?q=is%3Aissue+is%3Aopen+label%3Ameta%3A%3Ahack)

#### Switch to new ES index

- Review ES configuration and indexing is optimal and does not need a re-index (PRE MC::Hack)
- Look at snapshots/backups
- Migrate user data

#### Fix:

- Login / rating problem to be fixed
- Counting of feature requests/roadmap as "issues" (perhaps via whitelist tags etc)

#### Discuss, make plans, work on:

- Improve search results to match expectations!
  - How do we test we are improving it? (Joel is working on this)
  - [Suboptimal searches to improve](https://github.com/metacpan/metacpan-web/issues/1231)
- Improve `Perl` releases
  - [Perl not returning in searches](https://github.com/metacpan/metacpan-web/issues/1752)
  - [Perl not auto indexing](https://github.com/metacpan/metacpan-api/issues/362)

- Unified logging system in place (Logstash/Kibana - ES 5 on a BM box)?

- ES backup / restore / reindex processes we should have documented

- Postgres data source (and infrastructure)

- Cleaning up code...
  - Move some search queries from web to api..
    So avoiding duplication in clients... should have a separate namespace? - warnings about usage?...
  - Documentation
  - Tests
  - Gutting or reworking async in metacpan-web

- Can we re-index to a new index without taking down the primary (for re-building from scratch)?

- How does/could full reindex/rebuilding of data preserve the point-in-time "was this release authorized?" values?  
  - Currently seems to only check the current 02packages + 06perms.
  - May be performance hit since it needs looking up for all ~300k releases, but it seems important to get right if MetaCPAN's API is to be used by CPAN clients.

# Confirmed Attendees
* Olaf Alders
* Leo Lapworth (Ranguard)
* Mickey Nasriachi
* Joel Berger
* Thomas Sibley (trs)
* Brad Lhotsky (reyjrar)

# Flight details:
- Leo
   - LHR->ORD BA1544, 11:50 Wed 16 Nov 2016 (arriving Wed, get to apartment 4ish local time)
   - ORD->LHR BA1543, 19:00 Sun 20 Nov 2016
- Olaf
   - YTZ ✈ MDW PD397, 21:25 Wed 16 Nov 2016 (arriving Wed apartment 11pm ish)
   - MDW ✈ YTZ PD394, 19:35 Sun 20 Nov 2016
- Mickey
   - AMS->ORD LH9154, 13:20 Tue 15 Nov 2016  (arriving on Tuesday)
   - ORD->MUC LH435, 21:35 Sun 20 Nov 2016
   - MUC->AMS LH2306, 14:40 Mon 21 Nov 2016
- Thomas
   - SEA ✈ ORD UA670, **arriving** 19:35 Wed 16 Nov 2016
   - ORD ✈ SEA ASA21, **departing** 19:50 Sun 20 Nov 2016
- Graham
   - BWI->ORD NK369, 18:57 Thu 10 Nov 2016 (arrived already!)
   - ORD->BWI NK992, 20:27 Sun 20 Nov 2016
- Brad
   - OAK ✈ MDW SW2167, 21:05 Wed 16 Nov 2016 (arriving Wed apartment 10pm ish)
   - MDW ✈ OAK SW2427, 08:10 Sun 20 Nov 2016