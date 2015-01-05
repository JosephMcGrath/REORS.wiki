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
This is the location where files are stored during processing. If the returned files are small, then it is possible for them to be stored in memory, without being saved to disk.

Most functions in the raster package, and all in REORS take a file name as an input, defaulting to a temporary file name if none is provided by name. The raster package has it's own system for dealing with and deleting temporary files (found under the "rasterTmpFile " help file); REORS uses the base R function tempfile to create raster files that are deleted at the end of each session.

Additionally, the raster package allows files to be stored in different formats. At time of writing, REORS defaults to GeoTiff, though that may change at a later date. To specify the format when writing a file, use one of the following (taken from the writeFormats help page):

| Name                          | Extension | Code     | Notes                |
|-------------------------------|-----------|----------|----------------------|
| GeoTiff                       | .tif      | "GTiff"  | requires rgdal       |
| ERDAS Imagine                 | .img      | "HFA"    |                      |
| ENVI .hdr Labelled            | .envi     | "ENVI"   |                      |
| SAGA GIS                      | .sdat     | "SAGA"   | No multiband support |
| ESRI Ascii                    | .asc      | "ascii"  | No multiband support |
| Native' raster package format | .grd      | "raster" |                      |
| IDRISI                        | .rst      | "IDRISI" | No multiband support |
| netCDF                        |           | "CDF"    | requires ncdf        |
| ESRI .hdr Labelled            | .bil      | "EHdr"   |                      |

As the raster package pulls directly from GDAL, additional data types are capable of being imported (including a range of common image file types, such as JPEG), though export functionality seems to be more limited for these file types.

The data type may also be set using one of the following strings (taken directly from the raster dataType help page):
* "LOG1S" (TRUE/FALSE)
* "INT1S" 1 bit signed integers (-127 to 127)
* "INT1U" 1 bit unsigned integers (0 to 255)
* "INT2S" 2 bit signed integers (-32,767 to 32,767)
* "INT2U" 2 bit unsigned integers (0 to 65,534)
* "INT4S" 4 bit signed integers (-2,147,483,647 to 2,147,483,647)
* "INT4U" 4 bit unsigned integers (0 to 4,294,967,296)
* "FLT4S" 4 bit float (-3.4e+38 to 3.4e+38)
* "FLT8S" 8 bit float (-1.7e+308 to 1.7e+308)

These can be written dynamically using sprintf, allowing some degree of automation.

As with CRS, it is generally a bad idea to change the data type R is using for an existing file, this is a property that should be set during definition. One note is that the data type must be compatable with the data present in the file, e.g. a file with decimal values cannot be written as an integer without first rounding them to whole numbers. Unless told specifically to do something else, R with default to 8 bit floats - with the correspondingly large file sizes.

A function added with the REORS package is RasterShell, this allows for a copy of all of the metadata from a raster object to be copied, without taking any of the data. Additionally, the number of layers can be set. This function is mainly useful when a new set of values are going to be defined (e.g. during classification).