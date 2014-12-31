# R for remote sensing/Earth observation
A few good places to start (either with R or using it for RS/EO):
* [Owen's R guide](http://cran.r-project.org/doc/contrib/Owen-TheRGuide.pdf) - A good introduction to R, works up from the basics. Many of the later chapters aren't as relevant to this type of work however.
* [aRrgh](http://tim-smith.us/arrgh/) - Quite informal. Highlights some of the issues of R, especially from the point of view of coming from other programming languages.
* [The documentation included in the raster package.](http://cran.r-project.org/web/packages/raster/vignettes/Raster.pdf) These can also be accessed from R using "??raster", or by the link provided. Other guides included with the package are extremely useful too.

From the point of view of R, the "raster" package offers most of the features necessary to build most of the functionality associated with conventional RS/EO packages - but leaves individual implementations to the user. As far as I'm aware, the raster package uses GDAL to process files (or at least the R interface for GDAL - the rgdal package).

#Working with data within R
The raster package has three main classes to hold data in (collectively referred to as raster*):
* RasterLayer – This is a single layer of a file, loaded using the raster() function. If pointed at a file with multiple layers, it will take the first by default (can be changed with band = 2 ect when defining it).
* RasterBrick – A multi-layered raster file, all layers come from a single file, and must have the same metadata (resolution ect).
* RasterStack – Similar to RasterBrick, but the files can be drawn from different sources, loaded into the R with stack(). This equates to several RasterLayer objects grouped together as a single object – importantly this type can only exist in memory and are generally not returned unless specified (RasterBricks being the default here).

Information on each of these functions can be found in each of their help files. It is important to note that no data is loaded into memory when an object is defined (beyond the metadata), various functions in the raster package allow direct interaction with the data.

##values()
The values function allows data to be pulled directly from, or written to a raster file. For example:

    #Create an empty raster file with 100 collumns and rows.
    r <- raster(ncol = 100, nrow = 100)
    #Assign random values to the generated raster
    values(r) <- sample(1:10000, 10000, TRUE)
    plot(r)
    #Can also subset to get specific cells, or a range of cells.
    values(r)[1000]
    #Definition of values can use a subset too.
    values(r)[99:101] <- NA
    values(r)[98:102]

This method has the major disadvantage of requiring the entire file to be loaded into memory - impractical for larger files (even if your computer is powerfull enough [limits do exist in R](https://stat.ethz.ch/R-manual/R-devel/library/base/html/Memory-limits.html)). None of the scripts in the REORS package use this method.  
For smaller files this is possible, having the distinct advantage of being able to throw most R analytical libraries at a problem (alongside speed increases).

##calc() function
The simplest way to work with data that doesn't load everything into memory is the calc function. This has many similarities to R's apply function. It takes a Raster* object and a function, working through the image, applying the function to each pixel.  
The main advantage of this method is it's simplicity, though everything is wrapped in a function, there are some issues raching out to affect global variables.  
A similar function is overlay, but works with several Raster* objects that overlap.

##getValues() function
A more complex method to work with data in a memory-friendly way is to divide the data into blocks using the blockSize command, followed by looping a set of operations over each block. Preliminary testing indicates this method is faster, but this has not been fully tested.  
The implimentation can be read up on [here](http://cran.r-project.org/web/packages/raster/vignettes/functions.pdf). This methodology requires that a file path to write to is given (tempfile can be used as a placeholder in most cases).
