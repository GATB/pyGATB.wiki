# Presentation

pyGATB is a Python3 wrapper for the GATB-Core library.

The current release of pyGATB gives access to the following GATB-Core components:

* Bank
* Graph
* Node

# Requirements 

The following third parties should already be installed:

* a C++/11 compiler (*e.g.* GCC 4.7+, Clang 3.5+, Apple/Clang 6+)** (mandatory)**
* [CMake 3.1.0+](http://cmake.org/download)** (mandatory)**
* [Python 3.3+](https://www.python.org/ftp/python/3.4.5/Python-3.4.5.tgz) **(mandatory)**
* [Cython 0.25](https://pypi.python.org/pypi/Cython/)** (mandatory)**
* Python's setuptools >= 0.6b1 ** (mandatory)**
* python-igraph (optional, for plotting BFS trees)

# Installation and use

Using pyGATB requires you do one of the following:

* compile the Python/Cython/GATB-Core code on your system
* execute pyGATB Python scripts using a Docker container
* install pyGATB pre-compiled Python3 library

## Using Docker

Using the Docker option is probable the easiest one. 

* Pros: it only requires you have Docker installed on your system.
* Cons: you have limited access to the full power of your computer (_e.g._ cores usage)

## Compiling pyGATB

* Pros: compiling pyGATB from its source benefits from smoothly using the architecture of YOUR computer. 
* Cons: you have to install the pyGATB compiling stack made of:
** a C++/11 compiler (*e.g.* GCC 4.7+, Clang 3.5+, Apple/Clang 6+)** (mandatory)**
** [CMake 3.1.0+](http://cmake.org/download)** (mandatory)**
** [Python 3.3+](https://www.python.org/ftp/python/3.4.5/Python-3.4.5.tgz) **(mandatory)**
** [Cython 0.25](https://pypi.python.org/pypi/Cython/)** (mandatory)**
** Python's setuptools >= 0.6b1 ** (mandatory)**
** python-igraph (optional, for plotting BFS trees)