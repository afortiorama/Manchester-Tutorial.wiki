Welcome to the Manchester-Tutorial wiki!

# Running first images from the registry

```
Hello World tests the client and the daemon are setup correctly

docker run hello-world

You can choose to run a centos:7 image

docker run --rm -it -v $PWD:/home/$USER -w /home/$USER centos:7

Or you can run an atlas/analysisbase

docker run --rm -it -v $PWD:/home/$USER -w /home/$USER atlas/analysisbase
```