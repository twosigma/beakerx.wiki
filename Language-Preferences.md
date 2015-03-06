Users can configure the backends that implement its various languages by editing the `beaker.pref.json` file located in `~/.beaker/v1/config`.   You should only edit this file while Beaker is not running.

The main thing you can set for each language is a folder where the language's implementation binaries are found.  Here is an example prefs file:

    {
      "languages" : {
        "IPython" : {
          "path" : "/Users/scottdraves/anaconda/bin"
        },
        "Python3" : {
          "path" : "/Users/scottdraves/anaconda/envs/py3k/bin"
        }
      },
      "pref-format" : "1",
      "advanced-mode" : false,
      "allow-anonymous-usage-tracking" : true
    }

The basic format of the file and an example.

What values to put in there.

How to handle Python3 and virtualenvs.

How to see log error output on Mac, which can help resolve this kind of problem.