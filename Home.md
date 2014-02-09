Welcome to the beaker-notebook wiki!

Ubuntu 12.04 installation procedure:

1) sudo apt-get install python-software-properties

sudo add-apt-repository ppa:webupd8team/java

sudo apt-get update

sudo apt-get install oracle-java7-installer

2) sudo apt-get install gradle

cd /usr/lib/jvm

sudo ln -s java-7-oracle default-java

3) sudo apt-get install git node

git clone https://github.com/twosigma/beaker-notebook.git

5) npm config set registry http://registry.npmjs.org/

4) gradle plugin:r:installApp # works

gradle run # fails with below

    npm http 304 http://registry.npmjs.org/bower/1.2.8
    npm ERR! Unsupported
    npm ERR! Not compatible with your version of node/npm: bower@1.2.8
    npm ERR! Required: {"node":">=0.8.0"}
    npm ERR! Actual:   {"npm":"1.1.4","node":"0.6.12"}
