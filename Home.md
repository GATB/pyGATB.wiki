# Presentation

pyGATB is a Python3 wrapper for the GATB-Core library.

The current release of pyGATB gives access to the following GATB-Core components:

* Bank
* Graph
* Node

# Requirements and installation 

Actually, pyGATB requirements depend upon the way you use the wrapper:

* execute pyGATB Python scripts using a Docker container
* install pyGATB pre-compiled Python3 library
* compile pyGATB code on your system

## Use pyGATB with Docker

Using the Docker option is probable the easiest one. 

* Pros: 
   * it only requires you have Docker installed on your system (_you do not need to even have Python3 installed_).
   * as a side effect of using Docker: for the first time ever, GATB is available on Windows systems!
* Cons: 
   * Docker has to be installed
   * you have limited access to the full power of your computer (_e.g._ cores usage)

It is a perfect solution if you just want to make a try of pyGATB.

Read more.

## Use pyGATB Python3 package

If you want to get a bit further in taking advantage of your computer resources, you can install a pre-compiled pyGATB package.

* Pros: pyGATB is simply installed using Python3 standard installation package
* Cons: 
   * Python3 has to be installed
   * pyGATB package requires recent libc++ 

Read more.

## Use pyGATB from its source code

Finally, the most extended way of using pyGATB relies on making an installation from the source code.

* Pros: benefit from a precise use of the full architecture of **YOUR** computer. 
* Cons: you have to install the pyGATB compiling stack made of:
    * a C++/11 compiler (*e.g.* GCC 4.7+, Clang 3.5+, Apple/Clang 6+) **(mandatory)**
    * [CMake 3.1.0+](http://cmake.org/download) **(mandatory)**
    * [Cython 0.25](https://pypi.python.org/pypi/Cython/) **(mandatory)**
    * [Python 3.3+](https://www.python.org/ftp/python/3.4.5/Python-3.4.5.tgz) **(mandatory)**
    * Python's setuptools >= 0.6b1 **(mandatory)**
    * python-igraph (optional, for plotting BFS trees)

Read more.
