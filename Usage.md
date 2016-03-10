##Usage

This page provides detailed information about key operations and objects in AreaCon.

###Polygons
####Creating Polygons<a name="CreatingPolygons"></a>
Polygons are the most basic object involved in partitioning operations, since a partition (at least, in this context), is essentially a collection of polygons. In its current form, AreaCon can only store polygons that are _simple_, that is, polygons that consist of a single shape with non-intersecting edges (this is all that is necessary to perform the operations that AreaCon is designed for). Simple polygons are created and stored using the `Poly` class, which primarily serves as a container for storing the list of vertices which make up the polygon. Individual vertices are stored using the `Point` class, and the vertex list is stored as a `std::vector`. 

**IMPORTANT:** The vertices making up the polygon must appear in **counterclockwise** order in the vector `Polygon::Vertices`, and no vertex can be repeated. For example, if we wanted to create a polygon object called "mypoly" whose corners are (0,0), (0,1), (1,1), and (1,0), we would use `Poly mypoly({Point(0,0), Point(1,0), Point(1,1), Point(0,1)})`. Note that the default constructor for `poly` produces an empty vertex list.

Upon construction of a polygon, AreaCon automatically runs a few basic checks to ensure dimensional consistency; however, it does not explicitly run a check to verify that edges are non-intersecting. Attempting to use non-simple polygons will result in undefined behavior.

####Creating A Polygon for Partitioning<a name="PolyPartition"></a>

Polygons that are to be used for partitioning have the additional requirement that they must be _convex_ (this is an algorithmic requirement). Once again, as of right now, AreaCon does not automatically run checks to ensure that the regions that are being fed into the partitioning algorithm are convex (possibly an addition for the next version). Initializing a partitioning object with a non-convex region will result in undefined behavior.

**How do I tell if a polygon is convex?**: There are a number of ways to test if a polygon is convex, but in the vast majority of cases it is easy to tell if a polygon is convex by graphical inspection. Graphically, a polygon is convex if any two points inside the polygon can be connected by a line that lies entirely inside the polygon. See below:

A more quantitative (but slightly more tedious) check is to see if all of the interior angles are less than 180 degrees. 




  