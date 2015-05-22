Hindsight is an umbrella repo for several closely related projects:

* **libusage** - a library for instrumenting chrome (and later, android and ios) and generating detailed profiles of your use of various websites/apps. Tracking not only the minutes you spend on various websites, but notifications and whether they bring you back, analyzing activities performed at the sites, attributing time spent because of links to the site that presented the link, etc.  To instrument chrome, we call LibUsage.on(), and thereafter calls like LibUsage.getUsage("https://facebook.com") will return an [[Engagement Spec]].

* ...