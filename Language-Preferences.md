Users can configure the backends that implement its various languages by editing the `beaker.pref.json` file located in `~/.beaker/v1/config`.   You should only edit this file while Beaker is not running.

The main thing you can set for each language is a folder where the language's implementation binaries are found.  Here is an example prefs file:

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

The file is in [JSON](http://json.org/) format.  Each language has a subsection of the `languages` section, and the `path` field has a string value which is the directory where the binaries implementing that language should be found.

In addition to the path, you can also set command-line options to be passed to the backend.  This is useful for JVM-based languages to control the size of the heap.  For example, to give Groovy a heap of 8GB, use the following:

    "Groovy" : {
      "options" : "-Xmx8g"
    }

These options are appended to any you give on Beaker's command-line with the `--plugin-option` option.  To give more than one option, just use a list:

    "Scala" : {
      "options" : ["-Xmx8g", "-Xss25m"]
    }


How to handle Python3 and virtualenvs.

How to see log error output on Mac, which can help resolve this kind of problem.