
### API Reference for NeatBio.Sequtils
+ [neatbio.sequtils](#nt_sequtils)
+ [neatbio.sequtils.at_content](#nt_sequtils_at_content)
+ [neatbio.sequtils.at_frequency](#nt_sequtils_at_frequency)
+ [neatbio.sequtils.back_translate](#nt_sequtils_back_translate)
+ [neatbio.sequtils.convert_1to3](#nt_sequtils_convert_1to3)
+ [neatbio.sequtils.convert_3to1](#nt_sequtils_convert_3to1)
+ [neatbio.sequtils.count_kmers](#nt_sequtils_count_kmers)
+ [neatbio.sequtils.dotplot](#nt_sequtils_dotplot)
+ [neatbio.sequtils.fahr_to_celsius](#nt_sequtils_fahr_to_celsius)
+ [neatbio.sequtils.full_amino_acid_name](#nt_sequtils_full_amino_acid_name)
+ [neatbio.sequtils.gc_content](#nt_sequtils_gc_content)
+ [neatbio.sequtils.gc_frequency](#nt_sequtils_gc_frequency)
+ [neatbio.sequtils.get_acid_name](#nt_sequtils_get_acid_name)
+ [neatbio.sequtils.get_kmers](#nt_sequtils_get_kmers)
+ [neatbio.sequtils.groupby](#nt_sequtils_groupby)
+ [neatbio.sequtils.hamming_distance](#nt_sequtils_hamming_distance)
+ [neatbio.sequtils.kmer_distance](#nt_sequtils_kmer_distance)
+ [neatbio.sequtils.levenshtein_distance](#nt_sequtils_levenshtein_distance)
+ [neatbio.sequtils.math](#nt_sequtils_math)
+ [neatbio.sequtils.melting_temp](#nt_sequtils_melting_temp)
+ [neatbio.sequtils.melting_temp_gc](#nt_sequtils_melting_temp_gc)
+ [neatbio.sequtils.minimum_edit_distance](#nt_sequtils_minimum_edit_distance)
+ [neatbio.sequtils.occurence](#nt_sequtils_occurence)
+ [neatbio.sequtils.read_fasta](#nt_sequtils_read_fasta)


### NeatBio Sequtils
**neatbio.sequtils**<a name="nt_sequtils"><a>
The neatbio sequtils subpackage contains several utilities for working with DNA and Protein Sequence.
```python
>>> import neatbio.sequtils as utils
```

**neatbio.sequtils.read_fasta()**<a name="nt_sequtils_read_fasta"><a>
Reads a FASTA file format and return a dictionary with the header and seqRecord. The header shows the description and the ID whiles the seqRecord is for the actual sequence.
```python
>>> import neatbio as nt 
>>> seqfile1 = nt.read_fasta('sequence.fasta')

```
**neatbio.sequtils.back_translate(seq)**<a name="nt_sequtils_back_translate"><a>
Returns a probable DNA sequence of A Protein as a back translation. Since most codons may encode
for the same Amino Acid the result may not always be 100% accurate.
```python
>>> import neatbio.sequtils as utils
>>> utils.back_translate('MITITV')
'ATGATAACTATAACTGTT'
>>> dna2 = nt.Sequence('ATGATAACTATAACTGTT')
>>> dna2
Sequence(seq='ATGATAACTATAACTGTT',seqtype='DNA')
>>> dna2.translate()
'MITITV'
>>> 

```

**neatbio.sequtils.dotplot(seq1,seq2)**<a name="nt_sequtils_dotplot"><a>
Returns a dotplot of two sequence.
```python
>>> import neatbio.sequtils as utils
>>> utils.dotplot(seq1,seq2)
```

**neatbio.sequtils.convert_1to3**<a name="nt_sequtils_convert_1to3"><a>
Convert 1 letter Amino Acid to 3lettered Amino Acid
```python
>>> import neatbio.sequtils as utils
>>> utils.convert_1to3('M')
'Met'
>>> utils.convert_1to3('MITIV')
'MetIleThrIleVal'

```


**neatbio.sequtils.convert_3to1**<a name="nt_sequtils_convert_3to1"><a>
Convert 3 letter Amino Acid to 1lettered Amino Acid
```python
>>> import neatbio.sequtils as utils
>>> utils.convert_3to1('Met')
'M'
>>> utils.convert_3to1('MetIleThrIleVal')
'MITIV'

```

**neatbio.sequtils.get_acid_name**<a name="nt_sequtils_get_acid_name"><a>
Returns the full amino acid name for a 3 lettered Amino Acid
```python
>>> import neatbio.sequtils as utils
>>> utils.get_acid_name('Met')
'Methionine'
>>> utils.get_acid_name('MetIleThrIleVal')
'MethionineIsoleucineThreonineIsoleucineValine'
```

**neatbio.sequtils.hamming_distance**<a name="nt_sequtils_hamming_distance"><a>
Returns the hamming distance between two sequence of equal length.
```python
>>> import neatbio.sequtils as utils
>>> utils.hamming_distance('ATGCTAAT','ATGGTAAG')
2

```

**neatbio.sequtils.levenshtein_distance**<a name="nt_sequtils_levenshtein_distance"><a>
Returns the levenshtein distance between two sequence.
```python
>>> import neatbio.sequtils as utils
>>> utils.levenshtein_distance('ATGCTAAT','ATGGTAAG')
{'distance': 4, 'ratio': 0.75}

```

**neatbio.sequtils.minimum_edit_distance**<a name="nt_sequtils_minimum_edit_distance"><a>
Returns the minimum_edit distance between two sequence.
```python
>>> import neatbio.sequtils as utils
>>> utils.minimum_edit_distance('ATGCTAAT','ATGGTAAG')
2
```

**neatbio.sequtils.kmer_distance**<a name="nt_sequtils_kmer_distance"><a>
Returns the unique kmers and the kmer distance between two sequence.This is the number of dissimilar
kmers among the two sequence.
```python
>>> import neatbio.sequtils as utils
>>> utils.kmer_distance('ATGCTAAT','ATGGTAAG')
{'GGT', 'GTA', 'AAG', 'AAT', 'TGG', 'GCT', 'TGC', 'CTA'}
0.8

```

**neatbio.sequtils.get_kmers(seq,k=3)**<a name="nt_sequtils_get_kmers"><a>
Returns the n-length kmers of a sequence where k is the number of mers.
```python
>>> import neatbio.sequtils as utils
>>> utils.get_kmers('ATGCTAATG',3)
['ATG', 'CTA', 'ATG']

```
