#Notes on writing functions
There are a number of ways to usefully write functions using the raster package. While they all generally work - the calculation speed can vary widely; in some cases, calculations can be so slow that they may as well not function at all.

The notes made here are fairly subjective personal notes, for more a comprehensive overview see the [raster library's own notes on writing functions](http://cran.r-project.org/web/packages/raster/vignettes/functions.pdf).

In approximate ascending order of calculation time:

##for loop over blocks
Similar to matrix algebra above, but rather than working on the matrix as a whole, a for loop is used (on the rows or columns). Seems to be faster than using the apply function.

It is quite simple to write code using this method, being able to both define functions on a per row/per column basis and modify variables between blocks.

##Matrix algebra on data blocks
The fastest method to work with raster data (to my knowledge - better methods may exist). This appears to take advantage of R's specialisation for working with vector and matrix data.

    blocks <- blockSize(rasterOut)
    rasterOut <- writeStart(rasterOut, filename = tempfile())
    
Where rasterIn and rasterOut are pre-defined Raster* objects.
The blockSize function divides the Raster* object into subdivisions that can be loaded into memory. I'm not entirely sure on how the chunk sizes is decided, but have had no problems with it so far.
    
    for(i in 1:blocks$n{
      tempValues <- getValues(
       rasterIn,
       row = blocks$row[i],
       nrow = blocks$nrow[i]
      )
      
If the data has a single layer, then it is returned as a vector, otherwise it will be a matrix with a column for each layer. getValues can be forced to return a matrix if needed.
The step to process the data currently in memory would go here. For example, if we had a 4 layer raster we wanted to a the vector 1, 2, 3, 4 to, the following method would work.

    tempValues <- t(t(tempValues) + c(1,2,3,4))
    
The transposes allow a simple matrix to be added to the data. As far as I'm aware, R is capable of transposing a large matrix with little added calculation time.
      
      rasterOut <- writeValues(
       x = rasterOut,
       v = tempValues,
       start = blocks$row[i]
      )
    }
    
    rasterOut <- writeStop(rasterOut)
    
The values are then applied to the file, note how throughout the process, whenever a row number is requested, it takes the numbers from the blocks defined at the top.

##calc function
This method is by far the easiest to work with, taking in a Raster* object and a function to apply to it (along with any number of parameters to use when writing the raster). 

To replicate the effect of the entire code listed above, we could use:

    rasterOut <- calc(
     x = rasterIn,
     fun = function(x) x + c(1, 2, 3, 4)
    )
    
When using a particular set of bands, the easiest way is to select them as sub-sets:
     
     function(x) x[2] / x[1]

One disadvantage of using this method is that, as everything is wrapped in a function, it is difficult to "reach out" and modify global variables (very useful when calculating summary statistics, such as mean).

##Apply on data blocks
This method is set up in a similar method to the matrix algebra one above, setting up blocks and iterating over them. To process the data an apply function is called on it. Functions may be defined in a similar way to with the calc command, having similar advantages and disadvantages (along with similar calculation times).

##Per pixel/row ect
This method is the least efficient, having the downsides of the more complex implementation of working with blocks of data along with what appears to be the worst speed. While this may be useful in some fringe case, I am not aware of them.

##Calculation time comparison
To get a quantitative measure of calculation times, the different methodologies were tested for speed using a subset of a Landsat 8 scene. The dark object subtraction function was run on each with the following results:

| Method                   | Mean calculation time (seconds) |
|--------------------------|---------------------------------|
| Blocks - Matrix          | 30.5                            |
| Blocks - for loop (rows) | 39.8                            |
| calc                     | 75.8                            |
| Blocks - apply (rows)    | 76.7                            |

These results are by no means definitive, but are a good place to start, working by columns may be faster than by rows.
