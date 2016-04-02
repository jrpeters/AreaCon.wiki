##Partitioning Over a Uniform Density

Here is an example of how to partition a convex polygonal region over a uniform density. This example partitions a 5-sided polygon with vertices _(0,0),(10,0),(15,5), (10,10)_, and _(5,10)_ into _8_ regions, 4 of which with (normalized) area _0.05_, and _4_ with area _0.2_.

    //Include the AreaCon header and use namespace
    #include areacon.h
    using namespace AreaCon;

    //Main Program
    int main(void){

    //Create the polygon to be partitioned (vertices must be ordered in counter-clockwise order).
    std::vector<Point> vertices = {Point(0,0), Point(10,0), Point(15,5), Point(10,10), Point(5,10)};
    Poly Region(vertices);

    //Define the number of regions and the desired areas
    int NRegions = 8;
    std::vector<double> desired_area = {0.05, 0.05, 0.05, 0.05, 0.2, 0.2, 0.2, 0.2};


    //Create a uniform density grid (will be normalized automatically)
    int Nx = 100, Ny = 100;
    std::vector<double> values(10000,0.1);
    Density Prior(Region, Nx, Ny, values);

    //Create a partition object
    Partition Example_Partition(NRegions, Prior, desired_area);

    //Initialize the centers (generators) and weights (Here, we'll use default parameters).
    Example_Partition.InitializePartition();

    //Find Partition
    Example_Partition.CalculatePartition(false);
    }

The result is shown below:
<p align ="center"><img src = "https://github.com/jrpeters/AreaCon/blob/gh-pages/images/Example1.jpg" width = "50%"></img></p>

##Partitioning Over a Gaussian Mixture Density

In this example, we partition a rectangular region with vertices _(0,0), (20,0), (20,40),_ and _(0,40)_, subject to a prior density function that is a mixture of 3 Gaussians of means _(10,5)_, _(30,10)_, and _(15,35)_, respectively, and each with covariance matrix _2*I_, where _I_ is the identity matrix. We seek _10_ regions of equal area. 
Here, we also demonstrate how to write data to a file, and how to use non-default parameters. 

    //Include the AreaCon header and use namespace
    #include areacon.h
    #define PI 3.14159265
    using namespace AreaCon;
    

    //Main Program
    int main(void){
   
    //Select Parameters (Optional: May use default if desired)
    double line_int_step = 0.1, weights_step = 10, centers_step = 1,volume_tolerance = 0.0025; 
    double convergence_criterion =0.01, max_iterations_volume = 200, max_iterations_centers = 500;
    Parameters new_params(line_int_step, weights_step, centers_step, volume_tolerance, convergence_criterion, max_iterations_volume, max_iterations_centers);

    //Create the polygon to be partitioned (vertices must be ordered in counter-clockwise order) and get extrema.
    std::vector<Point> vertices = {Point(0,0), Point(20,0), Point(20,40), Point(0,40)};
    Poly Region(vertices);
    double minx, maxx, miny, maxy;
    Region.GetExtrema(minx, miny, maxx, maxy);

    //Create Density
    int Nx = 400, Ny = 400;
    double value1, value2, value3;
    double dx = (maxx-minx)/(Nx-1), dy = (maxy-miny)/(Ny-1), x,y;
    std::vector<double> values(Nx*Ny);
    for (int ii = 0;ii<Nx;ii++){
        x = minx+dx*ii;
        for (int jj = 0;jj<Ny;jj++){
            y = miny+dy*jj;
            value1 = (1.0/(8*PI))*exp(-0.5*((pow(x-10,2)/4)+ (pow(y-5,2)/4)));
            value2 = (1.0/(8*PI))*exp(-0.5*((pow(x-30,2)/4)+ (pow(y-10,2)/4)));
            value3 = (1.0/(8*PI))*exp(-0.5*((pow(x-15,2)/4)+ (pow(y-35,2)/4)));
            values[Ny*ii+jj] = value1+value2+value3;
        }
    }

    //Create Density Object and Write to File
    Density prior(Region, Nx, Ny, values);
    prior.WriteToFile("DENSITY_FILENAME");

    //Specify desired areas (will be normalized automatically)
    int NRegions = 10;
    std::vector<double> desired(NRegions,0.1);
    
    //Create Partition Object
    Partition Covering(NRegions, prior, desired, new_params);

    //Initialize Partition
    Covering.InitializePartition();
    
    //Calculate Partition and Write Result to File
    Covering.CalculatePartition(true, "PARTITION_FILENAME", "CENTERS_FILENAME");
    }

The resulting partition, plotted over the underlying density, is shown below:
<p align ="center"><img src = "https://github.com/jrpeters/AreaCon/blob/gh-pages/images/Example2.jpg" width = "50%"></img></p>

##Partitioning of a Non-Convex Region

This example shows how, in some circumstances, AreaCon **may** be able to calculate the partition of a non-convex region through clever construction of an appropriate density function. Since the partitioning region **must** be convex for AreaCon to work properly, the proper way to attempt partitioning of a non-convex region of interest is by using these steps:

1. Find the convex hull of the region of interest,
2. Create a density function over the entire convex hull, but constrain the support to be a subset of the non-convex region of interest,
3. Use AreaCon to partition the convex hull with respect to the previously defined density, and
4. Define the partition regions as the intersection of the regions produced by AreaCon with the non-convex region of interest. 

