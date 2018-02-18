# lsparse64
_Katja Berčič, February 2018_

**lsparse64** is a format for storing undirected labelled multigraphs in a compact manner, using only printable ASCII characters.  It is most suitable for sparse multigraphs.

Brendan McKay has [descriptions](http://users.cecs.anu.edu.au/~bdm/data/formats.txt) for the **graph6**, **sparse6** and **digraph6** encodings.

## Description

All numbers are stored as big endian unsigned integers unless otherwise noted.

The encoded multigraph consists of the character `~` and multigraph data bitstream encoded by [base64](https://en.wikipedia.org/wiki/Base64).

1. number of vertices `N` (32 bit),
2. minimum degree `d` (8 bit),
3. maximum degree `D` (8 bit),
4. number of bits `c` required for label (8 bit),
5. number of bits `n` required for node (8 bit),
6. neighbours list with edge labels and
7. end of line if in file with other graphs.

Furthermore, `c+n` must be a factor of `8`.

### Neighbours list with edge labels

Vertices of the multigraph are assumed to be labeled by integers from `0` to `N-1`.  The neighbourhood of vertex `i` is `i+1`-th in the neighbours list and is encoded by

1. number of neighbours (`n+8-n%8` bits) and
2. list of neighbours with edge labels.

Every item in the list of neighbours with edge labels is encoded as 

1. vertex label (`n` bits)
2. edge label (`c` bits)
an array of pairs `(c(i, j), j)` such that `{i, j}` is an edge of the multigraph labelled `c(i, j)` where `j > i`.






