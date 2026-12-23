# Intervals in the induced edge spectrum of a graph

[Read the article summary](https://littleproposition.github.io/01-manuscripts-in-preparation/induced-edge-spectrum/)

[Read the PDF](https://littleproposition.github.io/01-manuscripts-in-preparation/induced-edge-spectrum/main.pdf) · [Read the LaTeX manuscript](./main.tex)

This preliminary manuscript awaits independent verification.

## Original problem

How small must the largest homogeneous set of a graph be to guarantee that induced subgraphs realise every edge count up to a fixed fraction of the total? Kwan, Sah, Sauermann and Sawhney proved a near-full interval theorem for logarithmic homogeneous sets. Can one allow a small linear bound?

- [Alon, Krivelevich and Sudakov, Induced subgraphs of prescribed size, Conjecture 1.2 (2003)](https://doi.org/10.1002/jgt.10117)
- [Kwan, Sah, Sauermann and Sawhney, Anticoncentration in Ramsey graphs and a proof of the Erdős–McKay conjecture, Theorem 1.1 (2023)](https://arxiv.org/abs/2208.02874)

## Main result

Let $q(G)=\max\{\alpha(G),\omega(G)\}$ and let $\mathcal{E}(G)$ be the set of edge counts of induced subgraphs of $G$.

For each $0<\varepsilon<1$, there are $\delta>0$ and $n_0$ such that every graph $G$ on $n\ge n_0$ vertices with $q(G)\le\delta n$ satisfies

$$
[0,\lfloor(1-\varepsilon)e(G)\rfloor]\cap\mathbb{Z}\subseteq\mathcal{E}(G).
$$

Equivalently, the conclusion holds for every fixed $\varepsilon>0$ along graph sequences with $q(G)=o(n)$.

## Scope

Conjecture 1.2 of Alon, Krivelevich and Sudakov asks for an initial interval of length proportional to e(G) under the specific bound max{α(G), ω(G)} ≤ n/4.

## Proof method

The proof combines graph containers, exchanges on homogeneous sets and local estimates for quadratic polynomials in independent random variables.

## Keywords

Induced subgraphs; prescribed edge counts; Ramsey theory; anticoncentration.

## AI declaration

This work was completed by GPT-6.2.
