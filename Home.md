Welcome to the beaker-notebook wiki!

Ubuntu 12.04 installation procedure:

    sudo apt-get install python-software-properties
    sudo add-apt-repository ppa:webupd8team/java
    sudo apt-get update
    sudo apt-get install oracle-java7-installer
    sudo apt-get install gradle
    cd /usr/lib/jvm
    sudo ln -s java-7-oracle default-java
    sudo apt-get install git
    sudo add-apt-repository ppa:nginx/stable
    sudo apt-get update
    sudo apt-get install nginx
    git clone -b ubuntu https://github.com/twosigma/beaker-notebook.git
    cd /var/log/nginx ; sudo chmod 777 .
    sudo apt-get install -y python-software-properties python g++ make
    sudo add-apt-repository ppa:chris-lea/node.js
    sudo apt-get update
    sudo apt-get install nodejs
    gradle plugin:r:installApp
    gradle run
    # for R
    sudo add-apt-repository ppa:marutter/rrutter
    sudo apt-get update
    sudo apt-get install r-base r-base-dev
    # for ipython:
    sudo apt-get install ipython-notebook
    sudo apt-get install python-matplotlib python-scipy python-pandas python-sympy python-nose
 
produces this console JS error on python plugin start:

    InvalidStateError: Failed to execute 'send' on 'WebSocket': already in CONNECTING state. kernel.js?_=1391975921778:321
    Kernel.execute kernel.js?_=1391975921778:321
    (anonymous function) ipython.js?_=1391975920051:57
