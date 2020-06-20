This is the Wiki page for the HLRG tools, including:

* [contrem](https://github.com/rskelly/contrem/wiki/contrem) -- The convex hull continuum removal tool.
* [convolve](https://github.com/rskelly/contrem/wiki/convolve) -- The spectral convolution tool.
* [reflectance](https://github.com/rskelly/contrem/wiki/reflectance) -- Tool for calculating reflectance from radiance images.
* [refl_regress](https://github.com/rskelly/contrem/wiki/refl_regress) -- Script for calculating surface reflectance from regression coefficients.
* [pc2grid](https://github.com/rskelly/contrem/wiki/pc2grid) - Compute statistical derivatives from point clouds.
* [pcnorm](https://github.com/rskelly/contrem/wiki/pcnorm) -- Normalize point clouds.
* [voidfill](https://github.com/rskelly/contrem/wiki/voidfill) -- Fill voids in LiDAR-derived rasters, using "alpha shapes."

# Installation

Install the program by doing the usual:

## Linux
1) Checkout from git
2) mkdir build
3) cd build
4) cmake -DCMAKE_INSTALL_PREFIX=/usr/local ..
5) make
6) sudo make install

The program requires GDAL and GEOS so these must be installed first.

## OSX
1) ./INSTALL_OSX.sh

The program requires GDAL and GEOS so these must be installed first. The install script attempts this
using homebrew.

## Windows
1) Nope.

# Set your PATH

On Linux and OSX it will be convenient to add the bin directory for the tools to your path, like so:

`export PATH=$PATH:/path/to/bin`

Then you can invoke the programs just by typing their name at the prompt.