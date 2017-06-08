
# Requirements

We provide pre-compiled pyGATB Python3 packages for MacOSX and Linux. However, to use them you must have the following release of Python installed:

* MacOSX : Python 3.4 
* Linux: Python 3.3, 3.4, 3.5 or 3.6

If needed, you can review an installation of Python 3.4 [here](https://github.com/GATB/pyGATB/wiki/Use-pyGATB-from-its-source-code#install-python3).

In addition, there are also "libc" compatibility issues you can review below for each OS.

# MacOSX

Download [pyGATB-0.1.2-py3.4-macosx-10.9-x86_64.egg](http://gatb-core.gforge.inria.fr/ci-inria/pyGATB-0.1.1-py3.4-macosx-10.9-x86_64.egg).

Then, on the command-line, type:

```bash
#adapt the release number of easy-install to the one available on your system
sudo easy_install-3.4 pyGATB-0.1.2-py3.4-macosx-10.9-x86_64.egg
```
_Compatibility notice:_ this package is created using OSX 10.9 and it has [these](http://gatb-core.gforge.inria.fr/ci-inria/pyGATB-0.1.2-py3.4-macosx-10.9-x86_64-libc.txt) libc/zlib requirements. 

Note: We are in the process of making wheels for macOSX that can be installed with pip.

# Linux
On the command-line, type:
```bash
pip3 install --user pyGATB
```

# Windows 10

Although we do _not_ officially support windows, the linux package can be installed with
[Windows Subsystem for Linux](https://msdn.microsoft.com/commandline/wsl/about).

On bash for Windows, type:
```bash
sudo apt-get install python3
pip3 install --user pyGATB
```