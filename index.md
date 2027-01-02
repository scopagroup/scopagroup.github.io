---
layout: default
title: "SCOPA"
description: "SCOPA, a scientific computing group at Tufts University, designs scalable algorithms at the interface of machine learning, optimization, and scientific computing."
permalink: /
---

<div class="hero">
<img class="hero-mark" src="{{ '/assets/logo/scopa-mark-on-dark.svg' | relative_url }}" alt="" width="112" height="112">
<h1>SCOPA Group</h1>
<p>Where <span class="hero-accent">simulation</span> meets <span class="hero-accent">learning</span> &mdash; algorithms with the rigor of numerical analysis and the reach of modern hardware to enable data-driven discovery.</p>
</div>

## Overview

SCOPA (**Simulation, Calibration, Optimization, Prediction & Analysis**) is a scientific computing group in the [Department of Mathematics](https://math.tufts.edu) at Tufts University.

Our goal is the design of principled and scalable algorithms at the interface of machine learning, optimization, and scientific computing. We are interested in methods that combine the interpretability and predictive power of mechanistic models with the flexibility of learning, and in the numerical analysis that makes them trustworthy --- stability, structure preservation, and a rigorous accounting of uncertainty. Our work is driven by applications in medical imaging and the life sciences, and much of it is released as [open-source software]({{ '/software/' | relative_url }}) for GPU and supercomputing platforms.

## News

<ul class="news-list">
{%- for item in site.data.news limit: 6 %}
  <li class="news-item">
    <span class="news-date">{{ item.date }}</span>
    <span class="news-text">{{ item.text | markdownify | remove: '<p>' | remove: '</p>' | strip }}</span>
  </li>
{%- endfor %}
</ul>

## Research Themes

<div class="research-grid">
<div class="research-card">
<h3>Integrating models with data</h3>
<p>Reconciling mechanistic models &mdash; typically differential equations &mdash; with observations leads to large-scale problems that are nonconvex, ill-posed, and expensive to solve. We develop formulations that respect their structure, fast solvers, and Bayesian and randomized techniques that quantify uncertainty.</p>
<p class="research-more"><a href="{{ '/research/#models-and-data' | relative_url }}">More on this theme</a></p>
</div>
<div class="research-card">
<h3>Learning and numerics</h3>
<p>We combine mechanistic and learned models in a principled way, through continuous-time formulations of learning, structure- and stability-preserving discretizations, optimization methods for training, and surrogate and operator learning &mdash; bringing the standards of numerical analysis to methods that learn from data.</p>
<p class="research-more"><a href="{{ '/research/#learning-and-numerics' | relative_url }}">More on this theme</a></p>
</div>
<div class="research-card">
<h3>Reduction and scale</h3>
<p>Tensor-based reduced-order models and learned surrogates make many-query tasks such as model calibration, uncertainty quantification, and digital twins affordable, and parallel and GPU-accelerated algorithms let our methods scale from a workstation to a supercomputer.</p>
<p class="research-more"><a href="{{ '/research/#reduction-and-scale' | relative_url }}">More on this theme</a></p>
</div>
<div class="research-card">
<h3>Geometry and applications</h3>
<p>Images, shapes, deformations, and covariance structures do not live in flat vector spaces, and respecting their geometry makes algorithms both meaningful and efficient. Applications include computational anatomy, brain tumor modeling, cardiology, and systems biology.</p>
<p class="research-more"><a href="{{ '/research/#geometry-and-applications' | relative_url }}">More on this theme</a></p>
</div>
</div>

Our [publications, talks, and posters]({{ '/publications/' | relative_url }}), [software]({{ '/software/' | relative_url }}), and [group members]({{ '/people/' | relative_url }}) are listed separately. Students interested in working with us can find information on the [Join us]({{ '/join/' | relative_url }}) page.
