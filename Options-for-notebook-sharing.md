###Option 1: Host a 'notebook viewer' (static html/js) that accepts a notebook as a query parameter

This is what IPython does: http://nbviewer.ipython.org/

We would want an option within Beaker to save the notebook file in the cloud and generate the notebook viewer link.

**Services we could integrate with**

* GitHub Gist
* Dropbox
* Pastebin
* Google Drive
* Blogger

**Pros**

* Can be used with .bkr stored anywhere on web
* The same .bkr file can be used with the viewer and opened in Beaker

http://nbviewer.ipython.org/gist/minrk/4982809
is the documentation for how ipython does this.  the 2nd method didn't work for me even though i tried really hard.  the 1st method works fine -- jist posts anonymously to github.

**Cons**

* Can't be used with notebooks in non-public locations
* Users have to trust that we'll keep the viewer page up (though the source for that page will be open)
* Need to scrape the .bkr file out of the service hence it's vulnerable to changes in their formatting.
* Need to confirm that this doesn't violate the ToS for the service.  In theory, they could block us.
* Service must allow CORS (if integrating in browser).

There are two ways to implement this option:
* integrating the notebook and the viewer in the service (this is what nbviewer.ipython.org does)
* integrating in the browser

###Option 2: Export a self-contained HTML file that contains the notebook and everything needed to view it

We would want options to either download the file or save it to the cloud.

**Services we could integrate with**

* Dropbox
* JsBin?

**Pros**

* Completely self contained - could be used on secure sites / intranets

**Cons**

* Bigger files
* No separation between model and view



