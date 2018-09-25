# Introduction

The `reflectance` app provides a means of converting a raw radiance image to a reflectance image, using convolved spectra from a downwelling radiometer. This document assumes that the irradiant spectra have been convolved using the band map for the radiant spectrometer before hand. This can be done using the [convolve](https://github.com/rskelly/contrem/wiki/convolve) tool.

![Reflectance Application](https://github.com/rskelly/contrem/blob/master/wiki/img/reflectance.png)

# Usage

Fill in the fields and click `run`.

The fields in the application are:

* IMU GPS - The imu_gps.txt file emitted by the Applanix APX-15. This contains a mapping from the GPS timestamp to a UTC date and time.
* IMG Time Offset - This is the number of (decimal) hours that the UTC timestamp from the IMU GPS file should be offset. Usually this will be zero.
* Frame Index - This is a frameIndex_#.txt file, which gives a mapping between the radiant spectrometer's output row and the GPS timestamp.
* Radiance Raster - This is the raw output from the radiant spectrometer.
* Convolved Irradiance - This is the output from the downwelling spectrometer (i.e. the Ocean Optics Flame), convolved using the band map from the radiant spectrometry. That is, it should have the same number of bands with the same wavelengths.
* Irrad. Time Offset - The downwelling radiometer uses the local time of the computer to stamp its readings. This time, unlike that of the APX-15 is not UTC and must be converted using an offset. This is given in decimal hours. On the West Coast of Canada, in summer, this offset is typically +7, plus any offset attributable to the mismatch between its time and the global GPS time.
Reflectance Output - This is the file name of the reflectance image.