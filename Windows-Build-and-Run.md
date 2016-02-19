This has been tested only on Windows 8 so far:

1) install git: http://git-scm.com/download/win  (all defaults but put in PATH for CMD)

2) install JDK8 (windows 64bit): http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html

3) install gradle: https://services.gradle.org/distributions/gradle-2.4-bin.zip (unzip add bin to PATH).

4) install IPython: http://ipython.org/install.html (use 64-bit anaconda with all defaults).  note, however to connect to ipython you need to change the URL from 127.0.0.1:8888 to localhost:8888, the autolauncher isn't working (this might be a result of the VM).

5) install R: http://cran.r-project.org/bin/windows/base/, then run the R GUI and run these commands (answer "yes" to any questions):

    install.packages('Rserve')
    install.packages('ggplot2')
    install.packages('devtools')
    install.packages('RCurl')
    install.packages('RJSONIO')
    install.packages('roxygen2')

6) install node: http://nodejs.org/download/ (use the 64 bit msi installer, check that installer properly update PATH environment variable). Use v0.12.x as required by some dependencies. You can download it from https://nodejs.org/download/release/v0.12.7/ . At the current moment we do not support 4.0.0 version.

7) install nginx: http://nginx.org/en/download.html (Mainline nginx/windows), add to PATH)

8) install Ruby: http://rubyinstaller.org/downloads (select "Add Ruby executables to your PATH" checkbox during installation)

9) install sass: 

    gem install sass

10) git clone https://github.com/twosigma/beaker-notebook.git (do not do this in emacs)

11) npm install -g bower

12) unzip launcher/windows/python.zip and copy (not move) the results to core directory.

13) install the command line version of [7-zip](http://www.7-zip.org/download.html), make sure you also add it to your `PATH` as `7za`.

14) install [UnZip for Windows](http://gnuwin32.sourceforge.net/packages/unzip.htm), make sure you also add it to  your `PATH`.

15) build beaker

    cd beaker-notebook
    gradle build
    gradle installDist

If you have a problem like this:
`MSBUILD : error MSB3428: Could not load the Visual C++ component "VCBuild.exe".`
or other errors with node.js compilation, try to install MS Visual Studio Express **2013** for Windows Desktop. At the current moment we do not support MS Visual Studio 2015 for Desktop.

16) run

    cd core
    beaker.command.bat