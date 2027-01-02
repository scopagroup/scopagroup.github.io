---
layout: default
title: "Research"
description: "Research themes of the SCOPA group: integrating models with data, learning and numerics, reduction and scale, and geometry and applications."
permalink: /research/
---

# Research

The SCOPA group designs principled and scalable algorithms at the interface of machine learning, optimization, and scientific computing. Our work is organized around four themes, described below together with representative projects. Code related to our research is released at [github.com/scopagroup](https://github.com/scopagroup) and described on the [software page]({{ '/software/' | relative_url }}); talks and posters given by group members are listed with our papers on the [publications page]({{ '/publications/' | relative_url }}).

## Research Areas

- Scientific machine learning and data-driven modeling
- Inverse problems and PDE-constrained optimization
- Numerical optimization, including optimization for machine learning
- Tensor methods, model reduction, and surrogate models
- Uncertainty quantification and Bayesian inference
- Nonlinear optimal control
- Geometric methods and the analysis of shapes and manifold-valued data
- Scalable, parallel, and GPU-accelerated algorithms


## Integrating Models with Data {#models-and-data}

Much of our work concerns settings in which a mechanistic model --- typically a system of differential equations --- must be reconciled with observations. This leads to large-scale problems that are nonconvex, ill-posed, and expensive to solve. We are interested in formulations that respect the structure of the underlying problem, in fast solvers that make such problems tractable at realistic scale, and in Bayesian and randomized techniques that quantify the uncertainty of the resulting estimates.

### Optimization problems governed by dynamical systems

We develop fast iterative methods for large-scale PDE-constrained optimization problems. Our work includes the design and analysis of efficient solvers for optimal control problems governed by hyperbolic transport equations, with applications in image registration, shape matching, and biophysical modeling. We study preconditioned Newton--Krylov methods, operator-splitting schemes, and acceleration techniques (including nonlinear GMRES variants) that exploit the structure of the underlying PDE constraints. We have also developed fast methods for evaluating forward and adjoint operators in transport-dominated problems. Current work includes adjoint-based parameter identification for coupled parabolic systems.

### Diffeomorphic image registration

Image registration is a nonlinear inverse problem: given two images of the same object or scene, we seek a spatial mapping that brings one image into alignment with the other. In diffeomorphic image registration, the admissible transformations are restricted to maps that are smooth, one-to-one, and have a smooth inverse. We formulate this as a variational problem governed by transport equations and solve it using an inexact, globalized Gauss--Newton--Krylov method.

These algorithms are implemented in our software **CLAIRE** (*Constrained Large Deformation Diffeomorphic Image Registration*), which runs on multi-node, multi-GPU architectures as well as on multi-core CPU systems. It can solve clinically relevant registration problems in under four seconds on a single GPU and scales to 3D imaging problems with billions of voxels (see the [software page]({{ '/software/' | relative_url }})). We have designed an alternating nonlinear GMRES acceleration method that achieves runtimes up to 5x faster than state-of-the-art Newton--Krylov methods while relying solely on first-order derivatives. We are also exploring formulations based on variational principle grid generation methods that construct non-folding grids with prescribed Jacobian determinants and provide accurate inverse transformations within the diffeomorphism group.

### Bayesian inference and uncertainty quantification

We develop methods that quantify the uncertainty of parameters estimated from data. This includes efficient numerical schemes for uncertainty quantification in large-scale problems governed by transport equations, transport-based and Stein variational inference for parameter estimation in nonlinear dynamical systems such as the FitzHugh--Nagumo model, and geometry-aware approaches for learning posterior covariances on the manifold of symmetric positive definite matrices.


## Learning and Numerics {#learning-and-numerics}

Mechanistic models are interpretable and extrapolate beyond the data, but they are costly; learned models are fast and flexible, but can be opaque and unreliable outside the regime they were trained on. A growing part of our work combines the two in a principled way, through continuous-time and dynamical-systems formulations of learning, structure- and stability-preserving discretizations, optimization methods for training, and surrogate and operator-learning frameworks. The guiding question is how to bring the standards of numerical analysis --- stability, convergence, well-posedness --- to methods that learn from data.

### Neural networks for Bayesian inverse problems

We develop mathematical frameworks that combine neural networks with physical models for parameter estimation and uncertainty quantification in inverse problems. A key focus is on Bayesian inverse problems governed by systems of nonlinear ordinary differential equations. We have shown that neural networks can overcome challenges posed by strong nonlinearities and sharp gradients by learning reconstruction maps from observational data. Our approach enables simultaneous estimation of model parameters, noise parameters (including autocorrelated additive noise and noise modeled via stochastic differential equations), and the covariance matrix of the posterior distribution --- all from a single forward network evaluation.

### Lifted training of neural networks

We have worked on lifted training methods for deep neural networks, which reformulate the nested optimization into higher-dimensional constrained optimization problems amenable to block-coordinate descent with accelerated and stochastic variants. This framework supports non-differentiable proximal activations, improved conditioning, and extends naturally to inverse problems in imaging.

### Continuous-time networks and diffeomorphic flows

We study neural networks and generative models formulated as flows of diffeomorphisms, and treat their training as an optimal control problem. Current work includes the optimal control of diffeomorphic flows in reproducing kernel Hilbert spaces for classification and generative modeling, and efficient numerical methods for continuous-time neural networks and normalizing flows.


## Reduction and Scale {#reduction-and-scale}

Making these problems affordable is itself a mathematical question. Tensor-based reduced-order models and learned surrogates compress parametric models into forms cheap enough for many-query settings such as model calibration, uncertainty quantification, and digital twins. Complementing this, we design parallel and GPU-accelerated algorithms so that the resulting methods scale from a workstation to a supercomputer.

### Tensor-based reduced-order models

We develop tensorial reduced-order models for parametric coupled reaction--diffusion systems, with application to brain tumor growth modeling. These surrogates target many-query regimes, and we use them to accelerate optimization-based inverse problems.

### Parallel and high-performance computing

Our algorithms are designed to run efficiently on modern high-performance computing architectures. CLAIRE uses MPI for distributed-memory parallelism and CUDA for GPU acceleration, and has been demonstrated to scale on several supercomputing platforms, including multi-node, multi-GPU systems. In 2023 we received an allocation on the Neocortex supercomputer at the Pittsburgh Supercomputing Center to explore Cerebras-accelerated deep neural networks for scientific computing applications.


## Geometry and Applications {#geometry-and-applications}

Many of the objects we work with --- images, shapes, deformations, and covariance structures --- do not live in flat vector spaces, and respecting their geometry is often what makes an algorithm both meaningful and efficient. These methods are driven by applications in medical imaging and the life sciences, including computational anatomy, biophysical modeling of disease progression, cardiology, and systems biology.

### Diffeomorphic shape matching and shape analysis

We develop numerical algorithms for studying the variability of shapes and shape deformations through the lens of geodesic flows of diffeomorphisms. We formulate diffeomorphic shape matching as an ODE-constrained optimization problem, where the ODE constraint models the flow of diffeomorphisms and the velocity is modeled in a reproducing kernel Hilbert space. We use operator-splitting methods (Douglas--Rachford) for numerical optimization. Our algorithms enable rotation-invariant automatic classification of 3D surfaces using registration-based feature vectors, with data augmentation via diffeomorphic interpolation and random flows of smooth diffeomorphisms. Current work includes the numerical integration of geodesic shooting equations for invariant Sobolev metrics on spaces of curves and surfaces.

### Clustering on Riemannian manifolds

We have developed an approach based on Fréchet maps that embeds high-dimensional, non-Euclidean manifold data (such as symmetric positive definite matrices) into lower-dimensional Euclidean spaces. This enables standard k-means clustering with runtime reductions of up to two orders of magnitude compared to intrinsic manifold-based approaches.


## Support

* 2025: NSF Conference Board of the Mathematical Sciences (CBMS) Conference ([DMS-2430460](https://www.nsf.gov/awardsearch/show-award/?AWD_ID=2430460))
* 2025: University of Houston Division of Research GEAR Award
* 2023: Allocation on the Neocortex Supercomputer at the Pittsburgh Supercomputing Center
* 2022--present: NSF CAREER Award, Computational Mathematics ([DMS-2145845](https://www.nsf.gov/awardsearch/show-award/?AWD_ID=2145845))
* 2020--2025: NSF Computational Mathematics ([DMS-2012825](https://www.nsf.gov/awardsearch/show-award/?AWD_ID=2012825))
* 2020--2024: NSF Applied Mathematics ([DMS-2009923](https://www.nsf.gov/awardsearch/show-award/?AWD_ID=2009923))
* 2019--2023: NSF CDS&E-MSS ([DMS-1854853](https://www.nsf.gov/awardsearch/show-award/?AWD_ID=1854853))
* 2019: NVIDIA Corporation GPU Grant Program (Accelerated Data Science Call)
* 2018--2019: Simons Foundation Collaboration Grants for Mathematicians (Award 586055)
