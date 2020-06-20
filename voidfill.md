# voidfill

This is a program that fills void pixels in rasters using one of a number of methods, including min, max, mean or median. In the near future, this will include an IDW or perhaps spline method.

`voidfill`'s real motivation is that it uses a strategy akin to [alpha shapes](https://doc.cgal.org/latest/Alpha_shapes_2/index.html) to create a configurable boundary around the region of valid pixels, based on the radius of a hypothetical "disk":

## Operation

Any region of null or invalid pixels that contacts the edges of the raster is marked for removal from consideration from the void filling operation (only pixels in the interior of the valid pixel region are of interest). However these regions may reach deep into the region of interest. It may be desirable to exclude some of the marked areas in the interior.

The disk is passed over each pixel in the marked region. If any valid or unmarked pixel appears within the disk, it is ignored. Otherwise, the entire area covered by the disk is marked as part of the exterior of a "concave hull." If the disk has a large enough radius, it cannot penetrate into narrow regions of the edge-connected null-pixel region.

This process is performed using rasters, rather than geometries, which is space- but not time-efficient, as every pixel is visited about πr<sup>2</sup> times, where r is the radius of the disk, in pixels. This inefficiency is mitigated somewhat by performing the operation in parallel.

Finally, all the pixels outside of the exterior of the hull (i.e., the region of interest) are marked as valid and those in the exterior marked as invalid.

This is perhaps best illustrated graphically. The first image is a LiDAR-derived terrain model containing many voids due to the low point density.

<a href="/rskelly/geotools/blob/master/wiki/img/voidfill_unfilled.jpg" title="Enlarge"><img src="/rskelly/geotools/blob/master/wiki/img/voidfill_unfilled.jpg" alt="DTM With Voids" width="400" /></a>

The next image shows the mask generated for a disk with 100m radius. This mask has been generated without voids to show the "concave hull" shape.

<a href="/rskelly/geotools/blob/master/wiki/img/voidfill_mask_100m_sample.jpg" title="Enlarge"><img src="/rskelly/geotools/blob/master/wiki/img/voidfill_mask_100m_sample.jpg" alt="Sample Mask" width="400" /></a>

This is the actual mask used at 100m. The purple pixels are voids and will be filled.

<a href="/rskelly/geotools/blob/master/wiki/img/voidfill_mask_100m.jpg" title="Enlarge"><img src="/rskelly/geotools/blob/master/wiki/img/voidfill_mask_100m.jpg" alt="Sample Mask" width="400" /></a>

After void filling, we're left with a raster like this. Notice that the interior regions are filled, but the filling only extends out to the edge of the mask. The "hole" in this output is an edge-connected region that was large enough to accommodate the disk, but the channel to it has been filled. Interior regions larger than a configurable threshold are ignored. 

<a href="/rskelly/geotools/blob/master/wiki/img/voidfill_filled_100m.jpg" title="Enlarge"><img src="/rskelly/geotools/blob/master/wiki/img/voidfill_filled_100m.jpg" alt="Sample Mask" width="400" /></a>

With a 500m radius, we get the result below.

<a href="/rskelly/geotools/blob/master/wiki/img/voidfill_mask_500m.jpg" title="Enlarge"><img src="/rskelly/geotools/blob/master/wiki/img/voidfill_mask_500m.jpg" alt="Sample Mask" width="400" /></a>

<a href="/rskelly/geotools/blob/master/wiki/img/voidfill_filled_500m.jpg" title="Enlarge"><img src="/rskelly/geotools/blob/master/wiki/img/voidfill_filled_500m.jpg" alt="Sample Mask" width="400" /></a>


