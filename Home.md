# Presentation

pyGATB is a Python3 wrapper for the GATB-Core library.

The current release of pyGATB gives access to the following GATB-Core components:

* **Bank**: the class that enables to load a Fasta or a Fastaq file
* **Graph**: the class that holds the De Bruijn graph
* **Node**: the class that makes graph's nodes

Please, refer to [this static Jupyter Notebook](https://github.com/GATB/pyGATB/blob/master/samples/notebook.ipynb) to learn how to use the pyGATB API.

# Requirements and installation 

Actually, pyGATB requirements depend upon the way you use the wrapper:

* execute pyGATB Python scripts using a Docker container
* install pyGATB pre-compiled Python3 library
* compile pyGATB code on your system

## Use pyGATB with Docker

Using the Docker option is probable the easiest one. 

* Pros: 
   * it only requires you have Docker installed on your system (_you do not even need have Python3 installed_).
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
