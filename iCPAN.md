
Eventually, iCPAN will require a web service.  Primarily this app is meant to be an offline tool.  We don't want to change that functionality, but there are many good reasons for having online access as well.  What will likely happen is that the user will be able to force the app to remain in offline mode or opt to use online resources as well.

Some online resources which we'd like to take advantage of:

* Linking to module source code
* Getting information on open bugs in a modules GitHub issues list
* Getting a list of how many modules depend on a given module (CPAN dependents)
* Module up and down voting
* Facebook "like" buttons
* Getting a JSON object with the contents of a module's META.yml file
* Updating an app's database on demand, so that app store updates aren't required to push new modules to the app

This area of the wiki should be used by the web service project members to map out some ideas on how best to go about this.  [[Elastic Search|http://www.elasticsearch.com/]] has been suggested as one way of providing this API.
