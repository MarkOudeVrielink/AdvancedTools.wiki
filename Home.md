
# AABB - OBB comparison inside an octree

***

<p align="center"> <img src=https://user-images.githubusercontent.com/25582815/79439931-17623200-7fde-11ea-9753-c8484af588e8.png><p>

## Description

***
AABB and OBB are two types of collision volumes. Axis-Aligned Bounding Boxes, or AABB's, are the simple variant which represents an object with a rectangle, these are simple collision volumes that do not take orientation of the object into account. This is where Oriented Bounding Boxes, OBB for short, come into play. These are, simply said AABB's that take rotation into account.

An octree is a tree data structure that divides the world space into sets of eight, where each child cell can have eight children of its own. Which goes on for however many levels is desired. By placing the colliders in a game within the corresponding cells we can minismize collision detection for objects that are not close to one another in world space.

The project was built use Saxion University of Applied Science's MicroGameEngine (MGE) from the CMGT study. This was build with OpenGl as its rendering component. For this prototype an octree, AABB's and OBB's were added to do the testing. Implementing the octree was based on a [tutorial](https://www.gamedev.net/articles/programming/general-and-gameplay-programming/introduction-to-octrees-r3529/) on gamedev.net. The AABB's and OBB's were implemented through lesson during the CMGT study. To do the collision detection between AABB - AABB a simple axial overlapping checking algorithm was used. As for OBB - OBB and AABB - OBB the [Separating Axis Theorem](https://www.sevenson.com.au/actionscript/sat/), or SAT, was used.

***Evaluation Proposal***:  Implement an octree and compare the FPS using objects with different colliders (AABBs and OBBs) 
comparing different ratios of colliders on different depths of the octree.

***Relevance***: Collision detection is an important topic in areas like robotics, physics modeling, animation, geometric modeling, and video games among others (Dinas, 2015). Where a few of the commonly used ones are: AABB (Xiao-Rong, 2009) and OBB (Gottschalk et al., 1996). In order to save performance and avoid brute force collision detection tree data structures, such as octree, are used (Nevala, 2014), amongst others. 

* Dinas, S. (2015). A literature review of bounding volumes hierarchy focused on collision detection. 
* Xiao-Rong, W. M.-G. (2009). Research on Collision Detection Algorithm Based on AABB. In Proceeding of the 2009 IEEE International Conference on Natural Computation, (pp. 422-424).
* Gottschalk, S. A. (2000). Collision Queries Using Oriented Bounding Boxes. Doctoral Thesis. The University of North Carolina, Chapel Hill, USA.   
* Nevala, E. (2014, January 20). Introduction to Octrees. Retrieved from gamedev.net: https://www.gamedev.net/articles/programming/general-and-gameplay-programming/introduction-to-octrees-r3529/

## Comparing AABB/OBB collision detection

***
With this test the efficiency between the two collider types was tested using different ratios of colliders: 100% AABB, 100% OBB and a 50/50 mix. This was done on a level 0 octree with different amounts of objects (50, 100 and 250).

<p align="center"> <img src=https://user-images.githubusercontent.com/25582815/79453131-e855bb80-7ff1-11ea-81b6-69bd12951bfe.PNG><p>

The chart shows the average FPS for the different scenarios of tests.

### **analysis**
Comparing AABB – AABB collision detection to OBB – OBB collision detection AABB is the clear winner in terms of performance . This is likely due to the simplicity of the AABB collision detection. Due to the orientation OBB’s the algorithm to detect an intersection becomes more complex, resulting in more expensive process. From the results it appears that AABB – OBB runs with the best performance. That AABB – OBB gets a higher FPS than OBB – OBB is not as surprising due to the fact that there are more AABB colliders in the world, which use a faster algorithm, but the fact that it is faster to equal to purely AABB – AABB was not anticipated. This is likely be-cause of the number of possible AABB – AABB collisions which result in faster calculations. Another part of it could be that due to the ease of corner detection of AABB’s in combination with the SAT resulting in a faster calculation when looking at AABB – OBB detection. The FPS drops significantly at the 250 objects mark for all the collision types, meaning the bottleneck being the engine, not the collision types.

## Comparing octree depth efficiency

***

Here the effeciency of the implemented octree was tested, using FPS as the measuring standard. This was done to see difference in performance once multiple levels would be implemented. The levels were tested with different mixes of AABB and OBB colliders using a stable 100 objects. This test was used to show the impact of the octree on the time needed to do collision checks.

<p align="center"> <img src=https://user-images.githubusercontent.com/25582815/79453206-04595d00-7ff2-11ea-9876-1827ddce36e1.PNG><p>

This chart shows the average in FPS per level for every collider-mix category. 

### **analysis**
Looking at the performance of the octree it is visible that a depth (D) of 1 seems preferable. It must be noted that this is only for a number of 100 objects. The results could very well differ when there are more objects in the world, where there are more sub spaces, but less objects per space resulting in less collision checks. With the small overhead of the tree search of course. Surprisingly enough it seems that the difference between D = 2 and D = 3 is very minimal, this is again likely due to the minimal number of objects used. Comparing the D = 0  to D = 1 makes it visible how much of an improvement the octree offers in terms of performance. In the AABB - OBB category there is an improvement of 50%.
