This page provides detailed information about key operations and objects in AreaCon.

##Polygons<a name="Polygons"></a>
###Creating Polygons<a name="CreatingPolygons"></a>
Polygons are the most basic object involved in partitioning operations, since a partition (at least, in this context), is essentially a collection of polygons. In its current form, AreaCon can only store polygons that are _simple_, that is, polygons that consist of a single shape with non-intersecting edges (this is all that is necessary to perform the operations that AreaCon is designed for). Simple polygons are created and stored using the `Poly` class, which primarily serves as a container for storing the list of vertices which make up the polygon. Individual vertices are stored using the `Point` class, and the vertex list is stored as a `std::vector`. 

**IMPORTANT:** The vertices making up the polygon must appear in **counterclockwise** order in the vector `Polygon::Vertices`, and no vertex can be repeated. For example, if we wanted to create a polygon object called "mypoly" whose corners are (0,0), (0,1), (1,1), and (1,0), we would use `Poly mypoly({Point(0,0), Point(1,0), Point(1,1), Point(0,1)})`. Note that the default constructor for `poly` produces an empty vertex list.

Upon construction of a polygon, AreaCon automatically runs a few basic checks to ensure dimensional consistency; however, it does not explicitly run a check to verify that edges are non-intersecting. Attempting to use non-simple polygons will result in undefined behavior.

###Creating A Polygon for Partitioning<a name="PolyPartition"></a>

Polygons that are to be used for partitioning have the additional requirement that they must be _convex_ (this is an algorithmic requirement). Once again, as of right now, AreaCon does not automatically run checks to ensure that the regions that are being fed into the partitioning algorithm are convex (possibly an addition for the next version). Initializing a partitioning object with a non-convex region will result in undefined behavior.

**How do I tell if a polygon is convex?**: There are a number of ways to test if a polygon is convex, but in the vast majority of cases it is easy to tell if a polygon is convex by graphical inspection. Graphically, a polygon is convex if any two points inside the polygon can be connected by a line that lies entirely inside the polygon. See below:

A more quantitative (but slightly more tedious) check is to see if all of the interior angles are less than 180 degrees. 

##Density Functions<a name="Density"></a>

The other major driving force in a generic area-constrained partitioning problem is the underlying prior probability density function (sometimes just called a "prior"). Indeed, the entire reason for constructing an area-constrained partition of a polygonal space is so that each individual region has a pre-specified weighted area, and the prior is what determines how this area is calculated. As such, it is crucial that users of AreaCon understand precisely how the software represents and handles priors to ensure that the results produced by the software are consistent with the underlying environment.

###Discretizing Density Functions <a name="Discretizing_Density"></a>

Although AreaCon performs geometric manipulations of polygons in continuous space, it requires a discrete representation of the underlying prior in order to perform integration and other operations required by the partitioning algorithm. Therefore, the software implicitly assumes that there is a uniform grid that covers the polygonal region of interest, and that the value of some continuous prior evaluated at each grid point is available. AreaCon stores the list of values as a representation of the continuous function. 

To create a discrete density that can be used by AreaCon, users should do the following. First, decide on the number of horizontal and vertical grid points that should be used. These parameters are referred to as _Nx_ and _Ny_, respectively. Second, draw a tight bounding box around the region of interest whose sides are aligned with the horizontal and vertical axis. Therefore, points on the region boundary should be touching the bounding box, but no points should lie outside. Then, place _Nx x Ny_ grid points uniformly throughout the bounding box such that the first and last row/column of points lie on the boundary of the box. As such, the horizontal spacing between successive grid points should be _dx = (max{x}-min{x})/(Nx-1)_ and the vertical spacing between successive points should be _dx = (max{x}-min{x})/(Nx-1)_. Next, assign values to each grid point. Points that lie outside of the region of interest will not affect the calculation, but they need to be assigned a value anyway.

**IMPORTANT**: AreaCon will treat the value assigned to each grid point as if it were the value of a continuous probability density function evaluated at the particular point in question. Therefore, **do not** multiply density values by the grid spacing (_dx x dy_). In other words, do not create a probability mass function that is analogous to the continuous function. Rather, simply evaluate the continuous function at the grid points.

**Note:** The function that is evaluated at each of the grid points need not be a "true" probability density function since it need not be normalized (AreaCon will do this automatically).

Once the density grid is created and values are assigned, all that remains is to create a vectorized version of the density. To do so, simply create a `std::vector<double>` of size _Nx*Ny_ (called, for instance, `Example`) and store the density grid as follows: Assign indices ranging _0_ to _Nx-1_ to the grid columns, starting from the left side and working right, and assign indices ranging from _0_ to _Ny-1_ to the grid rows, starting from the bottom and working up. Then, store the value associated with the _(i,j)_th grid point in `Example[i*Ny+j]`.

