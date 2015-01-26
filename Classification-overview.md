While it is possible to take any set of data and run it through a classification algorithm on it, a more considered approach is advised. To go from raw data to a classified layer, the steps used here are:

1. Preprocessing and calculation of derivatives.
1. Select relevant features.
1. Set initial parameters for the algorithm.
1. The classification algorithm itself.
1. Accuracy assessment.

#Preprocessing and calculation of derivatives
This includes every step from raw data through to the final set of inputs. For spectral data, this could include atmospheric corrections, band ratios, time series ect. Other possibilities include calculating geomorpic indices
 from elevation data and extracting texture data.

#Select relevant features
As more and more methods are devised over time and image resolution and size gets larger and larger - it becomes increasingly impractical to include all possible layers and
 derivatives into a classification.

Indeed, some layers may have a negative influence on the classification process. This combination of factors is sometimes called
 the [curse of dimensionality](http://en.wikipedia.org/wiki/Curse_of_dimensionality).

To overcome this problem, there are a number of possible methods to select the inputs that provide (or are predicted to provide) the best classification of the inputs.

Currently REORS contains no quantitative method to select features (SpectralProfiler could be used to visually compare them). Some potential options for the future include various separability measures, e.g. bhattacharyya distance or J-M distance.

#Set initial parameters for the algorithm
While some algorithms do not require initial parameters to be set (e.g. most unsupervised classification algorithms), many also allow for them to be manually set, e.g. initial cluster centres for k-means.
Especially with centroid-based algorithms, where initial positions dictate the end result, some thought is best directed to initial parameters. REORS has a specific CentInit function to help here.
The options offered by this algorithm are:

**Random:**  
The simplest method presented here, points are distributed randomly within feature-space. This is the "classical" initialisation method generally listed in most descriptions of the algorithm.
Advantages:
* Makes no assumptions based on the data.
* Requires no knowledge of the data.

Disadvantage:
* No control on the initial distribution.
* Inconsistent, the end result will vary from run to run. In situations where a definitive end result is needed this can be a major issue.
* Very rapid to calculate.

**Distributed random:**  
Similar to the previous method, but the distribution is weighted based on the density of the provided data. Takes somewhat longer to calculate, though is less likely to start at empty spots in feature space.

Advantages:
* Based on distribution of input data.

Disadvantages:
* Similar to fully random, but slightly less so.

**Linear distribution:**  
Each initial centre lies on the line between the minimum and maximum points in each data set. Provides a more consistent result at the cost of flexibility.

Advantages:
* Consistent, gives the same result each time it is run.
* Roughly even cover of feature-space.

Disadvantages:
* Assumes linear distribution of data. Can miss clusters off this line.
* Does not take data density into account.
* Same every time - is capable of missing data points.

**Linear distribution based on principal components:**  
(Currently not implemented, but planned).  
Similar in theory to the normal linear distribution, but distributed across the first principal component, meaning cluster lie along the axis of highest variation.

Advantage:
* Does not assume data is distributed along the minimum/maximum line.
* Similar advantages to linear distribution.

Disadvantages:
* Significant increase in calculation time.
* Still assumes data is linearly distributed, still does not take data density into account.

**Centres based on spectral profiles:**  
This option isn't part of the CentInit function, but used the SpectralProfiler function to summarise the properties of different areas of the image - specified either in the plot
 window or using shape files.

Advantages:
* More likely that centroids relate to data.
* Can be manually tailored to the users need.

Disadvantages:
* More time intensive than the others explored here.
* Relies on the competence of the user to select suitable areas.

#The classification algorithm itself
This is the main engine of the classification process - the part that's generally thought of when the term "classification" is used. There are many different algorithms available and many different
 variations on each of these. REORS currently focuses on centroid-based classification methods.

#Accuracy assessment
A classified image is of comparatively little use if it cannot be shown that the classes have some relevance to the desired property.
REORS has a tool to calculate crisp confusion matrices (CMat) - this is currently somewhat out of date and needs reworking. In addition the function calculates accuracy and kappa values.
A number of other accuracy measures are also planned, but not fully implemented. Additionally, the function requires a rasterised reference layer, may add option for point reference layer ect.

One feature of the CMat function that needs some clarification is the reorganisation option. This is designed for unsupervised classifications where there is no actual link between input classes and
 reference classes. The algorithm attempts to reorganise the input classes to give the best fit to reference layer.

In terms of features to add, special not to spatial measures of accuracy.