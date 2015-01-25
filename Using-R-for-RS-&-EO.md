As R behaives somewhat differently to most software packages used for Earth observation and remote sensing, a brief overview is in order.
#Advantages of R for remote sensing and Earth observation:
* Free - as R (along with the raster package and anything built on it) is open-source and freely available under the GPL lisence, there are no software costs associated with it.
* Adaptable - The framework of the raster package (and if necessary, other packages) allows a large range of functions to be implemented.
* Vector compatibility - packages like maptools provide compatibility with the shapefiles, both for loading and processing.
* Existing tools & language - R has a number of tools to interact with files, for example list.files - these can easily be used to create batch operations and complex work flows.

#Disadvantages of R for remote sensing and Earth observation:
* Limited visualisation tools - R is capable of plotting raster files, along with some interactivity - such as plotting by a certain extent. Other programs [QGIS](http://www.qgis.org/en/site) being a major free option here.
* Calculation time - From experience, the processing times in R are longer than in commercial software. This is particularly the case when compared to programs with a preview command, such as ERDAS Imagine's spatial model builder.
* User developed functions - This is something of a double edged sword, a great variety of tools exist for many purposes. Unfortunately there are few standards enforced for testing and documentation.

#Overall notes:
R shines when it comes to complex or novel methodologies for processing data. Additionally it is quite rapid to take algorithms from the literature to a working function - especially if suitable precautions are taken (such as using a smaller data set to test with). Use of the scripting language of R also allows sophisticated automation processes.
