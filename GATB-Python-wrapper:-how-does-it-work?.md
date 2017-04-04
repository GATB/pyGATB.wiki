**Documentation in progress...**

The pyGATB wrapper fully relies on the [Cython](http://cython.org/) library.

To enable the use of GATB-Core native c++ calls from a Python3 software you almost just need to write two files:

* a PXD file: it describes the c/c++ APIs (from GATB-Core) you want to expose to Python; a ```PXD```file can be viewed as an include.
* a PYI file: it contains the Python business logic to use in a Python source code; a ```PYI```file can be viewed as an implementation.

## A concrete example: Bank API

### Presentation of the players: Bank, IBank and Sequence

As you may already know, GATB-CORE's [Bank](http://gatb-core.gforge.inria.fr/doc/api/classgatb_1_1core_1_1bank_1_1impl_1_1Bank.html) is the class representing a set of sequences, _i.e._ a file of reads. 

Looking at the API of Bank (see [here](http://gatb-core.gforge.inria.fr/doc/api/classgatb_1_1core_1_1bank_1_1impl_1_1Bank.html)), you may notice that this class provides this quite interesting method:

```c
static IBank * open (const std::string &uri)
```

This is THE method to use to open a sequence file with GATB-Core. 

In turn, we can see that the ```open()```method returns an instance of the IBank class. 

Looking at the definition of IBank (see [here](http://gatb-core.gforge.inria.fr/doc/api/classgatb_1_1core_1_1bank_1_1IBank.html)), we can see that it inherits from ```Iterable<Sequence>```. This class hierarchy gives a key feature: we have to use that iterator to get the many sequences contained in the Bank instance.

We also notice that we could be interested in these methods:
```c
// number of albums contained in a Bank(Album) [1]
virtual size_t 	getCompositionNb()
// estimation of number of sequences in the whole bank [1]
virtual int64_t estimateNbItems()
// estimation of number of letters in the whole bank [1]
virtual u_int64_t estimateSequencesSize()

/*[1]: Bank has been designed to handle huge sequence files (Fasta or Fastq, 
       plain text or gzipped), as well as set of files (i.e. a BankAlbum). 
       This is the reason why we have methods to estimate content of the Bank 
       (getting that precise information would require to read once the entire 
       Bank, whereas an estimation is very fast to obtain).
*/
```
They will provide some information about the content of the Bank.

### Let's put all players in action using Cython

#### PXD file: the include

First of all, we have to declare what "parts" of GATB-Core we want to expose to Python. These are what we called the "players", above: Bank, IBank and Sequence. 

Using the Cython specifications, here is the way we expose the [Bank](http://gatb-core.gforge.inria.fr/doc/api/classgatb_1_1core_1_1bank_1_1impl_1_1Bank.html) API:

```c
cdef extern from "gatb/bank/impl/Bank.hpp" namespace "gatb::core::bank::impl":  (1)
  cdef cppclass Bank:                                                           (2)
    @staticmethod                                                               (3)
    IBank* open(const string &uri)
```
Or, in plain English: we expose the ```Bank``` class (2) from GATB-Core ```Bank.hpp``` include file (1), and we only provide the ```open()```static method, as it is defined in ```Bank.hpp```. 

In a similar way, here is how we expose:

* [IBank](http://gatb-core.gforge.inria.fr/doc/api/classgatb_1_1core_1_1bank_1_1IBank.html) API:

```c
cdef extern from "gatb/bank/api/IBank.hpp" namespace "gatb::core::bank":
  cdef cppclass IBank(Iterable[Sequence], Bag[Sequence], ISmartPointer):
    size_t getCompositionNb()
    uint64_t estimateNbItems()
    uint64_t estimateSequencesSize()
```
* [Sequence](http://gatb-core.gforge.inria.fr/doc/api/structgatb_1_1core_1_1bank_1_1Sequence.html) API:

```c
cdef extern from "gatb/bank/api/Sequence.hpp" namespace "gatb::core::bank":
  cdef cppclass Sequence(Data):
    string getComment()
    string getQuality()
    char* getDataBuffer()
    size_t getDataSize()
    size_t getIndex()
```
If you compare the APIs above mentioned with the official GATB-Core API documentation, you will notice that ```Bank```, ```IBank``` and ```Sequence``` contain more methods: from the Cython point of view, we only expose the API (_e.g._ methods) we want to use. We can simply ignore the rest of the GATB-Core class definitions.

All the above Cython declarations are contained in the [c_bank.pxd](https://github.com/GATB/pyGATB/blob/master/include/c_bank.pxd) Cython source code; you can review that file to see how it is precisely written.

#### PYI file: the implementation

In order to use a Bank class, which is a c++ GATB-Core element, we now have to write its Python counterpart... this is the purpose of the PYI file [bank.pyi](https://github.com/GATB/pyGATB/blob/master/src/bank.pyi).

From this Cython implementation file, let us have a closer look at the declaration of Bank.

We import our include file:

```c
from c_bank cimport Bank as cBank
```

We declare a Bank class (and this one is the Python name) taking into account to keep a reference to the underlying GATB-Core Bank instance:

```c
cdef class Bank:
  cdef c_bank.IBank* thisptr                         <-- reference to Bank instance (GATB-Core)

  def __cinit__(self, str uri):                      <-- Python constructor
    self.thisptr = cBank.open(uri.encode('ascii'))   <-- call to GATB's Bank constructor
```

Then, let's implement a very basic method we have seen above: ```uint64_t estimateNbItems()```, which gives an estimation of the number of sequences contained in a (potentially very huge) sequence file or set of files (remember that GATB-Core manages Bank Album natively). Here is how we do that using Cython:

```c
  property estimateNbSequences:             <-- we use a property instead of a method. By the way, notice that 
    def __get__(self):                          there is no need for the Python implementation to follow GATB names
      return self.thisptr.estimateNbItems() <-- we call the corresponding method from the GATB's Bank API
```
.../... under construction