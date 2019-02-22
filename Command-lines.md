Welcome to the Manchester-Tutorial wiki!

# Running first images from the registry

Slide 7: Hello World tests the client and the daemon are setup correctly
```
docker run hello-world
```
Slide 8: centos image from the library. Official OS images from the library are skeleton images. Contain barely any software
```
docker run --rm -it -v $PWD:/home/$USER -w /home/$USER centos
```
Slidean ATLAS analysisbase from the ATLAS list (there are other releases)
```
docker run --rm -it -v $PWD:/home/$USER -w /home/$USER atlas/analysisbase
```
a tensorflow with python3 image for those doing ML. In this case calling bash explicitely otherwise it starts a jupyter notebook
```
docker run --rm -it -v $PWD:/home/$USER -w /home/$USER tensorflow/tensorflow:latest-gpu-py3 bash
```
