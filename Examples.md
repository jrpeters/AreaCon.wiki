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

##Partitioning of a Non-Convex Region

##Calculating the Centroid of a Polygon