# pc2grid

`pc2grid` computes a selection of descriptive statistics on point clouds of arbitrary size. Output can consist of multiple raster files, or a multi-band raster. Points are queried in a circular region centred on each cell, with a configurable radius (the default is one half the length of the cell's diagonal).

`pc2grid` uses a file-backed quadtree with an LRU cache for rapid processing of arbitrarily large point clouds that need not be sorted.

## Computers

The program contains a number of "computers," each of which provides one or more derivatives from the set of points associated with a single cell. These are:

* The point count (always present).
* Minimum, Maximum.
* Mean, Variance, Standard deviation.
* Percentile, decile, quartile (individually selectable).
* Biometrics - a set of statistics including L-Moments, Canopy Closure Fraction, Gap Fraction and other summary statistics.
* Arc-Chord Rugosity ([DuPreez 2014](https://link.springer.com/article/10.1007/s10980-014-0118-8))
