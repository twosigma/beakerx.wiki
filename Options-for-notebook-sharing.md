#Options

###Option 1: Host a 'notebook viewer' (static html/js) that accepts a notebook as a query parameter

This is what IPython does: http://nbviewer.ipython.org/

We would want an option within Beaker to save the notebook file in the cloud and generate the notebook viewer link.

###Option 2: Export a self-contained HTML file that contains the notebook and everything needed to view it

#Services to integrate with

###Services that can render HTML

* Dropbox
* JsBin?

###Services that could host the .bkr file

* GitHub Gist
* Dropbox
* Pastebin
* Google Drive