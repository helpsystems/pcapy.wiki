* Install C++ Visual Studio 2010 Express.

![](https://raw.github.com/core-ablanco/Miscellaneous/master/Pcapy%20Documentation/00.png)

* Install Winpcap.

![](https://raw.github.com/core-ablanco/Miscellaneous/master/Pcapy%20Documentation/01.png)

* Download Winpcap Developer's Pack.

![](https://raw.github.com/core-ablanco/Miscellaneous/master/Pcapy%20Documentation/02.png)

* Download pcapy source code.

* Modify setup.py to set the include and lib directories. [1]

![](https://raw.github.com/core-ablanco/Miscellaneous/master/Pcapy%20Documentation/03.png)

* From a "Visual Studio Command Prompt" execute the following commands.

![](https://raw.github.com/core-ablanco/Miscellaneous/master/Pcapy%20Documentation/05.png)

* Test the library from a python shell.

![](https://raw.github.com/core-ablanco/Miscellaneous/master/Pcapy%20Documentation/06.png)

[1] If you are compiling it for 64bit systems, you will have to add the `WpdPack\Lib\x64` folder instead of `WpdPack\Lib`.