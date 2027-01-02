---
layout: default
title: "Software"
description: "Open-source software from the SCOPA group: CLAIRE for diffeomorphic image registration on GPUs, BacTrak for cell tracking, and greedygeo for rare events."
permalink: /software/
---

# Software

Much of our research is released as open-source software. All repositories are hosted at [github.com/scopagroup](https://github.com/scopagroup). If you use one of these packages in your work, please cite the reference listed with it.

<div class="software-card" markdown="1">
## CLAIRE
{: .software-name}

*Constrained Large Deformation Diffeomorphic Image Registration*
{: .software-tagline}

CLAIRE is a C/C++ software package for velocity-based diffeomorphic image registration in three dimensions. It is optimized for multi-node, multi-GPU architectures (the default `gpu` branch) as well as multi-core CPU systems (the `cpu` branch, which uses MPI for data parallelism). It can solve clinically relevant registration problems in under four seconds on a single GPU, scales to 3D imaging problems with billions of voxels, and runs on systems ranging from a workstation to a supercomputer.

**Language:** C/C++ (CUDA, MPI) · **License:** GNU General Public License<br>
**Code:** [github.com/scopagroup/claire](https://github.com/scopagroup/claire) · **Documentation:** [scopagroup.github.io/claire](https://scopagroup.github.io/claire/)<br>
**References:** A. Mang, A. Gholami, C. Davatzikos & G. Biros, SIAM Journal on Scientific Computing, 2019 ([doi](https://doi.org/10.1137/18M1207818)); M. Brunn, N. Himthani, G. Biros, M. Mehl & A. Mang, Journal of Open Source Software, 2021 ([doi](https://doi.org/10.21105/joss.03038))
</div>

<div class="software-card" markdown="1">
## BacTrak
{: .software-name}

*Automatic cell tracking in microscopy image sequences of bacterial colonies*
{: .software-tagline}

BacTrak is a Python implementation of a tracking algorithm based on stochastic neural networks. Given two consecutive frames of a growing bacterial colony, it establishes a cell-to-cell correspondence between them, including cells that divide. Synthetic benchmark data are included in the repository.

**Language:** Python<br>
**Code:** [github.com/scopagroup/bactrak](https://github.com/scopagroup/bactrak)<br>
**Reference:** S. Sarmadi, J. J. Winkle, R. N. Alnahhas, M. R. Bennett, K. Josić, A. Mang & R. Azencott, Mathematical and Computational Applications, 2022 ([doi](https://doi.org/10.3390/mca27020022))
</div>

<div class="software-card" markdown="1">
## greedygeo
{: .software-name}

*Rare events in the stochastic evolution of bacterial populations*
{: .software-tagline}

This code computes most likely trajectories describing rare events that correspond to the emergence of non-dominant genotypes in large bacterial populations. It is based on a large-deviations approach for discrete Markov chains and implements two algorithms, one based on a greedy search and one based on gradient descent.

**Language:** MATLAB<br>
**Code:** [github.com/scopagroup/greedygeo](https://github.com/scopagroup/greedygeo)<br>
**Reference:** Y. Su, B. Geiger, I. Timofeyev, A. Mang & R. Azencott, Stochastic Analysis and Applications, 2025 ([doi](https://doi.org/10.1080/07362994.2024.2422913))
</div>
