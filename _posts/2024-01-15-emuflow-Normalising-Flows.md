---
layout: post
mathjax: true
title:  "emuflow: Combining Experiments with Normalising Flows"
date:   2024-01-15 08:00:00
author: A.Mootoovaloo
permalink:
categories:
  - Machine Learning and Statistics
tags:
  -
  -
excerpt:
description: "Fast joint analyses with normalising flows."
---

<p align="justify">In this post, I briefly summarise <a href="https://arxiv.org/abs/2409.01407">emuflow</a>, written at Oxford with Carlos García-García, David Alonso and Jaime Ruiz-Zapatero. The question is simple: if several experiments have already published MCMC chains, can we combine them without re-running their expensive likelihoods?</p>

<h2>The problem</h2>

<p align="justify">Each experiment constrains a small set of shared cosmological parameters $\boldsymbol{\theta}$, but also carries its own nuisance parameters $\boldsymbol{\beta}_i$ (galaxy biases, calibration, redshift shifts and so on). With $b$ cosmological parameters and $c_i$ nuisance parameters per experiment, a joint analysis samples $b+\sum_i c_i$ dimensions, and every step calls every experiment's forward model. The dimension and the cost both grow with each dataset added.</p>

<p align="justify">Yet most of the time, we only care about $p(\boldsymbol{\theta}\,|\,\boldsymbol{x}_i)$, the posterior with the nuisance parameters marginalised out. Existing chains already contain samples from it: we just drop the nuisance columns. What is missing is a density we can evaluate.</p>

<h2>The idea</h2>

<p align="justify">A normalising flow starts from a simple distribution, such as a Gaussian, and passes it through a sequence of invertible neural network transformations that stretch and bend it into the shape of the target posterior. Because every step is invertible, the flow can both generate new samples and evaluate the density at any point, which is exactly what we need. Training is maximum likelihood on the chain samples. We use an affine autoregressive flow, which keeps the density calculation cheap. About 20,000 samples train a flow over five or six parameters in roughly two minutes on a desktop.</p>

<p align="justify">Once each experiment has a flow, there are two ways to use it. A legacy experiment's flow can act as an informative prior for the likelihood of a new one, so the old nuisance parameters and forward model disappear from the analysis. Alternatively, the flows alone can be multiplied together (a product of experts), correcting for the shared prior:</p>

$$
p(\boldsymbol{\theta}\,|\,\boldsymbol{x}_1,\ldots,\boldsymbol{x}_N) \propto p(\boldsymbol{\theta}) \prod_{i=1}^{N} \frac{p_{\textrm{nf}}(\boldsymbol{\theta}\,|\,\boldsymbol{x}_i)}{p(\boldsymbol{\theta})}.
$$

<h2>A hard test</h2>

<p align="justify">We validated the method on a deliberately difficult pair: Planck 2018 and a large combination of large-scale structure data (galaxy clustering, weak lensing and CMB lensing), which disagree on $S_8$ at about $3.5\sigma$. Their joint posterior sits in the tails of each individual one, so a flow that only captures the bulk would fail.</p>

<ul>
  <li><b>Planck flow as a prior:</b> posterior means are recovered at the sub-percent level and widths within 2–3%. The exact joint run took about 24 days on two HPC nodes; this took about 6.</li>
  <li><b>Two flows only:</b> the joint posterior takes under 15 minutes on a desktop. The price is accuracy: means shift by up to about $0.3\sigma$, which is expected given how much the result relies on the tails.</li>
</ul>

{% include image.html url="/images/blog/emuflow/posterior.webp" caption="Joint constraints from the large-scale structure data and Planck. Using the Planck flow as a prior (green) recovers the full joint analysis (dark blue)." width=700 align="center" %}

<p align="justify">Further tests, combining KiDS-1000 with DES Y3 and Planck with DES Y1, involve milder tension but less Gaussian posteriors, and lead to the same conclusions.</p>

<h2>A zoo of pre-trained flows</h2>

<p align="justify">We also trained flows on public chains from Planck 2018, DES Y3, KiDS-1000, ACT DR4 and SDSS, and released them with the <a href="https://github.com/amootoovaloo/emuflow">code</a>. Adding a new experiment or extending the cosmological model only needs its MCMC samples and a few minutes of training.</p>

<p align="justify">One caveat: the combination rule assumes independent datasets and uninformative priors on $\boldsymbol{\theta}$ in each original analysis. A chain that already includes another experiment as a prior would count that information twice.</p>

<h2 id="extension">Extension</h2>

<p align="justify">I have since rewritten <a href="https://github.com/amootoovaloo/emuflow">the code</a>. The method is the same as in the paper: each flow whitens the five cosmological parameters, $\sigma_8$, $\Omega_c$, $\Omega_b$, $h$ and $n_s$, and passes them through three affine autoregressive layers. Training still uses PyTorch, but a trained flow is now a NumPy file of about 20 kB, so using one needs neither PyTorch nor a GPU. The package comes with 17 flows, each checked against its chain: the medians agree within $0.04\sigma$, and the 68% intervals within 4%.</p>

<p align="justify">The joint posterior of independent experiments now takes a few seconds, sampled with emcee, and the shared prior is divided out exactly. Each flow also gives its exact gradient and has a JAX version, so it can act as a prior inside a gradient-based sampler such as NUTS.</p>

<p align="justify">As a test, I wrote the DES Y1 3×2pt likelihood in JAX, with jax-cosmo, and sampled it with NUTS, alone and with the Planck flow in place of the Planck likelihood. Alone, it agrees with the chain of the paper within $0.04\sigma$. With the Planck flow, it agrees with the product of the DES Y1 and Planck flows, to the same level.</p>

{% include image.html url="/images/blog/emuflow/des-y1-planck.webp" caption="Dashed: the DES Y1 likelihood with the Planck flow, sampled with NUTS. Orange: the product of the DES Y1 and Planck flows. Blue: the Planck flow alone." width=700 align="center" %}

<p align="justify">The <a href="https://amootoovaloo.github.io/emuflow/">documentation</a> has tutorials on using a flow, combining experiments, using a flow as a prior and training your own. Its home page has an interactive figure where you can combine the experiments yourself.</p>
