Beaker supports programming in Python and Python3, and if you want to do so, we recommend installing [Anaconda](https://store.continuum.io/cshop/anaconda/).  We recommend Anaconda because it comes with packages useful to scientists such as pandas, matplotlib, numpy, and many more.

Linux and Mac computers come with a Python that is builtin to the operating system, but we do not recommend using it with Beaker because it is often out of date and difficult to customize with new packages.

If you have a preexisting non-anaconda installation of Python that you want to use with Beaker, then there are some packages you need for them to work together.  For Python2 (known as IPython in Beaker) you can get them with:
```
pip install ipython jinja2 tornado pyzmq pandas jsonschema
```

Beaker can also work with Python3 (in fact you can run Python2 and Python3 in the same notebook).  It needs:
```
pip install ipython[notebook] jinja2 tornado pyzmq pandas pyaml
```

If you have more than one python to choose from you are also going
to need to tell Beaker where to find your Python executables with your [beaker.pref.json](https://github.com/twosigma/beaker-notebook/wiki/Language-Preferences) file.