Beaker supports many languages and has a plugin API so you can add your own.     The current procedure and API have serious weaknesses and we plan on making major changes for version 2.0, though hopefully some problems can be fixed before then.

The main requirement is that you are able to wrap an HTTP server around your language, so that Beaker can send code to it for evaluation.

For example the [F# plugin](https://github.com/BayardRock/FsBeaker) was implemented by a 3rd party and is distributed independently of Beaker.

This guide does not assume you are able to compile Beaker, you just need a working downloaded application.  You will probably need to compile/develop in your own language.  You do need to edit and add files to Beaker though.  On Linux and Windows, Beaker is distributed as a zip file, and so its contents are easily accessible.  On Mac, if you have copied it to your /Applications folder, then you can access the contents at `/Applications/Beaker.app/Contents/Resources/dist`

If you can compile Beaker, then [this guide](https://github.com/twosigma/beaker-notebook/wiki/Importing-Plugins-from-IPython) is good for IPython-style backends.  [The API spec](https://github.com/twosigma/beaker-notebook/wiki/Eval-plugin-spec) has related information, but is just a start.

### Copy an Existing Plugin

Use an existing langauge as a starting point.  If there is already an IPython backend for your language then use our IPython plugin.  Otherwise, use Groovy.  The existing plugins are in `config/plugins/eval`.  The main components of each plugin are a javascript file for the client, and a python script to start the server.  Some of the languages also have a runtime to support things like autotranslation but you can get started without that.  So choose one to start with, copy the directory that contains it, and rename the files in.

### Link Beaker to It

Edit `core/src/main/web/plugin/init/addevalplugins.js` and add yours to the list, picking colors and a short name for your language's badge.  You should be able to run Beaker and add your language to a notebook via the Language manager (called the Plugin manager in old versions of Beaker), though to actually execute code it will still use the language from which you copied it, so far you have just cloned an existing language.

### Modify

Search inside the plugin files and change the names of the contents for your new language.  Make the python script start your HTTP server, and match up the REST calls from the client to your server.  That's it!

### Let us know

We are very interested in hearing about your work with Beaker, as well as any problems or questions you have.