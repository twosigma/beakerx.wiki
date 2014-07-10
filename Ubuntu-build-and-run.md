This has been tested on Ubuntu 12.04, 13.10, and 14.04.

    sudo apt-get install git
    git clone https://github.com/twosigma/beaker-notebook.git
    cd beaker-notebook
    . launcher/ubuntu/install-dependencies.sh
    gradle run

If you get an error like this:

    /usr/lib/jvm/default-java/bin/java: symbol lookup error: /usr/lib/jni/libnative-platform-curses.so: undefined symbol: tgetent

Then upgrade libnative-platform-jni to https://launchpad.net/ubuntu/trusty/amd64/libnative-platform-jni/0.3~rc2-2ubuntu1