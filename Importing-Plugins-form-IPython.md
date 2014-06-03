Beaker is set up to work with existing IPython kernels.  The following is the procedure to add a new one.  Let's say you want to add "newlang":

* In https://github.com/twosigma/beaker-notebook/tree/master/plugin/ipythonPlugins/src/dist, Copy and rename ipython to newlang.  Also rename the files inside that folder.

* Go through newlang.js and rename "ipython" to "newlang".

* Go through the newlangPlugin and change it to start your kernel.  How this works is different for various kernels.

