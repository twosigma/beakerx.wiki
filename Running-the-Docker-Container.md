Docker is a great way to run Beaker on Mac and Linux because it comes with all the languages pre-installed.
First [install Docker](https://docs.docker.com/) then
copy-and-paste a `docker run` command below to start a server.
Finally, open your web browser (Chrome, Firefox, Safari) as directed.
The first time its run it will download 4.7GB from docker hub.

This should work on Windows 10 Pro too.

You can save notebooks either in the container (a path like "/home/beaker"), or via the "host" directory, into your normal home directory outside the container.  You can also access data files outside the container (eg a CSV file) via "/home/beaker/host/...".

## Run

To run a private Beaker Notebook on your laptop or desktop, execute the following command and then open the URL it prints in a browser:
```
docker run -v $HOME:/home/beaker/host -p 127.0.0.1:8801:8801 -t beakernotebook/beaker-prerelease su -m beaker -c 'export PATH=$PATH:/usr/sbin && /home/beaker/src/core/beaker.command --connect-host 127.0.0.1 --listen-interface \*'
```

To run Beaker Notebook in the cloud as a password protected and encrypted server, execute the following command and then enter the displayed URL, substituting your server's hostname:
```
docker run -v $HOME:/home/beaker/host -p 8800:8800 -t beakernotebook/beaker-prerelease su -m beaker -c 'export PATH=$PATH:/usr/sbin && /home/beaker/src/core/beaker.command --public-server --connect-host replace.with.your.hostname'
```
Copy-and-paste the displayed password when prompted.  Unfortunately the when you first connect to the server, you will get a warning that the server cannot be trusted.  Just click through "advanced" or make an exception, it is perfectly safe.

## Adding Packages
Installing packages can generally be done with `docker exec`.  The exec commands take a container ID as an argument.  You'll need to find it with `docker ps`.  Eg to install an R package, say:
```
docker exec $container_id Rscript -e "install.packages('dplyr',,'http://cran.us.r-project.org')"
```
or to install a Python3 package, say:
```
docker exec $container_id /home/beaker/py3k/bin/pip install redis
```
And so forth for the other languages,
following the syntaxes in https://github.com/twosigma/beaker-notebook/blob/master/base_docker_image/Dockerfile