# Creating Reflectance Regression Coefficients

The **refl_regress.py** script is a multi-step process for producing regression coefficients and plots from input data.

There are three main steps:

1) Sample the apparent reflectance raster using a spreadsheet containing sample points, and compute the mean values per band.
2) Perform the regression.
3) Transform the raster using the generated coefficients.

There is an optional intermediate step which allows the plotting of input values.

Each invocation of the script includes a parameter which tells it which step of the process to execute. For example, 

`python refl_regress.py plot ./raster_samples.csv ./asd_data.csv`

will display a scatter plot of the raster samples and ASD readings.

# Step 1: `sample`

The `sample` step reads the band values for each sample point and produces an average reflectance value at each point. The mean for dark targets is labelled `mean_dark` and for light targets, `mean_light`.

Run the script: `python refl_regress.py sample <raster file> <sample point file> <sample value file>`

`<raster file>` is the radiance raster image; `<sample point file>` is the `csv` file containing sample points; and `<sample value file>` will be a `csv` file containing the sampled value for each band at each coordinate, plus two new rows for the light and dark mean values.

# Step 2: `regress`

This step performs the regression using the sample means and ASD data and outputs a file containing the regression coefficients.

Run the script: `python refl_regress.py regress <sample value file> <asd file> <coefficients file>`

`<sample value file>` is the output created in the `sample` step. `<asd file>` is the convolved ASD data. `<coefficients file>` is a new file containing the linear regression coefficients per band.

# Step 3: `transform`

This step applies the coefficients created in step 2 to the raster, to produce a new raster.

Run the script: `python refl_regress.py transform <raster file> <transformed raster file> <coefficients file>`

`<raster file>` is the radiance raster. `<transformed raster file>` is the transformed raster, the output. `<coefficients file>` is the file generated in step 2.
