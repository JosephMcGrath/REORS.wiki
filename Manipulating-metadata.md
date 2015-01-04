#Manipulating metadata
In this context, metadata refers to any property of the image that isn't the values stored. Specifically, Raster* objects contain the following fields:

* Class: Which type of Raster* object is it?
* Dimensions: The number of rows, columns, cells and layers in the object.
* Resolution: The size of the cells of the raster (in the units of the projection it uses).
* Extent: The position of the lower left and upper right corners of the raster.
* coord. Ref: The coordinate reference system, using the PROJ.4 system.
* Data source: If there is data attached to the raster, where it is stored on disk or "in memory".

If one of these isn't supplied, then a default value is used.

##Coordinate reference system:
R handles coordinate reference systems (CRS) using the proj4 system (handled using strings describing the projections with strings – hence it sometimes being referred to as proj4string ).

    #CRS values can be accessed using crs.
    crs(x)
    #This can be directly set using the same function
    crs(x) <- [new CRS here]
    
It is generally an extremely bad idea, as this doesn't reproject the raster and it would be extremely easy to get things wrong. To reproject raster files use:

    projectRaster(from = x, [raster object to take the CRS from, or PROJ.4 string])
    
##Extent
When defining a Raster* object, either the min/max values for x and y can be defined, or an extent object can be defined. To get the extent of an existing Raster* object:

    extent(x)

Add notes on:
-Crop
-Mask(?)

##Data source
-tempfile()
-RasterShell