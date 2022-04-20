# Description
This repository contains the advanced-tools assignment by Jacob van Veen.  
It will show the significant benefit Binary space partitioning can have on performance in terms of collision detection compared to transitional collision detection.  

The application is made in C++ using the SDL library to create the window, reading keyboard keys and to help with timing.  
GLM to help with the complex 3D math.  
GlEW to help with communicating to the openGL api.  

# How it works
The application consists of 300 rotating cubes that shoot out in random directions but confined within a 100x100x100 cube when a cube goes outside that confinement the velocity in that axis is simply negated so it will stay in the confinement.

## How to use it
The user can move the camera using the wasd keys and by pressing the c key can switch between two methods of collision detection:  
### traditional collision detection
When the application first starts up the traditional collision detection is active. That is, every cube is tested against every other cube.  
Every cube is a oriented bounding box that is tested using the separating axis theorem.  
### Binary space partitioning
With BSP, the confinement is first split up a number of times creating colliders at every divided block, then the cubes are tested against those blocks.  
Where a cube collides with a block it's assigned to that block, if a cube overlaps with 2 or more boxes it will be assigned to every block.  
Finally the cubes assigned to the blocks are tested against each other.  
This method prevents unnecessary tests of cubes that have no chance ever colliding. 
  
The program will generate a csv file when it is closed containing log information of the collisions made and how much time in miliseconds was spend on collision detection per frame. 

# tests
What follows are a few test results.

## Traditional test A
300 cubes using the traditional collision detection.  
Notice how the amount of checks is constant and quite high for 300 cubes.   
![](https://github.com/JacobVanVeen/Advanced-Tools/blob/main/images/TtestA/A.PNG?raw=true)  
![](https://github.com/JacobVanVeen/Advanced-Tools/blob/main/images/TtestA/B.PNG?raw=true)  

## BSP Test A
300 cubes again but using the BSP method with a subdivision of 4. (So 64 blocks in total)
Notice the much lower amount of checks and how it fluxes depending on how many checks are needed.  
![](https://github.com/JacobVanVeen/Advanced-Tools/blob/main/images/BspTestA/A.PNG?raw=true)  
![](https://github.com/JacobVanVeen/Advanced-Tools/blob/main/images/BspTestA/B.PNG?raw=true)


