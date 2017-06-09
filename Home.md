# Presentation

pyGATB is a Python3 wrapper for the [GATB-Core library](https://github.com/GATB/gatb-core/wiki).

The current release of pyGATB gives access to the following GATB-Core components:

* [Bank](https://github.com/GATB/pyGATB/wiki/Bank-API): the class that enables to load a Fasta or a Fastaq file
* [Graph](https://github.com/GATB/pyGATB/wiki/Graph-API): the class that holds the De Bruijn graph
* [Node](https://github.com/GATB/pyGATB/wiki/Graph-API): the class that makes graph's nodes

[Learn more](https://github.com/GATB/pyGATB/wiki/Make-a-pyGATB-program).

# Requirements and installation 

Actually, pyGATB requirements depend upon the way you use the wrapper:

* You can execute pyGATB Python scripts using a Docker container
* You could also install pyGATB pre-compiled Python3 library
* Finally, you may want to compile pyGATB code on your system

Each solution has its _pros_ and _cons_. Let's have a review of that.

## Use pyGATB with Docker

Using the Docker option is quite easy. 

* Pros: 
   * it only requires you have [Docker](https://www.docker.com/community-edition) installed on your system <br> _you do not even need to have Python3 installed_.
* Cons: 
   * Docker has to be installed
   * you have limited access to the full power of your computer (_e.g._ cores usage)

It is a perfect solution if you just want to make a try of pyGATB.

[Read more](https://github.com/GATB/pyGATB/wiki/Use-pyGATB-with-Docker).

## Use pyGATB Python3 package

If you want to get a bit further in taking advantage of your computer resources, you can install a pre-compiled pyGATB package.

* Pros: pyGATB is simply installed using Python3 standard installation package
* Cons: 
   * Python3 has to be installed
   * pyGATB package requires recent libc++ 

[Read more](https://github.com/GATB/pyGATB/wiki/Use-pyGATB-Python3-package).

## Use pyGATB from its source code

Finally, the most extended way of using pyGATB relies on making an installation from the source code.

* Pros: benefit from a precise use of the full architecture of **YOUR** computer. 
* Cons: you have to install the pyGATB compiling stack

[Read more](https://github.com/GATB/pyGATB/wiki/Use-pyGATB-from-its-source-code).

## GATB-Core to Python: How does it work?

You can read [this article](https://github.com/GATB/pyGATB/wiki/GATB-Python-wrapper:-how-does-it-work%3F) to understand how _Cython_ is used to provide native GATB-Core c++ APIs to the Python programming language.
 