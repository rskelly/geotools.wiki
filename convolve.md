The convolve program runs one-dimensional Gaussian convolution kernels over a spectral dataset.

![Screenshot](https://github.com/rskelly/contrem/tree/convolution/wiki/img)

The kernels are generated from the Band Definition file, which must be in in the format, 

Band Index|Wavelength|Full Width at Half Maximum
----------|----------|--------------------------

* The band index is a 1-based index into the list of bands (1, 2, 3, ...)
* The wavelength units don't matter so long as they're consistent across inputs.
* The full width at half maximum (FWHM) is the width of the Gaussian curve at half of its maximum value.
* The column name doesn't matter; the column order does.
* Input is expected to be a column-delimited text file.

The spectral input is an ENVI file.

The output file will be a CSV.

The input scale scales the input intensity values before any processing takes place.

