##Install dependencies

###XCode

Install/update XCode from the [Mac App Store](https://itunes.apple.com/us/app/xcode/id497799835)

Launch XCode to complete installation, accept license, et cetera.

Install the command-line tools by running `xcode-select --install`.

###Java

Install JDK 8 from [Oracle](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html).  Even if you have Java already you probably need to do this to get version 8.  On Oracle's page the name of the link you want is "jdk-8u??-macosx-x64.dmg".

###Homebrew

[Homebrew](http://brew.sh/) is a package manager for development tools for Mac.  Open a terminal and run the following command and follow the instructions:

    ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

###Gradle, NPM, Sass, and Nginx

    brew install gradle npm
    brew install --build-bottle nginx --with-debug
    sudo gem install sass

Ensure you have `nginx` version 1.6.2, gradle 2.4, and node v0.12.

##Clone this repo

    git clone https://github.com/twosigma/beaker-notebook.git

##Build and run Beaker

    cd beaker-notebook
    gradle run

Your default browser will automatically launch and connect to Beaker.

##Plugin Languages

Beaker can run a variety of backend languages that must be installed independently.  

###Python
Our Python plugin uses the [IPython](http://ipython.org/ipython-doc/stable/install/install.html) kernel and notebook server. The easiest way to install this is using [Anaconda](https://store.continuum.io/cshop/anaconda/). The default install should give you everything you need.
We have only tested the Python 2.7 version with the graphical installer.  Install it just for yourself.  It should add itself to your PATH.  Check ~/.bash_profile for a line like 

    # added by Anaconda 2.0.1 installer
    export PATH=....

And that if you create a new terminal and say "which python" it finds the one from anaconda.

###Julia
Download [Julia](http://julialang.org/downloads/) and then in a Julia REPL say

    Pkg.add("IJulia")

### R
Install [R](http://cran.r-project.org/bin/macosx/) (we require v3.0.2 or higher) and [XQuartz](http://xquartz.macosforge.org/landing/) then run R and say:

    install.packages('Rserve')
    install.packages('ggplot2')
    install.packages('devtools')
    install.packages('RCurl')
    install.packages('RJSONIO')

(Each of these commands has some interactive prompts.  Pick a server and answer "yes" if it asks about installing a personal version or creating a directory.)  If it asks about installing a newer version from source, then say "no".

### Ruby

Install IPython and then:

    sudo gem install iruby
    conda install pyzmq
    brew install zeromq

For OS X El Capitan (10.11)  for command 'sudo gem install iruby' error may occur
    
    ERROR:  Error installing iruby:
	iruby requires Ruby version >= 2.1.0.

In this case ruby should be updated. To do this, run the following commands in your Terminal:

	brew install rbenv ruby-build
	
	# Add rbenv to bash so that it loads every time you open a terminal
	echo 'if which rbenv > /dev/null; then eval "$(rbenv init -)"; fi' >> ~/.bash_profile
	source ~/.bash_profile
	
	# Install Ruby
	rbenv install 2.2.3
	rbenv global 2.2.3
	ruby -v

        # Install IRuby with all dependencies. 
        brew install zeromq
        brew install czmq         
        sudo gem install rbczmq -- --with-system-libs
        sudo gem install iruby