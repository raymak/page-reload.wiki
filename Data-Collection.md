The `page-reload` [Shield study](https://wiki.mozilla.org/Firefox/Shield/Shield_Studies) logs a participant's Firefox usage data that is related to reloading web pages and problems in a page. In particular, it collects:

- when a page is reloaded as well as the method used for reloading (e.g. modifier keys)
- the hostname (e.g. facebook.com, maps.google.com) of reloaded pages
- whether the page has HTML5 video or flash objects in it
- participant's interaction with the prompts

NOTE: in private browsing mode no data is collected

The collected data is transferred through Shield [Telemetry](https://wiki.mozilla.org/Telemetry) pings to Mozilla along with the usual [environment ping](http://gecko.readthedocs.io/en/latest/toolkit/components/telemetry/telemetry/data/environment.html) data from Telemetry. 

The schema for messages sent to Telemetry can be found [here](https://github.com/raymak/page-reload/blob/master/schemas/schema.json).