###Graphical Example<a name = "Example"></a>  
<p align = "center">[[https://github.com/jrpeters/AreaCon/blob/gh-pages/images/Density_Example.jpg]]</p>

##Algorithmic Parameters<a name= "Parameters"></a>
AreaCon computes partitions over a continuous space by discretizing the space and subsequently simulating solution curves to a continuous-time differential equation. As such, the behavior of AreaCon is somewhat sensitive to the algorithmic parameters that are chosen. The purpose of this section is to give some guidance as to how to choose appropriate parameters for your problem. 
###Parameter Descriptions<a name = "Descriptions"></a>

####`Parameters::centers_step`

The area-constrained partitioning algorithm used by AreaCon iterates between two "modes:" 1) adjust centers, and 2) adjust weights (see [Theory](https://github.com/jrpeters/AreaCon/wiki/Theory/)). During the "adjust centers" mode, the algorithm looks at the current configuration, and moves the center (generator) of each region toward the centroid. The parameter `Parameters::centers_step` determines the percentage along the straight-line path between the current center location and the centroid that the current center should be moved. For example, if centers_step is 0.5, on each iteration of the "adjust centers" mode, the center will be moved to the mid-point between the current center location and the centroid.

####`Parameters::weights_step`

As mentioned, the partitioning algorithm iterates between two "modes": 1) adjust centers, and 2) adjust weights (see [Theory](https://github.com/jrpeters/AreaCon/wiki/Theory/)). During each iteration of the "adjust weights" mode, the new weights are chosen by approximating the (convergent) solution curve of a continuous-time ODE, and subsequently defining the new-weights to be the limiting configuration. To approximate solutions to the ODE, the algorithm uses a simple forward Euler method (see [references](https://github.com/jrpeters/AreaCon/wiki/References#Numerical)). The parameter `Parameters::weights_step` is the (uniform) step-size of the forward Euler method used.

####`Parameters::line_int_step`

AreaCon uses a simple trapezoidal rule in order to calculate line integrals. The parameter `Parameters::line_int_step` represents the normalized spacing used for the trapezoidal rule. For example, if calculating the integral along some line segment and line_int_step=0.1, then 10 uniformly-spaced points will be used for the trapezoidal rule. 

####`Parameters::volume_tolerance`

Each time AreaCon enters the "adjust weights" mode, the solution curve to a continuous-time ODE is simulated, and the new-weights are chosen according to the limiting behavior of the curve. Theoretically, the solution curve will converge to some fixed, limiting configuration, and, if the weights are chosen to exactly match this limiting configuration, then each region of the resulting partition will have the correct area. However, it will take infinite time to reach the limiting configuration, so it is necessary to approximate. The parameter `Parameters::volume_tolerance`, loosely speaking, determines when the weights are "close enough" to the ideal weights, at which point the algorithm enters the "adjust centers" mode. Smaller values indicate smaller acceptable error.

####`Parameters::convergence_criterion`

Each time AreaCon enters the "adjust centers" mode, the centroid of each region in the current configuration is calculated, and is compared to the location of the current center. If the centroid is "close enough" to the current configuration, then the partitioning operation terminates. The parameter `Parameters::convergence_criterion` determines the definition of "close enough". Smaller values indicate smaller acceptable error.
  
####`Parameters::max_iterations_volume`

Convergence during the "adjust weights" mode can be slow at times, in which case it is usually beneficial to run an iteration of the "adjust centers" mode, and then try to adjust weights again to see if convergence speed increases. The parameter `Parameters::max_iterations_volume` indicates the maximum number of Euler steps that can be taken during each iteration of the "adjust weights" mode before switching to the "adjust centers" mode.

####`Parameters::max_iterations_center`

The parameter `Parameters::max_iterations_center` specifies the maximum number of "adjust center" steps that can be taken before the partitioning algorithm is terminated.

####`Parameters::Volume_Lower_Bound`

Numerical issues can sometimes arise if, during the course of the iterative partitioning algorithm, the area of some region becomes too small. Therefore, the parameter `Parameters::Volume_Lower_Bound` specifies a lower bound to be enforced on the area of each region. The user is not allowed to specify a desired area that is smaller than this bound.

####`Parameters::Robustness_Constant`

There are many instances in which it is necessary to determine if entities in 2D space, e.g., two points, are numerically equal. Loosely speaking, the parameter `Parameters::Robustness_Constant` determines how close to each other two entities need to be in order for them to be considered equal by the numerical algorithm.

####`Density::Nx`, `Density::Ny`

These parameters specify the number of columns and rows, respectively, of grid points used for the discrete representation of the prior density. For example, if `Density::Nx = 50, Density::Ny = 100` AreaCon assumes that the density is represented via a uniform grid with 50 columns and 100 rows of points (see [Density](#Density)).

###Choosing Appropriate Parameters

The process of choosing appropriate parameter values is somewhat delicate, and is heavily influenced by a number of factors, including the characteristics of the particular problem or class of problems of interest, the desired degree of accuracy, and speed requirements. AreaCon has been defined with default parameter values that (at least in the author's experience) produce reasonable solutions in reasonable time for a number of common partitioning problems. However, it is impossible to define a set of universally appropriate values, so it is important that users take a moment to consider the affects of parameters on their particular problem. The list here is provided to give a bit of guidance to this process.

####Scenario 1: The prior density function is highly concentrated in a few small regions, or is is highly spatially variant (has large spatial derivatives)

**Recommendation:** Choose `Density::Ny, Density::Ny` large, and choose `Parameters::weights_step, Parameters::line_int_step` small. If speed is not a primary concern, it may also help to choose a large `Parameters::max_iterations_volume`

####Scenario 2: A high degree of accuracy is required for the final configuration.

**Recommendation:** Choose `Density::Ny, Density::Ny` large, choose `Parameters::volume_tolerance` and `Parameters::convergence_criterion` small, and choose all step-sizes (with the exception of `Parameters::centers_step`, which won't affect accuracy) small. Choosing large values for `Parameters::max_iterations_volume, Parameters::max_iterations_centers` may also be necessary for high precision/accuracy.

####Scenario 3: The calculation needs to be very fast.

**Recommendation:** Choose `Density::Ny, Density::Ny` small, choose `Parameters::volume_tolerance` and `Parameters::convergence_criterion` as large as possible, choose all step-sizes (with the exception of `Parameters::centers_step`, which won't affect accuracy) reasonably large (although one needs to be careful to retain numerical stability), and choosing a small value for `Parameters::max_iterations_volume`.

    