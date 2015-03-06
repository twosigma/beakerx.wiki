Users can configure the backends that implement its various languages by editing the `beaker.pref.json` file located in `~/.beaker/v1/config`.   You should only edit this file while Beaker is not running.

There are two things you can set for each language: a folder where the language is found (by adding to the beginning of the PATH when that language is started), and extra command line arguments to pass to that backend when it starts.

Here is an example prefs file:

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