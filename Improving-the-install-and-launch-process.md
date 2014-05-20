## Issues with the current process:

1. Too many dependencies for core server
1. Too many dependencies for R plugin
1. Missing dependencies on Beaker core produce error messages that aren't helpful to users
1. Missing dependencies for plugins fail silently 
1. 'beaker.command' isn't a well-known way to launch an application
1. Shutting down Beaker server isn't obvious to users (especially on Windows, must use CTRL-C rather than close the cmd.exe window)
1. Hard to reconnect to server -- URL gets lost in command line output

## Resolutions

### A. Build native executables for each platform that bundle dependencies

.app, .exe, and .rpm files that include JRE, Python (only necessary on Windows), and nginx. There are several options for this listed in #221.

This addresses issues 1, 3, and 5.

### B. Include a simple UI with reconnect and close buttons

Create a UI (presumably using Swing in our Java code) with a single window and 

