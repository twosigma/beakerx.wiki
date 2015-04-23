Installing Cygwin before Anaconda causes a problem when starting Python in Beaker.
The solution is to [edit your path](http://www.computerhope.com/issues/ch000549.htm), and move cygwin's directory (usually `C:\Cygwin\bin`) to be after
the ones added by Anaconda (usually `C:\Anaconda` and `C:\Anaconda\Scripts`).

For more information, see [Issue #1511](https://github.com/twosigma/beaker-notebook/issues/1511).