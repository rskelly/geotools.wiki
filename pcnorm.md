# pcnorm

This is a simple command-line program that "normalizes" a classified point cloud. It does this by:

1) constructing a configurable grid to store the minimum point elevations within each cell;
2) determining the ground elevation under each point by the barycentric interpolation of the three nearest cells; and
3) subtracting the interpolated ground elevation from each point.

`pcnorm` represents a good tradeoff between reasonable accuracy and very high speed. The selection of grid cell size and classification accuracy will greatly impact the quality of the result.