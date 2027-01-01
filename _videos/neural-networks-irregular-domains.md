---
# A card on /youtube/ and a page at /youtube/<this file's name>/.
# section: the series heading on /youtube/; episode: newest first within it.
# date: when it went up on YouTube (YYYY-MM-DD), for sorting by Latest.
title: "Neural Networks on Irregular Domains"
section: "AI for Science"
episode: 2
date: 2026-12-30
label: "Episode 02"
youtube_id: qa2gXLarvDw
thumbnail: "/images/youtube/02-irregular-domains.jpg"
links:
  - label: Paper
    url: "https://doi.org/10.1109/72.870037"
  - label: Notebooks and slides
    url: "https://github.com/Harry45/A2Zacademy/tree/main/AI-for-Science/02-Boundary-Value-Problem"
---

Can a neural network solve an equation on a star, a heart shape or a 3D shell? Lagaris, Likas and Papageorgiou (2000) showed how: add a sum of Gaussians to the network, so that the boundary conditions hold at every boundary point. The method, step by step, and four problems rebuilt in PyTorch: linear and nonlinear equations, with Dirichlet and Neumann conditions, in two and three dimensions.
