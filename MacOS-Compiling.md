I suggest DOSBox-x instead of DOSBox just because I have yet to be able to compile the main code on MacOS Mojave.

1. Install XCode from the app store. Open XCode and accept the EULA. You can close it now.
2. [Install Brew.](https://brew.sh/)
3. Open Terminal, type in `brew install automake`
4. [Install MacPorts.](https://www.macports.org/install.php)
5. In Terminal, type in `sudo port install libsdl`
6. Get DOSBox-x source, open Terminal, CD to to the DOSBox-x source and type in the follow commands:

```
./autogen.sh
./configure
make
```

