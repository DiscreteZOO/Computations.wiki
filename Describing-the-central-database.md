Having databases of several kinds of objects in one place should result in several synergetic benefits.  In no particular order,
* searching can result in **discovery** of different related objects.

# Fingerprints

[Tenner](http://math.mit.edu/conferences/stanley70/Site/Slides/Tenner.pdf) uses the term fingerprint to describe a small, canonical and language independent identifier of an object.  It might be worthwhile

## Fingerprints for graphs?

Currently, the Discrete Zoo database uses one of the canonical labelings implemented in [Nauty](http://pallini.di.uniroma1.it) as a graph fingerprint (for now, this suffices).  There are some issues in using canonical labelings as graph fingerprints, and most likely, several canonical labelings should eventually be used for each graph. In such a situation, testing whether a graph is already included in the database would start by computing all of the types of labelings used by the database at the same time and searching for the one that is computed first.