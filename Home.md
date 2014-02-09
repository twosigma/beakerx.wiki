Welcome to the beaker-notebook wiki!

Ubuntu 12.04 installation procedure:

1) sudo apt-get install python-software-properties

sudo add-apt-repository ppa:webupd8team/java

sudo apt-get update

sudo apt-get install oracle-java7-installer

2) sudo apt-get install gradle

cd /usr/lib/jvm

sudo ln -s java-7-oracle default-java

3) sudo apt-get install git

git clone https://github.com/twosigma/beaker-notebook.git

6)
    sudo apt-get install -y python-software-properties python g++ make
    sudo add-apt-repository ppa:chris-lea/node.js
    sudo apt-get update
    sudo apt-get install nodejs

5) npm config set registry http://registry.npmjs.org/

4) gradle plugin:r:installApp # works

gradle run # fails with below
