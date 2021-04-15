### State Representation:
Using a flat spatial representation prevents the robot to have a great perspective of the environment and the objects. 
Visuo-motor rep’s (RGB(D) + Spatial-Information) are shown to be richer [QT-OPT, Q2-OPT]. 

#### Transformations and Graphs: 
However, it’s may not be straightforward to apply invariant transformations like rotations, translations, reflections on visuo (rgbd) state representations. To understand invariant (or equivariant) transformations see [ITER](http://www.juanrojas.net/iter/).

Graph representations [i.e. see how [VSGAT](www.juanrojas.net/vspgmn/) defines it. ] allow the best of both worlds as often times the segmented images do not need to be modified. Only the edge information.

Graphs consist of nodes and edges. Nodes in the graph can represent the RGB(D) data of segmented objects as well as the robot gripper. This allows us to have visual feedback from the environment. Edges can contain relevant spatial information across objects. See [Hindisght Experience Replay](https://arxiv.org/pdf/1707.01495v3.pdf) for an example of relevant spatial information. 

Note, we will have to explore exactly how how to connect entities (objects and gripper) and how to define the state representation. I.e.
- Edge Connection examples: (1) all entities to all entities; (2) all objects and gripper only connect to current target object.
- State definition: (1) keep relative pose transforms between all objects and the target object and then for gripper and target object keep the HER state definition (state size dimensionality there is 25.)
 
### Object segmentation/tracker
As with [VSGAT](www.juanrojas.net/vspgmn/), we will build the graph nodes by using an object segmented. In this paper, Fast-RCNN was used. But since this time, better object segmenters/trackers have been designed. We will need to integrate a better one to our work. The following link provides a nice overview of the SOTA: https://blog.netcetera.com/object-detection-and-tracking-in-2020-f10fb6ff9af3.

### Roadmap 
1. Study robosuite.ai and robosuite-benchmarks
2. Understand the standard SAC algorithm with RGB
3. Study the 3 papers that use Graphs in the home page
4. Propose a way to connect graphs with SAC in manipulation
5. Code and Test
