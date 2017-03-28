
# Requirements

We provide pre-compiled pyGATB Python3 packages for MacOSX and Linux. However, to use them you must have the following release of Python installed:

* MacOSX : Python 3.4 
* Linux: Python 3.5

If needed, you can review an installation of Python 3.4 [here](https://github.com/GATB/pyGATB/wiki/Use-pyGATB-from-its-source-code#install-python3).

In addition, there are also "libc" compatibility issues you can review below for each OS.

# MacOSX

Download [pyGATB-0.1-py3.4-macosx-10.9-x86_64.egg](http://gatb-core.gforge.inria.fr/ci-inria/pyGATB-0.1-py3.4-macosx-10.9-x86_64.egg).

Then, on the command-line, type:

```bash
#adapt the release number of easy-install to the one available on your system
sudo easy_install-3.4 pyGATB-0.1-py3.4-macosx-10.9-x86_64.egg
```
_Compatibility notice:_ this package is created using OSX 10.9 and it has [these](http://gatb-core.gforge.inria.fr/ci-inria/pyGATB-0.1-py3.4-macosx-10.9-x86_64-libc.txt) libc/zlib requirements. 

# Linux

Download [pyGATB-0.1-py3.5-linux-x86_64.egg](http://gatb-core.gforge.inria.fr/ci-inria/pyGATB-0.1-py3.5-linux-x86_64.egg).

Then, on the command-line, type:

```bash
#adapt the release number of easy-install to the one available on your system
sudo easy_install-3 pyGATB-0.1-py3.5-linux-x86_64.egg
```
_Compatibility notice:_ this package is created using Ubuntu 16.04 and it has [these](http://gatb-core.gforge.inria.fr/ci-inria/pyGATB-0.1-py3.5-linux-x86_64-libc.txt) libc/zlib requirements. 

Note: we cannot distribute via a `pip install pygatb` command yet, because these egg's contain compiled binaries.