**CAUTION:** The user should be advised that AreaCon is not designed to handle non-convex regions, so the method described here may not produce a valid solution in the general case. That is, the resultant regions may have undesirable properties, e.g., individual regions may be disconnected, centers (generators) may not lie within the associated region, etc. However, this method may prove useful in select scenarios.

For this example, a non-convex region having vertices _(0,0),(5,5),(10,0),(10,10),_ and _(0,10)_ is partitioned into two equal area regions, subject to density that is a combination of a uniform density and a Gaussian density. The code is shown below.

    //Include the AreaCon header and use namespace
    #include areacon.h
    #define PI 3.14159265
    using namespace AreaCon;

    //Select Parameters (Optional: May use default if desired)
    int main(void){
    double line_int_step = 0.1, weights_step = 1, centers_step = 1,volume_tolerance = 0.0025;
    double convergence_criterion = 0.01, max_iterations_volume = 100, max_iterations_centers = 500;
    
    Parameters new_params(line_int_step, weights_step, centers_step, volume_tolerance, convergence_criterion, max_iterations_volume, max_iterations_centers);
    
    
    
    //Create Region of Interest and a boundary polygon
    std::vector<Point> vertices = {Point(0,0), Point(5,5), Point(10,0), Point(10,10), Point(0,10)};
    Poly Region(vertices);
    vertices = {Point(0,0), Point(10,0), Point(10,10), Point(0,10)};
    Poly Boundary(vertices);
    
    
    //Get Extrema
    double minx, maxx, miny, maxy;
    Boundary.GetExtrema(minx, miny, maxx, maxy);

    //Create Density over the boundary polygon. If a point lies outside of our polygon of interest, define the value of the prior to be zero Note that we can use Poly::pnpoly for this purpose.

    int Nx = 400, Ny = 400;
    double value1, value2 = 0.001;
    double dx = (maxx-minx)/(Nx-1), dy = (maxy-miny)/(Ny-1), x,y;
    std::vector<double> values(Nx*Ny);
    for (int ii = 0;ii<Nx;ii++){
        x = minx+dx*ii;
        for (int jj = 0;jj<Ny;jj++){
            y = miny+dy*jj;
            if (Region.pnpoly(Point(x,y))){
                value1 = (1.0/(1*PI))*exp(-0.5*((pow(x-3,2))+ (pow(y-5,2))));
            }else{
                value1 = 0;
            }
            values[Ny*ii+jj] = value1+value2;
        }
    }
        
    //Create Density object and Write to File
    Density prior(Boundary, Nx, Ny, values);
    prior.WriteToFile("DENSITY FILENAME");

    //Specify desired areas (will be normalized automatically)
    int NRegions = 2;
    std::vector<double> desired(NRegions,0.1);

    //Create Partition Object
    Partition Covering(NRegions, prior, desired, new_params);

    //Initialize Partition
    Covering.InitializePartition();

    //Calculate Partition and Write Result to File
    Covering.CalculatePartition(true, "PARTITION FILENAME", "CENTERS FILENAME");
    }
    
Intersecting the regions produced by AreaCon with the original non-convex polygon results in the following (the partition is plotted over a representation of the density):

<p align ="center"><img src = "https://github.com/jrpeters/AreaCon/blob/gh-pages/images/Example3.jpg" width = "50%"></img></p>

Once again, the user should take great caution when trying to use AreaCon with non-convex regions, as it may produce unpredictable results.

##Calculating the Centroid of a Polygon

The example illustrates how the `Density` objects contained in AreaCon can be used to calculate the centroids of arbitrary polygons. Here, we choose oddly-shaped polygons: the first with vertices _(5,18), (0,40), (0,0)_, and the second with vertices _(0,0), (20,0), (20,10), (15,10), (15, 5), (5,5), (5,10), (0,10)_. Note that the second polygon is non-convex. We perform the calculation over a uniform density.
    
    //Include the AreaCon header and use namespace
    #include "areacon.h"
    using namespace AreaCon;

    //Main Program
    int main(void){

    //Create a polygon that encapsulates the two polygons of interest
    std::vector<Point> vertices = {Point(0,0), Point(20,0), Point(20,40), Point(0,40)};
    Poly Region(vertices);
    
    //Create a Uniform Density over the bounding polygon
    int Nx = 400, Ny = 400;
    Density Prior(Region, Nx, Ny, std::vector<double>(Nx*Ny, 1));
    
    //Create Polygons for Centroid calculation
    vertices = {Point(5,18), Point(0,40), Point(0,0)};
    Poly Poly1(vertices);
    vertices = {Point(0,0), Point(20,0), Point(20,10), Point(15,10), Point(15, 5), Point(5,5), Point(5,10), Point(0,10)};
    Poly Poly2(vertices);
    
    //Calculate the Centroids
    double volume1, volume2;
    volume1 = Prior.CalculateWeightedArea(Poly1);
    volume2 = Prior.CalculateWeightedArea(Poly2);
    
    Point Centroid1, Centroid2;
    Centroid1 = Prior.CalculateCentroid(Poly1, volume1);
    Centroid2 = Prior.CalculateCentroid(Poly2, volume2);
    }

The true centroids of the specified polygons are _(1.68, 19.33)_ and _(10, 4.17)_. The above code places the centroid of the first polygon at about _(1.68, 19.31)_ and the centroid of the second polygon at _(10.03, 4.18)_. Choosing _Nx = 800, Ny = 800_ and running the same code produces slightly more accurate results, placing the centroid of the first polygon at _(1.68, 19.32)_ and the centroid of the second polygon at _(10, 4.17)_.  