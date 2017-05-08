If the user gives their consent, Beaker reports anonymous usage events to its developers via Google Analytics.  We collect this information so that we can better understand how Beaker is used, and hence improve it.  This page documents the what/when/how of collection, as well as how to access that information.  We plan on sharing the data we collect, and though it will take some time to get there, as a token of that intention we have already posted [one graph with our web site traffic](https://twitter.com/spot/status/473469553369157632).

## Consent

When Beaker runs for the first time, the user is prompted to consent to usage reporting.  Their answer is stored in their preferences file, `~/.beaker/v1/config/beaker.conf.json`, under the key "allow-anonymous-usage-tracking".

Nothing is reported until this question is answered in the affirmative.

## What/When Beaker Collects

Every event reported through Google includes basic information such as your OS and browser version, language, country and region, etc.

In addition, the Beaker application reports the following events to Google Analytics:
* Application start (version string, eg "v0.52.4")
* Cell evaluation (language plugin eg "R" or "IPython")
* Notebook open (source type eg "file" or "ipynb")
* Tick (count of 1-minute intervals that UI events 'click' or 'keypress' take place)

The notebook open event reports not the filename, but just whether the notebook was opened from a file, or converted from an IPython notebook.

## How Beaker Collects

Beaker includes the [Google Analytics](https://developers.google.com/analytics/resources/concepts/gaConceptsTrackingOverview) library www.google-analytics.com/analytics.js when it starts.  The library is loaded unconditionally.  Events are reported back to Google via HTTP GET requests to the www.google-analytics.com domain, with the collected information attached via URL parameters.

## Access to the Data

The standard information is easily accessible in GA.  The custom events are harder to find.  In Google Analytics, go into the Customization tab.  There are 4 custom reports used, and each one has a single metric and dimension.  The pairs are (metric on the left, dimension on the right):
* "beaker app start count" / "beakerVersion"
* "evaluation count" / "pluginName"
* "file open" / "notebookType"
* "tick" / "Event Action"

For more information, see [Google's doc](https://developers.google.com/analytics/devguides/platform/customdimsmets)