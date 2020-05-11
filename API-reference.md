### API Reference
This page gives a simple overview of all the various objects,functions and methods of neatbio.

There are two main subpackages.
+ [neatbio.sequtils](https://github.com/Jcharis/neatbio/wiki/API-reference---NeatBio-Sequtils)
+ neatbio.alignments

### NeatBio Core
+ [Sequence](#sequence)
+ [ProteinSeq](#proteinseq)
+ [neatbio.Sequence.seq](#nt_seq)
+ [neatbio.Sequence.seqtype](#nt_seqtype)
+ [neatbio.Sequence.gc](#nt_gc)
+ [neatbio.Sequence.at](#nt_at)
+ [neatbio.Sequence.gc_frequency](#nt_gc_frequency)
+ [neatbio.Sequence.at_frequency](#nt_at_frequency)
+ [neatbio.Sequence.complement](#nt_complement)
+ [neatbio.Sequence.reverse_complement](#nt_reverse_complement)
+ [neatbio.Sequence.transcribe](#nt_transcribe)
+ [neatbio.Sequence.back_transcribe](#nt_back_transcribe)
+ [neatbio.Sequence.translate](#nt_translate)
+ [neatbio.Sequence.get_symbol_frequency](#nt_get_symbol_frequency)



**Sequence**<a name="sequence"><a>
The neatbio Sequence class is for creating sequence be it DNA or RNA sequence.
It is used when working with sequences and it comes with various methods and functions
```python
Sequence(seq="ATGC",seqtype="DNA")
```
To create an RNA Sequence you will have to change the `seq_type` to RNA.

**ProteinSeq**<a name="proteinseq"><a>
For working with protein sequence we can utilize the `ProteinSeq` class.This gives you the 
option of doing back_translation,checking for the aromaticity and more.


**Sequence.seq**<a name="nt_seq"><a>
Stores the sequence value and returns a Sequence Class

#### Examples
```python
>>> import neatbio as nt 
>>> dna = nt.Sequence('ATGC')
>>> dna
Sequence(seq='ATGC',seqtype='DNA')
```

```python
>>> dna2 = nt.Sequence()
>>> dna2.seq = "ATGC"
```

**Sequence.seq_type**<a name="nt_seq_type"><a>
Returns the sequence type of the Sequence. Defalt is DNA
You can also change the sequence type to RNA but not A Protein Sequence. For Protein Sequences 
see **ProteinSeq**<a name="proteinseq"><a>


**Sequence.gc**<a name="nt_gc"><a>
Returns the GC content of the sequence supplied.This is a property of the Sequence Class, to use the term gc_content, you can import it from the `sequtils` subpackage.
```python
>>> import neatbio as nt 
>>> dna = nt.Sequence('ATGC')
>>> dna
Sequence(seq='ATGC',seqtype='DNA')
>>> dna.gc
33.33333333333333

```

**Sequence.at**<a name="nt_at"><a>
Returns the AT content of the sequence supplied.This is a property of the Sequence Class, to use the term at_content, you can import it from the `sequtils` subpackage.
```python
>>> import neatbio as nt 
>>> dna = nt.Sequence('ATGC')
>>> dna
Sequence(seq='ATGC',seqtype='DNA')
>>> dna.at
66.66666666666666

```

**Sequence.gc_frequency()**<a name="nt_gc_frequency"><a>
Returns the count or frequency of GC  of a sequence.
```python
>>> dna.gc_frequency()
2
```

**Sequence.at_frequency()**<a name="nt_at_frequency"><a>
Returns the count or frequency of AT  of a sequence.
```python
>>> dna.at_frequency()
4
```
**Sequence.get_symbol_frequency()**<a name="nt_get_symbol_frequency"><a>
Returns the count or frequency of AT  of a sequence.
```python
>>> dna.get_symbol_frequency()
{'A': 2, 'T': 2, 'G': 1, 'C': 1}
```


**Sequence.complement()**<a name="nt_complement"><a>
Returns the direct complement of a sequence.Where A pairs with T and G pairs with C and vice versa
```python
>>> dna = nt.Sequence('ATGCAT')
>>> dna.complement()
Sequence(seq='TACGTA',seqtype='DNA')

```


**Sequence.reverse_complement()**<a name="nt_reverse_complement"><a>
Returns the reverse complement of a sequence.Where A pairs with T and G pairs with C and vice versa in the reverse order
```python
>>> dna = nt.Sequence('ATGCAT')
>>> dna.reverse_complement()
'ATGCAT'
```

**Sequence.transcribe()**<a name="nt_transcribe"><a>
Returns a new Sequence by convert DNA to mRNA as a transcript of the DNA Sequence.
```python
>>> dna = nt.Sequence('ATGCAT')
>>> mrna = dna.transcribe()
>>> mrna 
Sequence(seq='AUGCAU',seqtype='RNA')
```

**Sequence.back_transcribe()**<a name="nt_back_transcribe"><a>
Returns a new Sequence by convert mRNA back to DNA.
```python
>>> mrna.back_transcribe()
Sequence(seq='ATGCAT',seqtype='DNA')
>>>str(mrna.back_transcribe())
'ATGCAT'
```

**Sequence.translate()**<a name="nt_translate"><a>
Returns a Protein Sequence by convert DNA to Protein/Amino Acids.You can also translate an mRNA to amino acids.
```python
>>> dna = nt.Sequence('ATGCAT')
>>> protein1 = dna.translate()
>>> protein1
'MH'
```

```python
>>> dna = nt.Sequence('ATGCAT')
>>> mrna = dna.transcribe()
>>> mrna
Sequence(seq='AUGCAU',seqtype='RNA')
>>> mrna.translate()
'MH'
>>> 
```