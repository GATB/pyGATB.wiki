**Sequence** is the representation of a nucleotide sequence (_e.g._ a read). 

You do not create Sequence directly. Instead, [Bank](https://github.com/GATB/pyGATB/wiki/Bank-API) is used to read Fasta or Fastq files. In turn, Bank enables you to iterate over Sequences, as illustrated in this short code snippet:

```python
# We iterate over some sequences.
for i, seq in enumerate(bank):
  # 'seq' is of type 'Sequence'.
  # Accessing 'Sequence' internals is done as follows:
  #   sequence header : seq.comment
  #   sequence quality: seq.quality (Fastq only)
  #   sequence letters: seq.sequence
  #   sequence size   : len(seq)
  seqid=seq.comment.decode("utf-8").split(" ")[0]
  if i<5:
    print('%d: %s: %d letters' % (i, seqid, len(seq)))
```

(This code is taken from [here](https://github.com/GATB/pyGATB/blob/master/samples/read_seq.py)).

