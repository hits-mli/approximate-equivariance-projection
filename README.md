<h1 align="center">Approximate Equivariance via Projection-Based Regularisation</h1>
<h2 align="center"><em>Learning varying levels of equivariance on a continuous dial</em></h2>


## Introduction

This repository contains code for learning models with controllable degrees of equivariance. Instead of restricting the hypothesis class to exactly equivariant models, we train unconstrained models $T \in \mathcal H$ and regularise them towards or away from equivariance.

We decompose a model into its equivariant and non-equivariant components and augment the task loss with penalties on both parts:

$$
\begin{align*}
\widehat T \in \arg\min_{\substack{T \in  \mathcal H}} L( T, \mathcal D) 
&+ \hspace{0.15em} {\lambda_G \Vert \hspace{0.15em} \textrm{equivariant part of} \enspace T \hspace{0.15em} \Vert^2} \\
&+ \hspace{0.15em} {\lambda_\perp \Vert \hspace{0.15em} \textrm{non-equivariant part of} \enspace T \hspace{0.15em} \Vert^2}
\end{align*}
$$

Varying the scalar parameters $\lambda_G$ and $\lambda_\perp$ provides a continuous dial between more and less equivariant models. Increasing $\lambda_\perp$ penalises the non-equivariant component and pushes the model towards equivariance. Increasing $\lambda_G$ penalises the equivariant component and pushes the model away from equivariance.

<p align="center">
  <img class="center" src="./assets/nn_approx_inv.png" width="800"/>
</p>


**Highlights:**
- 🧠 Theoretically grounded approach to regularising models towards exact equivariance
- ♻️ Orthogonal decomposition into equivariant and non-equivariant components at the operator level
- 📈 Efficient computation of the projection in Fourier space

<details open><summary><b>Table of contents</b></summary>

- [Approximate Equivariance via Projections](#approximate-equivariance-via-projections)
  - [Group Averaging and Regularisation](#group-averaging-and-regularisation)
  - [Projection in Fourier Space](#projection-in-fourier-space)
- [Using this Repository](#using-this-repository)
- [Environment Setup](#environment-setup)
- [Organisation](#organisation)
- [Licence](#licence)
- [Citation](#citation)

</details>

## Approximate Equivariance via Projections 

### Group Averaging and Regularisation

The central question is how to measure the degree to which a model is equivariant. We use the projection operator

$$
\begin{align*}
P(T)(v) = \int_G R^{-1}(g) T( g \cdot v) \enspace \textrm{d} \mu(g)
\end{align*}
$$

which averages a function over the group orbit. A function $T$ is equivariant if and only if $T = P(T)$. Equivalently, $\Vert T - P(T) \Vert^2 = 0$. Thus, $\Vert T - P(T) \Vert^2 = 0$ provides a natural measure of non-equivariance.

We augment the task loss with penalties on the projected and residual components:

$$
\begin{align*}
\widehat T \in \arg\min_{\substack{T \in  \mathcal H}} L( T, \mathcal D) + {\lambda_G \hspace{0.15em} \Vert P(T) \Vert^2 + \lambda_\perp \hspace{0.15em} \Vert T - P(T) \Vert^2}.
\end{align*}
$$

Here, $P(T)$ is the equivariant component and $T - P(T)$ is the non-equivariant component.

### Projection in Fourier space

If the group $G$ is finite, the Haar integral becomes a finite sum:

$$
P(T)(v) = \frac{1}{|G|} \sum_G R^{-1}(g) T (g \cdot v)
$$

We use this form in the experiments from Section 4.3 of the paper, where we average over the group $p4$, consisting of rotations by multiples of $90^\circ$. 

For infinite groups, the projection is more involved. We make use of the fact that, under a suitable parameterisation, linear equivariant maps are block-diagonal in Fourier space. In this representation, the projection becomes an efficient masking and averaging operation. The procedure is visualised below. See Section 3 of the paper for details.

<p align="center">
  <img class="center" src="./assets/irreps_proj_sketch.png" width="800"/>
</p>


## Using this repository

This repository contains scripts to reproduce the experiments and plots from the paper. The experiments are organised section by section:

| Paper section | Experiment | Source folder |
| --- | --- | --- |
| Section 4.1 | Approximate equivariance for MLPs | `experiments/section_4_1_mlp` |
| Section 4.2 | Approximately equivariant dynamics models | `experiments/section_4_2_dynamics` |
| Section 4.4 | Partial escnn / learnable degree of equivariance | `experiments/section_4_4_partial_escnn` |

Start with [REPRODUCE.md](REPRODUCE.md) for environment setup, data requirements, and reproduction commands.

## Environment Setup

Create one shared environment for all experiments:

```bash
conda env create -f environment.yml
conda activate approximate-equivariance-projection
```

## Organisation

Each paper section is intentionally kept as a mostly self-contained experiment tree. This preserves the original entrypoints. Top-level scripts in `scripts/` wrap the most important reproduction commands.

In Sections 4.2 and 4.4, we used and adapted the code accompanying the papers [Approximately Equivariant Networks for Imperfectly Symmetric Dynamics](https://arxiv.org/abs/2201.11969) (Rui Wang*, Robin Walters* and Rose Yu, ICML 2022) and [A Probabilistic Approach to Learning the Degree of Equivariance in Steerable CNNs](https://arxiv.org/abs/2406.03946) (Lars Veefkind and Gabriele Cesa). If you find this code useful, please also cite their works!

## Licence

This project contains modified code originally copyrighted by Qualcomm Innovation Center, Inc in `experiments/section_4_4_partial_escnn`. The original Qualcomm code from the [partial-ecsnn](https://github.com/QUVA-Lab/partial-escnn) repository is redistributed under its original licence terms. Those terms are included in this repository in:

- `experiments/section_4_4_partial_escnn/LICENSE`

All original copyright notices, licence conditions, and warranty disclaimers have been retained where applicable.

Modifications and new code written for this project (all of `experiments/section_4_1_mlp`, modifications to `experiments/section_4_2_dynamics`) are licensed under the MIT Licence, unless otherwise stated. The MIT Licence text is included in `LICENCE`.

## Citation

If you use this work, please cite our paper:

```bash
@inproceedings{berndt2026approximate,
  title = {Approximate equivariance via projection-based regularisation},
  author = {Berndt, Torben and St{\"u}hmer, Jan},
  booktitle = {Forty-third International Conference on Machine Learning},
  year = {2026},
  url={https://arxiv.org/pdf/2601.05028}
}
```
