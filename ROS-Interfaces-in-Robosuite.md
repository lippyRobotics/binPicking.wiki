robosuite.ai is a nice toolsuite that runs on top of the mujoco (www.mujoco.org) simulator. All information about the robosuite toolsuite can be found at www.robosuite.ai.

The toolsuite provides a set of tools to more easily create tasks across a number of robots, grippers, arenas, objects, and tasks. Furthermore, it gives you powerful tools to do different kinds of randomizations (domain, physics), do sensor corruption in simulation to assimilate a real environment; facilitates teaching by demonstration and more.

The toolsuite is very well designed and is completely modularizable. Robosuite.ai is compatible with OpenAI gym, which facilitates running DRL algorithms on the models.

The goal of this project is to maintain the same skeleton of the toolsuite simulation framework (https://ro-bosuite.ai/docs/simulation/robot.html), but in cases where we want to run the code with the real robot instead of the mujoco simulator, be able to do it seamlessly.

The aim is to connect to the real robot via ROS (www.ros.org). Currently, we will work with ROS 1.0 Noetic on Ubuntu 20.04. More specifically, it will be to create an alternative set of internal functions to robosuite.ai that run ROS appropriate nodes/services/actions when using a real robot.

To start, the panda robot can be used (including the simulated Panda ROS version). There currently exists a gym-like interface that uses ROS on Panda. This would be a nice starting place to understand how to run ROS on Gym. To find more about this see: https://github.com/learningLogisticsLab/panda_robot

Roadmap:

1. Do a presentation on the software organization of the ROS/GYM interface at: https://github.com/learningLogisticsLab/panda_robot
2. Do a presentation on the software organization of robosuite.ai
3. Chart a roadmap of how robosuite.ai will be adapted to work with real robots without significant modifications to the robosuite.ai interface.
4. Set milestones and report for each of these. 