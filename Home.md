# What is Mixmcl
This ROS package provide several algorithms for 2D grid-based Mobile Robot Localization. Those algorithms are based on Markov Localization method.
* Monte Carlo Localization: This conventional algorithm is the simplest version of Particle Filter-based algorithms. It is used for comparison with other variants of MCL.

* Mixture-MCL: This MCL algorithm takes use of mixture proposal distributions to reduce Particle Deprivation problem. After building lots of KD-trees in off-line phases, Mixture-MCL samples particles from the KD-tree which is the most similar to the current laser features.

* Markov Chain Monte Carlo Localization: This is the early version of my proposed method which inherits the architecture of Mixture-MCL. This variant is easier to implement than Mixture-MCL without the off-line phase. 

* Grid-based Markov Localization: This algorithm generate a grid-based histogram at each update which is a ground truth of distribution of robot pose. At each update, a KL-divergence value is calculated from the ground truth distribution to the distribution of each of other algorithms.

<video src="video/ex3/amcl_mp2000_ri1.mp4" width="320" height="200" controls preload></video>
