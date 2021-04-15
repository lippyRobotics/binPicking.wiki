### Motivation 
A key goal of this work is to learn dexterous picking for a large set of diverse objects. If you take a look at the [QT-OPT](https://sites.google.com/view/qtopt) work some of the core lessons is that if you want a robot that is going to be very good at picking anything, then, you need to work with a large number of objects, and additionally, you need those objects to be very diverse.

What is a large number? QT-OPT used around 1000 objects in their experiments. About half for training and a half for testing. Note: they did not test all 500 at the same time. They had bins with about 30 objects inside of them and they would shift them out across experiments.

### Simulation
To see if our algorithms work properly in DRL, it is important to verify them in simulation first. It is for this reason that we also need to simulate a diverse set of a large number of objects. What objects should we choose?

### Classification



Mujoco documentation: http://www.mujoco.org/book/index.html
Tutorial to learn to begin working with objects: https://studywolf.wordpress.com/2020/03/22/building-models-in-mujoco/
*_Note: If you find other great tutorials, presentations, or videos, please share._


### Classification


### Generation
1. Mujoco Object


2. Existing Datasets
- There are a number of existing datasets that contain relevant files. From these, we can: (a) identify which ones fit well with our categorization, (b) build the mujoco XML file from mesh, texture, and dynamic data (friction, damping, stiffness), and geometric data (distance from center to top and bottom and center-to-edge).

3. Automatic Generation:
- Investigate the possibility of coding a script that can generate the XML files on the fly given the existing mesh, texture file, and meta-data from solid-works. 

### Inclusion
4. Once the .XML files are created alongside with the mesh and the texture files, we need to let the simulation know that these objects exists before they can be used. This information is found in....

### Arrangement