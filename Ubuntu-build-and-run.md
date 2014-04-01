This has been tested on Ubuntu 12.04 and 13.10.

    #various dependencies
    sudo apt-get install python-software-properties

    #Java 7
    sudo add-apt-repository ppa:webupd8team/java
    sudo apt-get update
    sudo apt-get install oracle-java7-installer # javac -v = 1.7.0_51
    
    sudo add-apt-repository ppa:cwchien/gradle
    sudo apt-get update
    sudo apt-get install gradle-1.11
    cd /usr/lib/jvm
    sudo ln -s java-7-oracle default-java
    sudo apt-get install git

    #nginx
    sudo add-apt-repository ppa:nginx/stable
    sudo apt-get update
    sudo apt-get install nginx # nginx -v = 1.4.5

    #clone our Ubuntu branch
    git clone -b ubuntu https://github.com/twosigma/beaker-notebook.git

    sudo apt-get install -y python-software-properties python g++ make

    # npm
    sudo add-apt-repository ppa:chris-lea/node.js
    sudo apt-get update
    sudo apt-get install nodejs # nodejs -v = 0.10.26

    # for R
    sudo add-apt-repository ppa:marutter/rrutter
    sudo apt-get update
    sudo apt-get install r-base r-base-dev # R -v = 3.0.2
    # run R in a terminal and say
    install.packages('Rserve',,'http://www.rforge.net/')
    install.packages("ggplot2")

    # for ipython:
    sudo apt-get install python-pip python-dev
    sudo pip install ipython jinja2 tornado # ipython -v = 1.2.0
    sudo pip install pyzmq --install-option="--zmq=bundled" # see below for possibly better way to get zmq
    sudo apt-get install python-matplotlib python-scipy python-pandas

    # for julia:
    sudo add-apt-repository ppa:staticfloat/juliareleases
    sudo add-apt-repository ppa:staticfloat/julia-deps
    sudo apt-get update
    sudo apt-get install julia
    # then run julia in a terminal (not emacs) and say:
    Pkg.add("IJulia")
    Pkg.add("Gadfly")

    # for Ruby:
    sudo apt-get install ruby1.9.1 ruby1.9.1-dev
    # make sure you do not have ruby 1.8, remove it if you do
    sudo gem install iruby
    sudo add-apt-repository ppa:chris-lea/zeromq
    sudo apt-get update
    sudo apt-get install libzmq3-dbg libzmq3-dev libzmq3

    # build and run
    gradle plugin:r:installApp
    gradle plugin:groovy:installApp
    gradle plugin:node:build
    gradle run

If you get an error like this:

    /usr/lib/jvm/default-java/bin/java: symbol lookup error: /usr/lib/jni/libnative-platform-curses.so: undefined symbol: tgetent

Then upgrade libnative-platform-jni to https://launchpad.net/ubuntu/trusty/amd64/libnative-platform-jni/0.3~rc2-2ubuntu1