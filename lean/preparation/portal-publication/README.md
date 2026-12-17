# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Cohen–Lenstra heuristics for imaginary quadratic class groups

## Original statement

    For every odd prime $p$ and every finite abelian $p$-group $G$, is the following limit formula true?
    
    $$\lim_{X\to\infty}\frac{\#\{D\in\mathcal{D}_X : C_D[p^\infty]\cong G\}}{\#\mathcal{D}_X}=\frac{\prod_{k=1}^\infty (1-p^{-k})}{|\operatorname{Aut}(G)|}.$$
    
    Here $|\operatorname{Aut}(G)|$ denotes the order of the automorphism group of $G$.

## Source or original work

    Cohen and Lenstra (1984). Section 2, p. 34, notation for the Euler factors. Example 5.9(i), p. 46. Fundamental Assumption 8.1(1), p. 54, and Section 9.I, (C3), p. 56. Cohen (1993). Section 5.10.1, Conjecture 5.10.1(3), p. 296 of the third, corrected printing.

## Definitions and assumptions

    For a positive integer $X$, let $\mathcal{D}_X$ be the set of fundamental discriminants $D$ of imaginary quadratic fields with $D<0,\ |D|\le X$. Each discriminant represents one field $K_D=\mathbb{Q}(\sqrt D)$. Write $C_D=\operatorname{Cl}(\mathcal O_{K_D})$ for the ordinary ideal class group of its ring of integers and $C_D[p^\infty]$ for its $p$-primary subgroup (equivalently, its Sylow $p$-subgroup). The trivial group is included among the choices of $G$. The unit group has rank zero.
