# Introduction

Application for applying continuum removal to hyperspectral imagery by applying a convex hull to a subset of the spectrum in each cell. Properties of the hull geometry can be correlated with specific attributes of the subject, e.g., plant health.

# Usage

## GUI Mode

`contrem` can be run in GUI mode by simply typing `contrem` at a command line.

<a href="/rskelly/geotools/blob/master/wiki/img/contrem_gui.png" title="Enlarge"><img src="/rskelly/geotools/blob/master/wiki/img/contrem_gui.png" alt="Contrem GUI" width="400" /></a>

`Spectral Dataset` is a raster or spreadsheet (CSV) containing spectra. Rasters contain values for individual wavelengths per-band, and spreadsheets per-column. If a spreadsheet is used, the fields below the file selector are used to filter the input.

`Sample Points` are used to select specific cells for analysis. Generally useful only for rasters.

`CR Method` determines whether a convex hull is used (which will capture peaks within the spectrum rather than only at the ends), and line, which connects the start and end point of the spectrum.

`First Wavelength` and `Last Wavelength` restrict the portion of the spectrum used for analysis.

The first image below shows the original spectrum with the long edge of the convex hull joining its ends. The second image shows the same spectrum normalized against the edge, such that the slope is set to zero.

<a href="/rskelly/geotools/blob/master/wiki/img/contrem_orig__38_4.png" title="Enlarge"><img src="/rskelly/geotools/blob/master/wiki/img/contrem_orig__38_4.png" alt="Original Spectrum and Convex Hull" align="left" width="300" /></a>

<a href="/rskelly/geotools/blob/master/wiki/img/contrem_norm__38_4.png" title="Enlarge"><img src="/rskelly/geotools/blob/master/wiki/img/contrem_norm__38_4.png" alt="Normalized Spectrum" width="300" /></a>

The following three images show the convex hull area and the long segment slope and y-intercept for each pixel in a spectral raster.

<a href="/rskelly/geotools/blob/master/wiki/img/contrem_hull_area.jpg" title="Enlarge"><img src="/rskelly/geotools/blob/master/wiki/img/contrem_hull_area.jpg" alt="Area" align="left" width="200" /></a>

<a href="/rskelly/geotools/blob/master/wiki/img/contrem_slope.jpg" title="Enlarge"><img src="/rskelly/geotools/blob/master/wiki/img/contrem_slope.jpg" alt="Slope" align="left" width="200" /></a>

<a href="/rskelly/geotools/blob/master/wiki/img/contrem_yint.jpg" title="Enlarge"><img src="/rskelly/geotools/blob/master/wiki/img/contrem_yint.jpg" alt="Y-Intercept" width="200" /></a>


## Command Line

`contrem` can be run directly from the command line. Running it without arguments will yield the following:

    Usage: contrem [options]
     -d A GDAL-readable data file containing spectral samples; can contain any number of bands >= 2.
     -r An ENVI ROI text file.
     -b A CSV file containing a mapping from wavelength to (1-based) band index.
     -w An integer giving the (0-based) column index in -b which contains wavelengths.
     -i An integer giving the (0-based) column index in -b which contains the band indices.
     -z If given, indicates the presence of a header in the band map that must be skipped.
     -o An output file template. This is a filename with no extension that will be modified as appropriate. Parent directories will be created.
     -l The minimum wavelength to consider.
     -h The maximum wavelength to consider.
     -s The size of the buffer. Default is 256. Larger buffers are possible, but one must consider that multiple buffers may be in memory at once.
     -t The number of threads to use. Default 2.
     -p By default, sample statistics are used. This flag forces the use of population statistics.
     -v The driver to use for output rasters. Defaults to ENVI, but any GDAL-writable format will do.
     -e File extension for raster files. Defaults to .dat for ENVI files.

## Batch

To run batches, open a command prompt in the run folder and invoke the command (from the scripts folder),

    ./run.py config.csv
    
where `config.csv` is the configuration file, a CSV containing the following fields, in order:

Field Name | Description
---------- | -----------
data_file | A raster file containing spectra. This is any GDAL-readable raster. If the raster has wavelengths embedded in the band metadata or description, these will be loaded as a band map. If they are not present, a separate band map is required. This and roi_file are mutually exclusive.
roi_file | An ENVI ROI file. A band map is required with this format. This and data_file are mutually exclusive.
band_map | A CSV file containing a mapping between the wavelength and band number. If this is given, it will override the band map contained in the raster file.
bm_header | This value indicates whether the band map file has a header that must be skipped. If 't' is given, the header is skipped, otherwise not. If a band map file is given, this is a required field.
bm_wl_col | An integer indicating the column where the wavelength is stored. The first column is zero. If a band map file is given, this is a required field.
bm_idx_col | An integer indicating the column where the band index is stored. Band indices start at 1, which is the first band. The first column is zero. If a band map file is given, this is a required field.
output_template | This is the template for output filenames. If the path has a directory part, it will be created. The output type and extension will be appended to the template to create a full filename. For example, the template "output/result" will result in the filename "output/result_ch.dat" for the convex hull intersection file and the output folder will be created if it does not exist.
low_wl | The lower bound of the range of wavelengths to process. If given, the first wavelength greater than or equal to this one will be used. If empty, the entire range is used. If this is given, high_wl must also be given.
high_wl | The upper bound of the range of wavelengths to process. If given, the last wavelength less than or equal to this one will be used. If empty, the entire range is used. If this is given, low_wl must also be given.
population | If 'f' then sample statistics (using n-1) are calculated, other wise population stats (using n) are computed.
driver | The output driver -- anything that can be produced by GDAL. "GTiff" and "ENVI" are the two most likely choices.
extension | The file extension. The driver will not choose this automatically. ENVI files generally use "" or ".dat", GTiff files use ".tif" 

# Outputs

The program outputs a series of raster files and one CSV file. 

The rasters represent:

File | Description
---- | -----------
[template]_ss.[ext] | The original intensities as read from the source file.
[template]_ch.[ext] | The elevation of the convex hull at the given wavelength.
[template]_cr.[ext] | The continuum removal, where `cr = ss / ch`.
[template]_crm.[ext] | The mirrored `cr` value, where `crm = 1 - cr`
[template]_crn.[ext] | The `cr` values normalized to the maximum `cr` value.
[template]_crnm.[ext] | The mirrored `crn` value, where `crnm = 1 - crn`.
[template]_hull.[ext] | Characteristics of the hull: total area, left area, right area, symmetry.
[template]_maxima.[ext] | A binary raster: 1 if there were >1 equal maxima in the raster pixel, 0 otherwise.

The CSV file contains statistics aggregated over the rasters:

Name | Description
----- | -----------
hull_area | Aggregate stats for the area of the convex hull over all output pixels.
hull_left_area | Stats for the side of the hull to the left of the maximum.
hull_right_area | Stats for the side of the hull to the right of the maximum.
hull_symmetry | Stats for the ratio between the areas of the left and right sides of the hull.
max_crm | Stats for the maximum `crm` value.


