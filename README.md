# Manuscripts in preparation

I am currently writing up these papers. Each entry links to the draft, its source files and the problem it addresses.

These are preliminary manuscripts. Their claims await independent verification.

## [Mixed off-diagonal Ramsey numbers](https://littleproposition.github.io/01-manuscripts-in-preparation/mixed-off-diagonal-ramsey/)

The draft gives the logarithmic exponent for multicolour Ramsey numbers r(s₁,…,sₖ,t) with fixed clique sizes, including r(3,4,t) and r(4,4,t).

For fixed $k\ge 1$ and $s_1,\ldots,s_k\ge 3$, put $S=\sum_i(s_i-2)$. The lower bound in the manuscript and the upper bound of He and Wigderson give $r(s_1,\ldots,s_k,t)=t^{S+1}/(\log t)^{S+o(1)}$.

Equivalently, for graphs $G_i$ on a common vertex set with $G_i$ containing no $K_{s_i}$, construct their union with a small independence number. The manuscript gives, for every fixed $\varepsilon>0$, the lower bound $\Omega_{\boldsymbol{s},\varepsilon}(t^{S+1}/(\log t)^{S+\varepsilon})$. In particular, $r(3,4,t)=t^4/(\log t)^{3+o(1)}$, $r(4,4,t)=t^5/(\log t)^{4+o(1)}$, and $r(3,4,5,t)=t^7/(\log t)^{6+o(1)}$. This draft uses the ordered flag digraph and an external compression theorem, and the project notes record subsequent stronger results.

