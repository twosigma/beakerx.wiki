#Options

###Option 1: Host a 'notebook viewer' (static html/js) that accepts a notebook as a query parameter

This is what IPython does: http://nbviewer.ipython.org/

We would want an option within Beaker to save the notebook file in the cloud and generate the notebook viewer link.

Pros

* Can be used with .bkr stored anywhere on web
* The same .bkr file can be used with the viewer and opened in Beaker

Cons

* Can't be used with notebooks in non-public locations

###Option 2: Export a self-contained HTML file that contains the notebook and everything needed to view it

We would want options to either download the file or save it to the cloud.

Pros

* Completely self contained - could be used on secure sites / intranets

Cons

* Bigger files
* No separation between model and view

#Services to integrate with

###Services that can render HTML

* Dropbox
* JsBin?

###Services that could host the .bkr file

* GitHub Gist
* Dropbox
* Pastebin
* Google Drive