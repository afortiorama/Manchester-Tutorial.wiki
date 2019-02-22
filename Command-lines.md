Welcome to the Manchester-Tutorial wiki!

Slide 7: Hello World tests the client and the daemon are setup correctly
```
docker run hello-world
```
Slide 8: centos image from the library. Official OS images from the library are skeleton images. Contain barely any software
```
docker run --rm -it -v $PWD:/home/$USER -w /home/$USER centos
```
Slide 12: an ATLAS analysisbase from the ATLAS list (there are other releases)
```
docker run --rm -it -v $PWD:/home/$USER -w /home/$USER atlas/analysisbase
```
