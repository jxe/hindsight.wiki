Hindsight is currently an umbrella repo for several closely related projects:

* **libusage** - a library for instrumenting chrome (and later, android and ios) and generating detailed profiles of your use of various websites/apps. Tracking not only the minutes you spend on various websites, but notifications and whether they bring you back, activities performed at the sites, indirect attribution of time spent due to links from a recommender site to a content site, etc.  To instrument chrome, we call LibUsage.on(), and thereafter calls like LibUsage.getUsage("https://facebook.com") will return an [[Engagement]].

* **ReviewKit** - a client-side UI library for collecting review information from a user based on an [[Engagement]] and posting it as a [[Review]] to a CollectiveExperienceStore

* **CXStore** - a client SDK for posting [[Reviews]] and for navigating the wisdom formed from many users' reviews.  Currently writes to a firebase.

* **CXAdminPages** - a web interface for performing moderating, topic pruning, etc, and other administration and data mining, on a CollectiveExperienceStore
