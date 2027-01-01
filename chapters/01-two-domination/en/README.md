[Mark Claf's Book](../../../README.md) · [Contents](../../README.md) · [简体中文](../zh-CN/README.md)

# Chapter 1 · Two-Domination and the Half Bound

**Mark Claf** · 1 January 2027

In a maximum cut, at least half of each vertex’s neighbors lie across the cut. At minimum degree five, either side already $`2`$-dominates the graph. Even if the sides are equal, can we still save a fixed fraction of the vertices?

## Theorem

A set of vertices is $`2`$-dominating if every vertex outside it has at least two neighbors in it. Write $`\gamma_2(G)`$ for the least size of such a set.

There is an absolute constant $`\varepsilon>0`$ such that every nonempty finite simple undirected graph $`G`$ of order $`n`$ satisfies

```math
\delta(G)\ge 5 \quad\Longrightarrow\quad \gamma_2(G)\le \left(\frac{1}{2}-\varepsilon\right)n.
```

## Proof 1 · [Five Neighbors and a Die](five-neighbors-and-a-die.md)

In five rolls, one hit is as likely as none. To use this coincidence on a graph, we first have to see which neighbors share a roll.

[Read online](five-neighbors-and-a-die.md) · [Download PDF](https://github.com/MarkClaf/Mark-Clafs-book/raw/refs/heads/main/chapters/01-two-domination/en/pdf/five-neighbors-and-a-die.en.pdf) · [LaTeX source](latex/five-neighbors-and-a-die-en.tex)

## Proof 2 · [Two Edges](two-edges.md)

Reversing a path or cycle accounts for at most two cut edges per new vertex on average. A sequence approaching the half bound would force at least nine edges for every four vertices in the limit.

[Read online](two-edges.md) · [Download PDF](https://github.com/MarkClaf/Mark-Clafs-book/raw/refs/heads/main/chapters/01-two-domination/en/pdf/two-edges.en.pdf) · [LaTeX source](latex/two-edges-en.tex)

---

[Browse source](latex/README.md) · [Download LaTeX sources and figure](https://github.com/MarkClaf/Mark-Clafs-book/raw/refs/heads/main/chapters/01-two-domination/en/latex-en.zip)

## Author’s Note
