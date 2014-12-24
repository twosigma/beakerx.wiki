Beaker supports many languages and has a plugin API so you can add your own.  This page documents how to do that, [the API spec](https://github.com/twosigma/beaker-notebook/wiki/Eval-plugin-spec) has related information.  The current procedure and API have serious weaknesses and we plan on making major changes for version 2.0, though some problems can be fixed before then.

For example the [F# plugin](https://github.com/BayardRock/FsBeaker) was implemented by a 3rd party and is distributed independently of Beaker.

This guide does not assume you are able to compile Beaker, you just need a working downloaded application.  You will probably need to compile/develop in your own language.  You do need to edit and add files to Beaker though.  On Linux and Windows, Beaker is distributed as a zip file, and so its contents are easily accessible.  On Mac, if you have copied it to your /Applications folder, then you can access the contents at `/Applications/Beaker.app/Contents/Resources/dist`

### Copy an Existing Plugin

Use an existing langauge as a starting point.  Python3 is the canonical IPython language, and if you have an IPython-style server for your language then this is a good choice to copy.  Otherwise, use Groovy.  The existing plugins are in `config/plugins/eval`.  