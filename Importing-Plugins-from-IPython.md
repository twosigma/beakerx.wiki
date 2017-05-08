Beaker is set up to work with existing IPython kernels.  The following is the procedure to add a new one.  Let's say you want to add "newlang":

* In https://github.com/twosigma/beaker-notebook/tree/master/plugin/ipythonPlugins/src/dist, Copy and rename ipython to newlang.  Also rename the files inside that folder.

* add it to https://github.com/twosigma/beaker-notebook/blob/master/plugin/settings.gradle and https://github.com/twosigma/beaker-notebook/blob/master/core/src/main/web/plugin/init/addevalplugins.js

* Go through newlang.js and rename "ipython" to "newlang".

* Go through the newlangPlugin launch script and change it to start your kernel.  How this works is different for various kernels.

This is pretty easy but it is not ideal.  One problem is copying the javascript (https://github.com/twosigma/beaker-notebook/issues/293).  We should actually have some kind of meta-plugin that generates all of them once.  The other problem is how the kernel is launched is variable, this is something the IPython team is addressing, as well as discovery of all installed kernels.