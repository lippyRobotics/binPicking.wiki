### State Representation:
Using a flat spatial representation prevents the robot to have a great perspective of the environment and the objects. 
Visuo-motor rep’s (RGB(D) + Spatial-Information) are shown to be richer [1-3]. 

#### Transformations: 
However, it’s may not be straightforward to apply transformations (rotations, translations, reflections) on visuo (rgbd) state representations. Graph representations [10-11] allow the best of both worlds.

Graphs consist of nodes and edges. 
Nodes in the graph will represent the RGB(D) data of objects and gripper.
Requires the use of object segmentation/tracker 

Connect all objects to robot gripper
Nodes capture RGBD-information while edges contain all spatial information 
