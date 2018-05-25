# lsparse6
_Katja Berčič, Janoš Vidali; May 2018_

**lsparse6** is a format for storing undirected labelled multigraphs in a compact manner, using only printable ASCII characters.  It is most suitable for sparse multigraphs.

Brendan McKay has [descriptions](http://users.cecs.anu.edu.au/~bdm/data/formats.txt) for the **graph6**, **sparse6** and **digraph6** encodings.

## Description

All numbers are stored as big endian unsigned integers unless otherwise noted.

The format consists of:
1. the [`sparse6`](http://users.cecs.anu.edu.au/~bdm/data/formats.txt) encoding of the unlabelled graph,
3. the character `#`,
4. `ord(x)-63` encoding of the number of labels and list of labels.

### List of labels

`lsparse6` uses [McKay's `N`](http://users.cecs.anu.edu.au/~bdm/data/formats.txt) to determine the number of bytes needed to write the number of labels.
```
  If 0 <= n <= 62, define N(n) to be the single byte n+63.
  If 63 <= n <= 258047, define N(n) to be the four bytes
      126 R(x), where x is the bigendian 18-bit binary form of n.
  If 258048 <= n <= 68719476735, define N(n) to be the eight bytes
      126 126 R(x), where x is the bigendian 36-bit binary form of n.
```

Let `k` be the number of bits needed to represent `l-1` in binary.  The edge labels are listed in the same order as in the graph encoding, each label represented by `k` bits.  This sequence is packed in a bigendian order and padded with `1`-bits to a multiple of `6`. 

