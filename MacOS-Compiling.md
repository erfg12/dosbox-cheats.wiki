I suggest DOSBox-x instead of DOSBox just because I have yet to be able to compile the main code on MacOS Mojave.

1. [Install Brew.](https://brew.sh/)
2. Open Terminal, type in `brew install automake`
3. [Install MacPorts.](https://www.macports.org/install.php)
4. In Terminal, type in `sudo port install libsdl`
5. Get DOSBox-x source, open Terminal, CD to to the DOSBox-x source and type in the follow commands:

```
./autogen.sh
./configure
make
```

