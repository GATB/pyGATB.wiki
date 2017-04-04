## Presentation

The pyGATB wrapper fully relies on the [Cython](http://cython.org/) compiler. Cython code is a superset of standard Python and is compiled into C/C++ that use the native CPython C API. This middleground allows to simultaneously declare new Python types and call C/C++ functions.

To enable the use of GATB-Core native c++ calls from a Python3 software you almost just need to write two files:

* a ```.PXD``` file: it describes the c/c++ APIs (from GATB-Core) you want to expose to Python; a ```.PXD```file can be viewed as an include.
* a ```.PYX``` file: it contains the Python business logic to use in a Python source code; a ```.PYX```file can be viewed as an implementation of a single python extension module (a `import`able shared-object library). In pyGATB, the extension module source is `core.pyx`, but it's content is split into multiple ```.PYI``` files.

There is also another important requirement:

* to understand the [GATB-Core c++ API](http://gatb-core.gforge.inria.fr/doc/api/index.html) so that one can convert these c++ APIs into Cython ones. For instance, it's important to get the intricacies of memory management and the liveness of C++ instances.

## A concrete example: Bank API

### Presentation of the players: Bank, IBank and Sequence

As you may already know, GATB-CORE's [Bank](http://gatb-core.gforge.inria.fr/doc/api/classgatb_1_1core_1_1bank_1_1impl_1_1Bank.html) is the class representing a set of sequences, _i.e._ a file of reads. 

Looking at the API of ```Bank``` (see [here](http://gatb-core.gforge.inria.fr/doc/api/classgatb_1_1core_1_1bank_1_1impl_1_1Bank.html)), you may notice that this class provides this quite interesting method:

```c
static IBank * open (const std::string &uri)
```

This is THE method to use to open a sequence file with GATB-Core. 

In turn, we can see that the ```open()```method returns an instance of the ```IBank``` class. 

Looking at the definition of ```IBank``` (see [here](http://gatb-core.gforge.inria.fr/doc/api/classgatb_1_1core_1_1bank_1_1IBank.html)), we can see that it inherits from ```Iterable<Sequence>```. This class hierarchy gives a key feature: we have to use that iterator to get the many sequences contained in the ```Bank``` instance.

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
They will provide some information about the content of the ```Bank```.

### Let's put all players in action using Cython

#### PXD file: the include

First of all, we have to declare what "parts" of GATB-Core we want to expose to Python. These are what we called the "players", above: ```Bank```, ```IBank``` and ```Sequence```. 

Using the Cython specifications, here is the way we expose the [Bank](http://gatb-core.gforge.inria.fr/doc/api/classgatb_1_1core_1_1bank_1_1impl_1_1Bank.html) API:

```c
cdef extern from "gatb/bank/impl/Bank.hpp" namespace "gatb::core::bank::impl":  (1)
  cdef cppclass Bank:                                                           (2)
    @staticmethod                                                               (3)
    IBank* open(const string &uri)
```
Or, in plain English: we expose the ```Bank``` class (2) from GATB-Core ```Bank.hpp``` include file (1), and we only provide the ```open()```static method (3), as it is defined in ```Bank.hpp```. 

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
If you compare the above mentioned APIs with the official GATB-Core API documentation, you will notice that ```Bank```, ```IBank``` and ```Sequence``` contain more methods: from the _Cython_ point of view, we only expose the API (_e.g._ methods) we want to use. We can simply ignore the rest of the GATB-Core class definitions.

All the above declarations are contained in the [c_bank.pxd](https://github.com/GATB/pyGATB/blob/master/include/c_bank.pxd) _Cython_ source code; you can review that file to see how it is precisely written.

#### PYI file: the implementation

In order to use a ```Bank``` class, which is a c++ GATB-Core element, we now have to write its Python counterpart... this is the purpose of the PYI file [bank.pyi](https://github.com/GATB/pyGATB/blob/master/src/bank.pyi).

From this _Cython_ implementation file, let us have a closer look at the implementation of ```Bank```.

We import our include file:

```c
from c_bank cimport Bank as cBank
```

We declare a Python ```Bank``` class in such a way that it keeps a reference to the underlying GATB-Core ```Bank``` instance:

```c
cdef class Bank:
  cdef c_bank.IBank* thisptr                         <-- reference to Bank instance (GATB-Core)

  def __cinit__(self, str uri):                      <-- Python constructor
    self.thisptr = cBank.open(uri.encode('ascii'))   <-- call to GATB's Bank constructor
```

Then, let's implement a very basic method we have seen above: ```uint64_t estimateNbItems()```, which gives an estimation of the number of sequences contained in a (potentially very huge) sequence file or set of files (remember that GATB-Core natively manages [BankAlbum](http://gatb-core.gforge.inria.fr/doc/api/classgatb_1_1core_1_1bank_1_1impl_1_1BankAlbum.html)). Here is how we do that using _Cython_:

```c
  property estimateNbSequences:             <-- we use a property instead of a method. By the way, notice that 
    def __get__(self):                          there is no need for the Python implementation to follow GATB names
      return self.thisptr.estimateNbItems() <-- we call the corresponding method from the GATB's Bank API
```

### Adding iterator over Sequences on Bank

Now, the core of the ```Bank``` API is designed to give an efficient access to the sequences. For that purpose, GATB-Core provides [Sequence](http://gatb-core.gforge.inria.fr/doc/api/structgatb_1_1core_1_1bank_1_1Sequence.html) and  [Iterator<Sequence>](http://gatb-core.gforge.inria.fr/doc/api/classgatb_1_1core_1_1tools_1_1dp_1_1Iterator.html) for which we have to provide _Cython_ counterparts.

A GATB-Core ```Sequence``` is made of:

* an _index value_
* a _description_
* a _sequence of nucleotides_ 
* a _quality string_ (FastQ only)

So the skeleton of our _Cython_ based ```Sequence``` is as follows:

```c
cdef class Sequence:
  # index value
  cdef public size_t index
  # description, sequence and quality
  cdef public bytes comment, sequence, quality

  def __init__(self):
    # require to use fromCpp() method from SequenceIterator
    raise TypeError('Sequence cannot be instantiated from Python')

  def __len__(self):
    return len(self.sequence)

  def __bytes__(self):
    return self.sequence
  
  @staticmethod
  cdef fromCpp(c_bank.Sequence &cseq):            <--- its use is explained just below
    # Creates a 'Cython' Sequence from a 'GATB' one    
    cdef Sequence seq = Sequence.__new__(Sequence)
    if cseq.getDataEncoding() != 0: #cData.Encoding_e.ASCII:
      raise NotImplemented('Only ascii sequences are supported')
    seq.sequence = cseq.getDataBuffer()[:cseq.getDataSize()]
    seq.index = cseq.getIndex()
    seq.comment = cseq.getComment()
    seq.quality = cseq.getQuality()
    return seq
```

You won't access ```Sequence``` directly from a _Python_ perspective. However, you will do that by way of an ```iterator``` available from ```Bank```. So, after creating the ```Sequence``` class, we simply create the corresponding ```SequenceIterator```, as follows:

```c
cdef class SequenceIterator:
  # we keep a reference to underlying Iterator<Sequence> from GATB-Core
  cdef c_tools.Iterator[c_bank.Sequence]* thisptr

  # implementation of next()
  def __next__(self):
    if self.thisptr.isDone():
      raise StopIteration()
    else:
      # we get next sequence from GATB-Core Iterator
      self.thisptr.next()
      # we provide its Cython counterpart
      return Sequence.fromCpp(self.thisptr.item())
            
  def __iter__(self):
    return self
```

Finally, we give an access to this ```SequenceIterator``` from the ```Bank``` class by adding an implementation of ```iter()```method as follows:

```c
  def __iter__(self):
    # we create a Cython SequenceIterator
    cdef SequenceIterator it = SequenceIterator()
    # we get the Iterator<Sequence> from 'self.thisptr' which is an instance of a GATB-Core Bank class
    cdef c_tools.Iterator[c_bank.Sequence]* cit = self.thisptr.iterator()
    # we 'connect' Cython and GATB-Core players
    it.thisptr = cit
    it.thisptr.first()
    return it
```

### Putting it all together

You can review the entire implementation of _Cython_ ```Bank```, ```SequenceIterator``` and ```Sequence``` within the [bank.pyi](https://github.com/GATB/pyGATB/blob/master/src/bank.pyi) file.

### Using pyGATB wrapper

Using _pyGATB_ to read a file of reads is as simple as:

```python
# We import pyGATB.Bank
from gatb import Bank
  
# We create the bank representation of the Fasta sequence file 
bank=Bank('query.fa')

# We display bank file name and type
print ("File '%s' is of type: %s"% (bank.uri, bank.type))

# We iterate over some sequences
for i, seq in enumerate(bank):
  seqid=seq.comment.decode("utf-8").split(" ")[0]
  print('%d: %s: %d letters' % (i, seqid, len(seq)))
```

This code snippet is taken from [read_seq.py](https://github.com/GATB/pyGATB/blob/master/samples/read_seq.py). More code snippets are available in [samples](https://github.com/GATB/pyGATB/blob/master/samples) directory from [pyGATB project](https://github.com/GATB/pyGATB).

## Code organization

* GATB-Core API declarations are all provided within several **PXD** files located in the [include](https://github.com/GATB/pyGATB/tree/master/include) directory
* Cython declarations are all located within several **PYI** files located in the [src](https://github.com/GATB/pyGATB/tree/master/src) directory
* in turn, all PYI files are added to the [core.pyx](https://github.com/GATB/pyGATB/blob/master/src/core.pyx) file
* finally, the magic of compiling all this _Cython_ code comes from [this](https://github.com/GATB/pyGATB/blob/master/src/CMakeLists.txt) CMake project file

## Code compiling

Compiling pyGATB's Cython codes is done as follows ([requirements](https://github.com/GATB/pyGATB/wiki/Use-pyGATB-from-its-source-code#dependencies)):

```bash
cd <pyGATB_Home>
mkdir build ; cd build
cmake ..
```
More on building pyGATB source code: [Linux](https://github.com/GATB/pyGATB/wiki/Use-pyGATB-from-its-source-code#build-pygatb-on-linux), [MacOSX](https://github.com/GATB/pyGATB/wiki/Use-pyGATB-from-its-source-code#build-pygatb-on-osx).

Then, you can test pyGATB as follows (run that command from the _build_ directory):

```bash
python3 setup.py test
```

This Python command executes test snippets located in the [tests](https://github.com/GATB/pyGATB/tree/master/tests) directory. Upgrading pyGATB Cython codes should imply you also upgrade these test snippets to continuously check new and updated codes.

To let Python be aware of the pyGATB module, run this command (still from the _build_ directory):

```bash
python3 setup.py install --user
```

```--user```implies that pyGATB is only installed for YOU, not for the entire system: recommended when developing the pyGATB module.

As soon as pyGATB module is installed in Python, run a pyGATB based code snippet as follows:

```bash
python3 ../samples/read_album.py
```

## CMake and Cython

A normal Python package is build with a `setup.py`. This build process employ the distutils and setuptools. It even allows to compile C and Cython extension modules. However, with pyGATB, we don't use this last part since the configuration process of gatb-core is based on CMake.

The CMake project builds `core.so` and replicates the python source tree (`setup.py`, `src` and `tests` directories) in the build directory. The `setup.py` commands are then run from there.
