---
layout: page
permalink: /research/
title: research
description: Reliable learning and inference for structured, high-dimensional data.
nav: true
nav_order: 2
---

I use optimization and statistics to match graphs, recover missing interactions in ecological networks, and test whether generative models reproduce the patterns in observed data.

## Optimization and optimal transport

Our **adaptive Bregman algorithm** matched nodes across graphs with accuracy comparable to fixed-penalty KL-BAPG while cutting violations of the transport constraints by more than half. We also proved that the algorithm satisfies these constraints in the limit.

[Adaptive Bregman Alternating Projections for Feasible Gromov-Wasserstein Learning](https://arxiv.org/abs/2610.04264) · Accepted to **ICLR 2027**. Workshop versions accepted at **OPT** and **GDDL**, NeurIPS 2026.

## Structured inference for scientific data

Field surveys can miss interactions between species. Our model estimates how often this happens while reconstructing the network. It predicted unseen counts more accurately than a standard Poisson factorization model across three ecological datasets, from pollinator surveys to acoustic recordings.

[Sparse Network Inference under Imperfect Detection and its Application to Ecological Networks](https://arxiv.org/abs/2604.18820) · Workshop version accepted at **Tackling Climate Change with Machine Learning (TCCML)**, NeurIPS 2026.

## Statistical evaluation of generative models

Our **RENAL test** checks whether a generative model captures how past observations shape future ones. On weather records and earthquake catalogs, RENAL achieved higher average accuracy than the widely used maximum mean discrepancy test.

[Recurrent Neural Goodness-of-Fit Test for Time Series](https://proceedings.mlr.press/v258/zhang25i.html) · AISTATS 2025.

## Computational approaches to behavioral science

We found a consistent pattern across **four reaching studies**. Older participants took longer to start and complete each movement, and their reaches were less precise.

[Large reaching datasets quantify the impact of age, sex/gender, and experience on motor control](https://www.nature.com/articles/s44271-025-00383-7) · Communications Psychology, 2026.
