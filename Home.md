Welcome to the beaker-notebook wiki!

Ubuntu 12.04 installation procedure:

    sudo apt-get install python-software-properties
    sudo add-apt-repository ppa:webupd8team/java
    sudo apt-get update
    sudo apt-get install oracle-java7-installer # javac -v = 1.7.0_51
    sudo apt-get install gradle # gradle -v = 1.0-milestone-3
    cd /usr/lib/jvm
    sudo ln -s java-7-oracle default-java
    sudo apt-get install git
    sudo add-apt-repository ppa:nginx/stable
    sudo apt-get update
    sudo apt-get install nginx # nginx -v = 1.4.5
    git clone -b ubuntu https://github.com/twosigma/beaker-notebook.git
    cd /var/log/nginx ; sudo chmod 777 . # this is a hack/security hole XXX
    sudo apt-get install -y python-software-properties python g++ make
    sudo add-apt-repository ppa:chris-lea/node.js
    sudo apt-get update
    sudo apt-get install nodejs # nodejs -v = 0.10.26
    # for R
    sudo add-apt-repository ppa:marutter/rrutter
    sudo apt-get update
    sudo apt-get install r-base r-base-dev # R -v = 3.0.2
    # for ipython:
    sudo apt-get install python-pip python-dev
    sudo pip install ipython jinja2 tornado # ipython -v = 1.2.0
    sudo pip install pyzmq --install-option="--zmq=bundled"
    edit /usr/local/lib/python2.7/dist-packages/IPython/html/base/zmqhandlers.py, comment out the 3-line conditional at line 112 in the open method.
    sudo apt-get install python-matplotlib python-scipy python-pandas
    gradle plugin:r:installApp
    gradle plugin:groovy:installApp
    gradle run

without modifying zmqhandlers.py, ipython fails with this error:

    2014-02-13 18:09:48.740 [NotebookApp] WARNING | Cross Origin WebSocket Attempt.
    2014-02-13 18:09:48.741 [tornado.application] ERROR | Uncaught exception in /kernels/33ac130d-2cce-494f-8669-523bad36533d/shell
    Traceback (most recent call last):
      File "/usr/local/lib/python2.7/dist-packages/tornado/websocket.py", line 322, in wrapper
        return callback(*args, **kwargs)
      File "/usr/local/lib/python2.7/dist-packages/IPython/html/base/zmqhandlers.py", line 114, in open
        raise web.HTTPError(404)

because the origin is reported as "beaker:8801" but tornado thinks the host is just "beaker", this mismatch throws the CORS error.  we need a better fix than removing the check from the zmq source.