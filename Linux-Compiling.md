I suggest DOSBox-x instead of DOSBox just because I have yet to be able to compile the main code on Ubuntu 18.10.

Open Terminal and type in:

```
sudo apt-get install build-essential
sudo apt-get install automake
sudo apt-get install libxkbfile-dev
sudo apt install libavformat-* libswscale-* libavcodec-*
./autogen.sh
./configure
make
```

NOTE: Do not install libsdl1.2-dev package as DOSBox-X compiles with it's own SDL files.