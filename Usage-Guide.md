## Usage
NeatBio is meant to be used for sequence analysis in bioinformatics and computational biology.
NeatBio comes with 2 main classes for handling and creating sequence
+ Sequence: For creating DNA and RNA sequences.
+ ProteinSeq: For creating with Protein Sequences.

There is also the sequtils subpackage that offer several utilities for working with sequences - which is accessed
using the `neatbio.sequtils`.


### Usage
#### Handling Sequences
+ Neatbio offers the ability to analyze sequences for more insight
+ You can create a simple Sequence Object for working with DNA and RNA
```python
>>>import neatbio as nt
>>> seq1 = nt.Sequence('ATGCATTGA')
>>> seq1.gc
33.33333333333333
>>> seq1.gc_frequency()
3
>>> seq1.at
66.66666666666666
>>> seq1.at_frequency()
6
>>> seq1.transcribe()
'AUGCAUUGA'
>>> mrna = seq1.transcribe()
>>> nt.Sequence(mrna).back_transcribe()
'ATGCATTGA'
>>> 

>>> seq1.translate()
'MH*'
>>> seq1.translate
```

#### Working with Proteins
You can also create a ProteinSeq object to work with only Proteins.
This is meant to separate how we handle DNA,RNA sequence from Protein Sequence.
By that option we can do back_translation of any protein sequence.

+ Note that the `back_translate()` function offers a probable sequence and not the exact
back-translation as multiple codons can represent the same amino acid.

```python
>>> protein1 = nt.ProteinSeq('MIT')
>>> protein1
ProteinSeq(seq='MIT')
>>> protein1.back_translate()
'ATGATAACT'

```


#### Convert 3 Letter Amino Acid to 1 and vice versa
You can also convert a 3 Letter Amino Acid such as `Ala or Leu` etc to  a single letter.
You can also do a vice versa where we convert 1 Letter Amino Acid to 3 Letter Amino Acid.
Finally in case you want to get the full name for an amino acid you can supply the 3 letter Amino Acid 
to get the full amino acid name.

```python
>>> from neatbio.sequtils import convert_3to1,convert_1to3,get_acid_name
>>> convert_3to1('Ala')
'A'
>>> convert_1to3('L')
'Leu'

>>> get_acid_name('Ala')
'Alanine'
```

#### Generate DotPlot
```python
>>> import neatbio as nt 
>>> import neatbio.sequtils as utils
>>> seq1 = nt.Sequence('AGTCGTACT')
>>> seq2 = nt.Sequence('AGGCGCACT')
>>> 
>>> utils.dotplot(seq1,seq2)
 |AGGCGCACT
-----------
A|■     ■  
G| ■■ ■    
T|        ■
C|   ■ ■ ■ 
G| ■■ ■    
T|        ■
A|■     ■  
C|   ■ ■ ■ 
T|        ■
>>> 

```

#### Reading FASTA Files
```python
>>> import neatbio as nt 
>>> file1 = nt.read_fasta('sequence.fasta')
>>> file1['seqRecord']


>>> seq1 = nt.Sequence(file1['seqRecord'])
```
