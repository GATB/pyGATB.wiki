**Documentation in progress...**

The pyGATB wrapper fully relies on the [Cython](http://cython.org/) library.

To enable the use of GATB-Core native c++ calls from a Python3 software you almost just need to write two files:

* a PXD file: it describes the c/c++ APIs (from GATB-Core) you want to expose to Python
* a PYI file: it contains the Python business logic to use in a Python source code

## A concrete example: Bank API

As you may already know, GATB-CORE's [Bank](http://gatb-core.gforge.inria.fr/doc/api/classgatb_1_1core_1_1bank_1_1impl_1_1Bank.html) is the class representing a set of sequences, _i.e._ a file of reads. Bank can handle huge sequence files (Fasta or Fastq, plain text or gzipped), as well as set of files (i.e. a BankAlbum).

Looking at the API of Bank (see [here](http://gatb-core.gforge.inria.fr/doc/api/classgatb_1_1core_1_1bank_1_1impl_1_1Bank.html)), you may notice that this class provides this quite interesting method:

```c
static IBank * open (const std::string &uri)
```

This is THE method to use to open a sequence file with GATB-Core. 

In turn, we can see that the ```open()```method returns an instance of the IBank class. Looking a the definition of IBank (see [here](http://gatb-core.gforge.inria.fr/doc/api/classgatb_1_1core_1_1bank_1_1IBank.html)), we notice that we could be interested in these methods:
```c
// number of albums contained in a Bank(Album)
virtual size_t 	getCompositionNb()
// estimation of number of sequences in the whole bank
virtual int64_t estimateNbItems()
// estimation of number of letters in the whole bank
virtual u_int64_t estimateSequencesSize()
```