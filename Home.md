## Central Wiki for Large-Scale and Efficient Bin-Picking

This project aims to render a work like [QT-Opt](https://sites.google.com/view/qtopt) sample efficient by using invariance and equivariance principles like those in [ITER](www.juanrojas.net/iter/) with a large set of diverse and complex objects. 

## Table of Contents
- [Python Resources](https://github.com/learningLogisticsLab/binPicking/wiki#python)
- [DRL Resources](https://github.com/learningLogisticsLab/binPicking/wiki#drl)
- [Software and Hardware](https://github.com/learningLogisticsLab/binPicking/wiki#software-and-hardware)
- [Our Tools](https://github.com/learningLogisticsLab/binPicking/wiki/#tools)
- [Core Research Papers](https://github.com/learningLogisticsLab/binPicking/wiki#core-research-papers)
- Development Stages
   - Simulation:
      - [Objects](https://github.com/learningLogisticsLab/binPicking/wiki/Object-Generation,-Inclusion,-and-Arrangement): Object categorization, generation, inclusion, and arrangement.
   - State Representation:
      - [Graphs](https://github.com/learningLogisticsLab/binPicking/wiki/Graph-based-DRL)
   - Real-Robot Experiments:
      - [ROS-Interfaces in Robosuite](https://github.com/learningLogisticsLab/binPicking/wiki/ROS-Interfaces-in-Robosuite)

---
### Python
- [Resources: python, numpy, scipy, matplotlib, conda, virtualenv](https://github.com/learningLogisticsLab/binPicking/wiki/python_resources)

---
### DRL
- [Resources: Sample Code, Courses, and more](https://github.com/learningLogisticsLab/binPicking/wiki/DRL-Resources)

---
### Software and Hardware
- Modelling: [Solidworks](https://www.solidworks.com/)
- Simulator: [Mujoco 2.0](www.mujoco.org)
- Toolsuite: [Robosuite.ai Home Page](www.robosuite.ai) | [Robosuite Code](https://github.com/learningLogisticsLab/robosuite)
- Code-base: [Robosuite-Benchmarks](https://github.com/learningLogisticsLab/robosuite-benchmark) built on top of [rlkit](https://github.com/vitchyr/rlkit.git)
- Graph Based Code: [Relational RL](https://github.com/learningLogisticsLab/rlkit-relational.git) built on top of [rlkit](https://github.com/vitchyr/rlkit.git)
- Object Detection and Tracking: [TBD](https://blog.netcetera.com/object-detection-and-tracking-in-2020-f10fb6ff9af3)
- Graph Lib: [Deep Graph Lib](https://github.com/dmlc/dgl)
- Panda Robot: [[Specs](https://www.franka.de/technology)] [[ROS-panda](https://github.com/frankaemika/franka_ros/tree/noetic-devel)] [[FCI](https://frankaemika.github.io/docs/)] [[ROS-Panda Interfaces adapted for DRL](https://github.com/learningLogisticsLab/panda_robot)]
- Camera: TBD
- Objects: TBD

---
### Tools
- [Tools: [Robosuite](https://github.com/learningLogisticsLab/binPicking/wiki/Robosuite), Benchmarks]
---
### Core Research Papers
- Large-Scale Bin-Picking
  - QT-Opt [[Project Page](https://sites.google.com/view/qtopt)] [[Paper](https://arxiv.org/abs/1806.10293)] [[Model Code](https://github.com/google-research/tensor2robot/tree/master/research/qtopt)]
  - Quantile QT-OPT: [[Project](https://q2-opt.github.io/)]
  - Never Stop Learning: [[Project Page](https://sites.google.com/view/efficient-ft/home)] [[Vid1](https://www.youtube.com/watch?v=pPDVewcSpdc) [Vid2](https://www.youtube.com/watch?v=9gX24m3kcjA)] [[Paper](https://arxiv.org/abs/2004.10190)]

- Invariance
  - ITER: [[Project](http://www.juanrojas.net/iter/)] [[Video](https://www.youtube.com/watch?v=Ac3c_xs7pJ8)] [[Paper](https://arxiv.org/abs/1909.10707)] [[Code](https://github.com/birlrobotics/ITER_KER_GER)] [[Q&A](https://gocuhk-my.sharepoint.com/:w:/g/personal/juan_rojas_cuhk_edu_hk/Ebd1g7uGkb5PpNkAAPUV-_EBT_VdXSmpdx3n4j63-9BShw?e=fVPK0X)]
  - Meta-Learning Symmetries: [[Paper](https://arxiv.org/abs/2007.02933)] [[Code](https://github.com/rojas70/metalearning-symmetries)]
  - Reinforcement Learning with Augmented Data: [[Paper](https://proceedings.neurips.cc/paper/2020/file/e615c82aba461681ade82da2da38004a-Paper.pdf)] [[Video](https://www.youtube.com/watch?v=to7vCdkLi4s)] [[Code](https://github.com/MishaLaskin/rad)]

- Graphs
  - Towards Practical Multi-Object Manipulation using Relational Reinforcement Learning. Proceedings. [[Project](https://richardrl.github.io/relational-rl/)] [[Paper](http://arxiv.org/abs/1912.11032)] [Video](https://youtu.be/rW1HTX0VA10)] [[Code](https://github.com/richardrl/rlkit-relational)]
  - Visual-Semantic Graph Attention Network for Human-Object Interaction Detection: [[Project](http://www.juanrojas.net/vspgmn/)] [[Paper](https://arxiv.org/abs/2001.02302)] [[Code](https://github.com/birlrobotics/vs-gats)] [[Video](https://www.youtube.com/watch?v=Bi_AQpb-Qj0)]
  - Magnet: Deep Multi-Agent Reinforcement Learning with Relevance Graphs: [[Paper](https://arxiv.org/abs/1811.12557)] [[Code](https://github.com/tegg89/magnet)]
  - Deep Reinforcement Learning meets Graph Neural Networks-exploring a routing optimization use case: [[Paper](https://arxiv.org/abs/1910.07421)] [[Code](https://github.com/knowledgedefinednetworking/DRL-GNN)]

--- 

## Broader Proposal 
  - A [broad proposal](https://www.overleaf.com/read/hwhrdrcybmbv) outlines the major ideas, possibilities, and questions for this project. 
