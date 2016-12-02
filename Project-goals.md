Discrete Zoo was conceived under the assumption that mathematical community would benefit greatly from a simple to use, central platform capable of hosting databases of mathematical results in the lines of [OEIS](http://oeis.org), [MathSciNet](http://www.ams.org/mathscinet/), [House of Graphs](https://hog.grinvin.org) and others.  Recently, the paper [Fingerprint Databases for Theorems](http://www.ams.org/notices/201308/rnoti-p1034.pdf) was brought to the team's attention, which describes the existing needs far more eloquently.

The core idea of Discrete Zoo is to provide and combine several tools into one platform.  The following tools have the highest priority and will likely be added and developed in the order in which they are listed.  The description below is not final and will likely change and grow as we explore the possibilities.

* A [central database](https://github.com/DiscreteZOO/DiscreteZOO-core) of objects and their properties.  The rest of the tools will mainly provide ways to interact with the database.  At the moment, the only objects contained in the database are certain kinds of graphs, which serve as a basic testing ground for the software we are developing.  The goal is for the database to support various kinds of objects and to make inclusion of new types of objects easy. All objects will also carry relevant references to research papers.

* The [Sage interface](https://github.com/DiscreteZOO/DiscreteZOO-sage) to a database of graphs and other combinatorial objects is actively developed by Janoš Vidali.

* An [online portal](http://discretezoo.xyz) for interaction with the database and some of the other tools.  Visitors will be able to search the database for objects and filter search results with respect to their properties.

* A computation automation tool will enable users to quickly test hypotheses and compute new properties of objects by exploiting the parallel nature of such computations.