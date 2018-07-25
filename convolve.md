# Introduction

The convolve program runs one-dimensional Gaussian convolution kernels over a spectral dataset.

# Inputs

![Screenshot](http://dijital.ca/files/hlrg/contrem/wiki/img/convolve.png)

The kernels are generated from the Band Definition file, which must be in in the format, 

Band Index|Wavelength|Full Width at Half Maximum
----------|----------|--------------------------

* The band index is a 1-based index into the list of bands (1, 2, 3, ...)
* The wavelength units don't matter so long as they're consistent across inputs.
* The full width at half maximum (FWHM) is the width of the Gaussian curve at half of its maximum magnitude.
* The column name doesn't matter; the column order does.
* Input is expected to be a comma-delimited text file (CSV).

The spectral input is an ENVI file.

The output file will be a CSV.

The input scale scales the input intensity values before any processing takes place.

The tolerance defines the minimum magnitude of the Gaussian. The kernel will not extend beyond this point.

# Explanation

This program performs a convolution by moving a "kernel" across the input dataset to produce a new dataset. It is essentially an interpolation exercise that produces intensity values for bands that are not present in the original dataset, based on the intensities of bands that are.

The process is as follows:

1) For each output band, configure the Gaussian using the wavelength and the full width at half maximum (FWHM). The latter need not be constant across bands. Standard deviation of the Gaussian can be derived from the FWHM by the formula,
\sigma = \frac{FWHM}{2\sqrt{\ln{2}}}
for the function whose integral is 1.
2) Determine the input band indices by sampling the Gaussian at each of their wavelengths and excluding those for which the Gaussian value is lower than the threshold. This gives a sequence of indices of input bands which will contribute to an output band.
3) Create an array (the kernel) by computing the Gaussian for each input wavelength and storing it in the array.
4) Normalize this kernel so that all elements sum to 1.
5) For each output band, process the input bands for the corresponding indices and add them to the output band.

