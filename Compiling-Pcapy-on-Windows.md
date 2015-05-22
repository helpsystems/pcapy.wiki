* Download WinPcap (https://www.winpcap.org/install/default.htm)

![](https://raw.github.com/core-ablanco/Miscellaneous/master/Pcapy%20Documentation/00-download_winpcap.png)

* Download WinPcap Developer's Pack (https://www.winpcap.org/devel.htm)

![](https://raw.github.com/core-ablanco/Miscellaneous/master/Pcapy%20Documentation/01-download_winpcap_dev.png)

* Download Python (x64 or x86) (https://www.python.org/downloads/windows/)

![](https://raw.github.com/core-ablanco/Miscellaneous/master/Pcapy%20Documentation/02-download_python_x64.png)
![](https://raw.github.com/core-ablanco/Miscellaneous/master/Pcapy%20Documentation/02-download_python_x86.png)

* Download Pcapy (https://github.com/CoreSecurity/pcapy/releases)

![](https://raw.github.com/core-ablanco/Miscellaneous/master/Pcapy%20Documentation/03-download_pcapy.png)

* Download Microsoft Visual C++ Compiler for Python 2.7 (http://aka.ms/vcpython27)

![](https://raw.github.com/core-ablanco/Miscellaneous/master/Pcapy%20Documentation/04-download_visual_c++_compiler_for_python_2_7.png)

* Install WinPcap

![](https://raw.github.com/core-ablanco/Miscellaneous/master/Pcapy%20Documentation/05_install_winpcap.png)

* Install Python

![](https://raw.github.com/core-ablanco/Miscellaneous/master/Pcapy%20Documentation/06_install_python.png)

* Install Microsoft Visual C++ Compiler for Python 2.7

![](https://raw.github.com/core-ablanco/Miscellaneous/master/Pcapy%20Documentation/07_install_visual_c++_compiler_for_python_2_7.png)

* Modify the include_dirs variable in the pcapy setup.py file, setting it to the path where the WinPcap Developer's Pack include directory is located

![](https://raw.github.com/core-ablanco/Miscellaneous/master/Pcapy%20Documentation/08-modify_include_setup_py.png)

* Modify the library_dirs variable in the pcapy setup.py file, setting it to the path where the WinPcap Developer's Pack lib directory is located

 - x64
![](https://raw.github.com/core-ablanco/Miscellaneous/master/Pcapy%20Documentation/08-modify_lib_setup_py_x64.png)

 - x86
![](https://raw.github.com/core-ablanco/Miscellaneous/master/Pcapy%20Documentation/08-modify_lib_setup_py_x86.png)

* Execute Microsoft Visual C++ Compiler for Python 2.7 Command Prompt

 - x64
![](https://raw.github.com/core-ablanco/Miscellaneous/master/Pcapy%20Documentation/09-execute_c++_compiler_cmd_x64.png)

 - x86
![](https://raw.github.com/core-ablanco/Miscellaneous/master/Pcapy%20Documentation/09-execute_c++_compiler_cmd_x86.png)

* Build pcapy, executing the following command:

`python setup.py build_ext`

![](https://raw.github.com/core-ablanco/Miscellaneous/master/Pcapy%20Documentation/10-build_pcapy.png)

* Install pcapy, executing the following command:

`python setup.py install`

![](https://raw.github.com/core-ablanco/Miscellaneous/master/Pcapy%20Documentation/11-install_pcapy.png)

* Test pcapy

`import pcapy;pcapy.findalldevs()`