[Article](https://littleproposition.github.io/01-manuscripts-in-preparation/mixed-off-diagonal-ramsey/) · [PDF](https://littleproposition.github.io/01-manuscripts-in-preparation/mixed-off-diagonal-ramsey/common_independent_sets_mixed_cliques.pdf) · [TeX](./mixed-off-diagonal-ramsey/common_independent_sets_mixed_cliques.tex) · [Notes](./mixed-off-diagonal-ramsey/README.md)

**Problem and background**  
[He and Wigderson, Multicolor Ramsey numbers via pseudorandom graphs, Appendix B (2020)](https://arxiv.org/abs/1910.06287v3)

**Keywords and related searches**  
Mixed off-diagonal Ramsey numbers; multicolour Ramsey numbers; multicolor Ramsey numbers; generalized Ramsey numbers; multicolour off-diagonal Ramsey theory; Ramsey numbers with different forbidden cliques; asymmetric Ramsey numbers; common independent sets in graphs with different forbidden cliques; common independent sets in K_s-free graphs; union of clique-free graphs; independence number of the union of K_s-free graphs; fixed small cliques; triangle-free graphs; K4-free graphs; K_r-free graphs; r(s1,...,sk,t); r(s1,s2,t); r(3,t); r(4,t); r(3,3,t); r(3,4,t); r(4,4,t); r(3,4,5,t); mixed three-colour Ramsey numbers; logarithmic exponent; sharp logarithmic Ramsey bounds; t^(S+1)/(log t)^(S+o(1)); He–Wigderson (He and Wigderson); *Multicolor Ramsey numbers via pseudorandom graphs* (arXiv:1910.06287); Bradač (Bradac), *Off-diagonal Ramsey numbers* (arXiv:2605.28793); ordered flag digraphs D*(s-1,q); projective flag graphs; pseudorandom graphs; projective geometry; Andrades–Campos–Morris; independent set counting; OpenAI SharpLogRamsey; selected-step theorem; orthogonal rectangles; rectangle occupancy; rectangle peeling; entropy compression; Shannon entropy; projection-closed covering families; SYnThesis-416 Off-Diagonal-Ramsey-Bounds; probabilistic combinatorics; extremal graph theory.

## [Induced edge spectra and the Erdős–McKay problem](https://littleproposition.github.io/01-manuscripts-in-preparation/induced-edge-spectrum/)

A proposed extension of the Kwan–Sah–Sauermann–Sawhney interval theorem to graphs whose largest clique and independent set have size at most δn.

For each $0<\varepsilon<1$, there is a $\delta>0$ such that every sufficiently large graph $G$ under this hypothesis realises all induced edge counts from $0$ to $\lfloor(1-\varepsilon)e(G)\rfloor$.

Writing $q(G)=\max\{\alpha(G),\omega(G)\}$, the claim in particular gives an initial interval of induced edge counts up to $(1-\varepsilon)e(G)$ for graph sequences with $q(G)=o(n)$. This is related to Alon–Krivelevich–Sudakov Conjecture 1.2, which asks for a proportional interval under the hypothesis $q(G)\le n/4$; the draft does not assert that particular linear-threshold case.

[Article](https://littleproposition.github.io/01-manuscripts-in-preparation/induced-edge-spectrum/) · [PDF](https://littleproposition.github.io/01-manuscripts-in-preparation/induced-edge-spectrum/main.pdf) · [TeX](./induced-edge-spectrum/main.tex) · [Notes](./induced-edge-spectrum/README.md)

**Problem and background**  
[Alon, Krivelevich and Sudakov, Induced subgraphs of prescribed size, Conjecture 1.2 (2003)](https://doi.org/10.1002/jgt.10117) · [Kwan, Sah, Sauermann and Sawhney, Anticoncentration in Ramsey graphs and a proof of the Erdős–McKay conjecture, Theorem 1.1 (2023)](https://arxiv.org/abs/2208.02874)

**Keywords and related searches**  
Induced edge spectrum; induced subgraphs of prescribed size; prescribed edge counts; distinct induced edge counts; distinct induced subgraph sizes; initial interval of induced edge counts; induced subgraph edge spectrum; induced subgraph sizes; intervals in induced subgraph densities; homogeneous sets; Ramsey graphs; C-Ramsey graphs; Ramsey-type graphs; independence number; clique number; max{alpha(G),omega(G)}=o(n); small linear homogeneous sets; (1-epsilon)e(G); Erdős–McKay conjecture (Erdos-McKay); Alon–Krivelevich–Sudakov conjecture (AKS Conjecture 1.2, 2003); *Induced subgraphs of prescribed size*; Kwan–Sah–Sauermann–Sawhney (KSSS), *Anticoncentration in Ramsey graphs and a proof of the Erdős–McKay conjecture* (arXiv:2208.02874, Theorem 1.1); near-full interval theorem; graph containers; homogeneous-set exchanges; anticoncentration; anti-concentration; quadratic polynomials in independent random variables; probabilistic method; graph Ramsey theory; extremal combinatorics.


## [On the asymptotic extremal number of vertex-disjoint cycles of consecutive even lengths](./verstraete-disjoint-even-cycles/)

Let $f_k(n)$ be the maximum number of edges in an $n$-vertex graph containing no $k$ pairwise vertex-disjoint cycles of lengths $2\ell,2\ell+2,\ldots,2\ell+2k-2$, where $\ell\ge2$. For every fixed $k\ge2$, the draft proposes the asymptotically sharp formula $f_k(n)=\left(k(k+3)/2-1+o_k(1)\right)n$. In particular the proposed leading coefficients for $k=2,3,4,5$ are $4,8,13,19$.

The lower bound is established by a clique of size $k(k+3)/2-1$ joined to an independent set with one additional edge. The manuscript presents a conditional upper-bound argument with the matching coefficient, using short-cycle estimates, a small exceptional set, repeatable prescribed-endpoint paths, and weighted edge budgets. The short-cycle and weighted lemmas remain to be independently verified. If confirmed, the formula strengthens the sufficiently-large-order version of Verstraëte's 2002 conjecture.

[PDF](./verstraete-disjoint-even-cycles/main.pdf) · [TeX](./verstraete-disjoint-even-cycles/main.tex) · [Notes](./verstraete-disjoint-even-cycles/README.md)

**Problem and background**  
[Verstraëte, A Note on Vertex-Disjoint Cycles, Conjecture 5 (2002)](https://doi.org/10.1017/S0963548301004904) · [Gao and Ma, A Conjecture of Verstraëte on Vertex-Disjoint Cycles (2020)](https://doi.org/10.1137/19M1267738) · [Gao–Li–Ma–Xie (2024)](https://doi.org/10.1002/jgt.23074)

**Keywords and related searches**  
Verstraëte conjecture (Verstraete conjecture); Jacques Verstraëte; *A Note on Vertex-Disjoint Cycles* (2002), Conjecture 5; Jun Gao and Jie Ma, *A Conjecture of Verstraëte on Vertex-Disjoint Cycles* (2020), arXiv:1906.03206, Theorem 2 and Theorem 8; Häggkvist–Scott question; vertex-disjoint cycles; disjoint even cycles; k consecutive even cycle lengths; consecutive even cycles; cycle packing; pairwise vertex-disjoint cycles; consecutive cycle lengths; extremal function f_k(n); Turán number of disjoint unions of cycles; average degree threshold (k+1)(k+2); asymptotic extremal coefficient k(k+3)/2−1; f_2(n)=(4+o(1))n; f_3(n)=(8+o(1))n; Gao–Li–Ma–Xie; Chen–Liu–Wang–Wei–Yang; Erdős–Gallai theorem; short consecutive even cycles; exceptional set; repeatable paths; prescribed-endpoint paths; sublinear expansion; finite enumeration; graph theory; extremal graph theory; 顶点不交连续偶圈.

---

**Manuscripts in preparation** · [Complete results](https://github.com/LittleProposition/02-complete-results) · [Partial results](https://github.com/LittleProposition/03-partial-results)
