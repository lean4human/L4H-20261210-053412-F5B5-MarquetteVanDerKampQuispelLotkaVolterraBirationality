# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Marquette–van der Kamp–Quispel conjecture on birational Lotka–Volterra coordinates

## Original statement

    For $1\le k\le m$, define the forward Lotka–Volterra first integrals by
    
    $$
    F_k=
    \begin{cases}
    S_{2k-1}\displaystyle\prod_{s=k}^{m-1}\frac{x_{2s+1}}{x_{2s}}, & n=2m-1,\\[6pt]
    S_{2k}\displaystyle\prod_{s=k}^{m-1}\frac{x_{2s+2}}{x_{2s+1}}, & n=2m.
    \end{cases}
    $$
    
    Put $G_k=\iota(F_k)$, where $\iota$ is the $F$-automorphism of $K$ given by $\iota(x_i)=x_{n+1-i}$. The conjecture is that the following field equalities hold in the respective parities.
    
    $$
    \begin{cases}
    F\bigl(F_1,\ldots,F_m,(G_k)_{2\le k\le m-1},x_n\bigr)=K, & n=2m-1,\\[4pt]
    F\bigl(F_1,\ldots,F_m,(G_k)_{1\le k\le m-1},x_n\bigr)=K, & n=2m.
    \end{cases}
    $$
    
    Equivalently, the change of variables from $x_1,\ldots,x_n$ to the listed $n-1$ integrals and $x_n$ is birational. A reversed-integral index range with no indices contributes no entries.

## Source or original work

    Ian Marquette, Peter H. van der Kamp, and G.R.W. Quispel, Subalgebras of integrals, commutants, and superintegrable deformations of Lotka–Volterra systems, arXiv:2602.17945v1 (2026). Appendix A, opening conjecture (p. 19), also stated in the final paragraph of §2 (p. 5). The integrals are defined in §3 (pp. 5–6), with the lists in Proposition 8 (p. 6) and Appendix A.1–A.2 (pp. 19–20).

## Definitions and assumptions

    Let $n\ge 2$ be an integer and $F$ any field of characteristic zero. Let $x_1,\ldots,x_n$ be algebraically independent indeterminates over $F$, and set $K=F(x_1,\ldots,x_n)$, $m=\lfloor(n+1)/2\rfloor$, and $S_j=\sum_{\ell=1}^j x_\ell$ for $0\le j\le n$. Empty sums are zero and empty products are one.
