Some of the languages that Beaker supports, like Groovy and Scala, are included in the application and should work right out of the box.  But others, such as Python and R, need to be downloaded and installed separately.  If you get them by following the instructions on our [Getting Started](http://beakernotebook.com/getting-started) page, then they should just work.

But if you install one of them differently, or you already have your own version, then you might need to tell Beaker where to find it.  That's done by editing the preferences file as explained below.  If you have multiple versions of Python (sometimes known as "virtualenvs") then you will also need to use this file so Beaker knows which one to use for its Python languages.

The preferences file is located in `~/.beaker/v1/config/beaker.pref.json` (the leading tilde means your home directory).  You should only edit this file while Beaker is not running.

The main thing you can set for each language is a folder where the language's implementation binaries are found.  Here is an example file:

    {
      "languages" : {
        "IPython" : {
          "path" : "/Users/beaker/anaconda/bin"
        },
        "Python3" : {
          "path" : "/Users/beaker/anaconda/envs/py3k/bin"
        }
      },
      "pref-format" : "1",
      "advanced-mode" : false,
      "allow-anonymous-usage-tracking" : true
    }

The file is in [JSON](http://json.org/) format (note that comments are not supported).  Each language has a subsection of the `languages` section, and the `path` field has a string value which is the directory where the binaries implementing that language should be found.  This example tells Beaker that IPython is found in `/Users/beaker/anaconda/bin`, and Python3 is in `/Users/beaker/anaconda/envs/py3k/bin`.

Note that on Windows, file paths normally contain backslashes (`\`) and since that is a quote character in JSON,
you need to double them, like this:

    "path" : "C:\\Users\\Beaker\\anaconda\\envs\\py3k"

Note that this path field is a *folder* that contains a bunch of commands, python and ipython among them.  On Mac and Linux Usually it ends in "bin", but for Python on Windows it does not.  It would not be a command like "python3" or "ipython".  Also, on Windows don't use the "Scripts" subdirectory.

In addition to the path, you can also set command-line options to be passed to the backend.  This is useful for JVM-based languages to control the size of the heap.  For example, to give Groovy a heap of 8GB, use the following:

    "Groovy" : {
      "options" : "-Xmx8g"
    }

These options are appended to any you give on Beaker's command-line with the `--plugin-option` option.  To give more than one option, just use a list:

    "Scala" : {
      "options" : ["-Xmx8g", "-Xss25m"]
    }

If you have a Python virtualenv and you are not sure what path corresponds to it, then in a terminal activate that virtualenv and then say `which ipython` to print out the path, remove the trailing `/ipython` and enter the rest of the path into the preferences file.

If you are having trouble getting Beaker to find a language on the Mac, then you can use the Console application and search for "Beaker" to see log output that may include an error with a clue.

### Other Preferences

You can do a lot of other things with your [preferences configuration](https://github.com/twosigma/beaker-notebook/wiki/Configuration-and-Preference), like adding menu items and other plugins.