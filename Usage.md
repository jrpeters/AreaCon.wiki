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
###Parameter Definitions<a name = "Definitions"></a>



  