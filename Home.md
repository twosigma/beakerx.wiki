Welcome to the beaker-notebook wiki!

Ubuntu 12.04 installation procedure:

1) sudo apt-get install python-software-properties

sudo add-apt-repository ppa:webupd8team/java

sudo apt-get update

sudo apt-get install oracle-java7-installer

2) sudo apt-get install gradle

cd /usr/lib/jvm

sudo ln -s java-7-oracle default-java

3) sudo apt-get install git npm

git clone https://github.com/twosigma/beaker-notebook.git

4) gradle plugin:r:installApp # works

gradle run # fails with below

    $ npm install bower
    npm http GET https://registry.npmjs.org/bower

    npm ERR! Error: failed to fetch from registry: bower
    npm ERR!     at /usr/share/npm/lib/utils/npm-registry-client/get.js:139:12
    npm ERR!     at cb (/usr/share/npm/lib/utils/npm-registry-client/request.js:31:9)
    npm ERR!     at Request._callback (/usr/share/npm/lib/utils/npm-registry-client/request.js:136:18)
    npm ERR!     at Request.callback (/usr/lib/nodejs/request/main.js:119:22)
    npm ERR!     at Request.<anonymous> (/usr/lib/nodejs/request/main.js:212:58)
    npm ERR!     at Request.emit (events.js:88:20)
    npm ERR!     at ClientRequest.<anonymous> (/usr/lib/nodejs/request/main.js:412:12)
    npm ERR!     at ClientRequest.emit (events.js:67:17)
    npm ERR!     at HTTPParser.onIncoming (http.js:1261:11)
    npm ERR!     at HTTPParser.onHeadersComplete (http.js:102:31)
    npm ERR! You may report this log at:
    npm ERR!     <http://bugs.debian.org/npm>
    npm ERR! or use
    npm ERR!     reportbug --attach /home/sheep/beaker-notebook/npm-debug.log npm
    npm ERR!
    npm ERR! System Linux 3.8.0-35-generic
    npm ERR! command "node" "/usr/bin/npm" "install" "bower"
    npm ERR! cwd /home/sheep/beaker-notebook
    npm ERR! node -v v0.6.12
    npm ERR! npm -v 1.1.4
    npm ERR! message failed to fetch from registry: bower
