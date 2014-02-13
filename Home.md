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
    cd /var/log/nginx ; sudo chmod 777 . # this is a hack/security hole XXX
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
    sudo apt-get install python-pip
    sudo pip install ipython jinja2 tornado
    sudo apt-get install python-dev
    sudo pip install pyzmq --install-option="--zmq=bundled"
    #? sudo apt-get install python-matplotlib python-scipy python-pandas python-sympy python-nose
 
but ipython fails with this error:
IPython-stderr>2014-02-13 18:09:48.740 [NotebookApp] WARNING | Cross Origin WebSocket Attempt.
IPython-stderr>2014-02-13 18:09:48.741 [tornado.application] ERROR | Uncaught exception in /kernels/33ac130d-2cce-494f-8669-523bad36533d/shell
IPython-stderr>Traceback (most recent call last):
IPython-stderr>  File "/usr/local/lib/python2.7/dist-packages/tornado/websocket.py", line 322, in wrapper
IPython-stderr>    return callback(*args, **kwargs)
IPython-stderr>  File "/usr/local/lib/python2.7/dist-packages/IPython/html/base/zmqhandlers.py", line 114, in open
IPython-stderr>    raise web.HTTPError(404)
