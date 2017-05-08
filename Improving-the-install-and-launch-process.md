This is a proposed plan for addressing #221 

## Issues with the current process:

1. Too many dependencies for core server
1. Too many dependencies for R plugin
1. Missing dependencies on Beaker core produce error messages that aren't helpful to users
1. Missing dependencies for plugins fail silently 
1. 'beaker.command' isn't a well-known way to launch an application
1. Shutting down Beaker server isn't obvious to users (especially on Windows, must use CTRL-C rather than close the cmd.exe window)
1. Hard to reconnect to server -- URL gets lost in command line output

## Resolutions

These are in order of priority. This is definitely open to discussion.

### A. Build native executables for each platform that bundle dependencies

.app, .exe (and possibly .rpm/.deb) files that include JRE, Python (only necessary on Windows), and nginx. There are several options for this listed in [Issue #221](https://github.com/twosigma/beaker-notebook/issues/221)

Furthermore, once we have a self-contained native app, it can be distributed through the various app stores (Mac, Windows, and Ubuntu all have them).

This addresses issues 1, 3, and 5.

### B. Include a simple GUI with reconnect and shut down buttons

Create a UI (presumably using Swing in our Java code) with a single window and two buttons:

* *reconnect*: open the Beaker URL in default browser
* *shut down*: kill Beaker and all plugins

There should be a CLI flag to not show this GUI in headless environments.

This wrapper app would also: notify and manage updates, handle crash reporting, provide access to the error log.  For auto update see [Issue #138](https://github.com/twosigma/beaker-notebook/issues/138).

This addresses issues 6 and 7.

### C. Detect and report missing dependencies on plugin startup

For example, if the IPython launch command can't be found, the Python plugin should show a modal that says "The Python plugin requires version 1.0 or newer of IPython. You can install this via Anaconda."

This addresses issue 4.

### D. Improve R installation

* See if we can script the installation of Rserve rather than requiring user to run an R shell
* Auto-detect install location on Windows (and allow override)

### E. Docker image

* Use Docker for a 'quick install' option on Linux

This addresses issue 2.

## Notes

* .rpm/.deb bundles may be the lowest priority since Linux users are used to complex installs