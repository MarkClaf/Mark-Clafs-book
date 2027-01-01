[Mark Claf's Book](../../../README.md)  /  [Chapter 1 · Two-Domination and the Half Bound](README.md)  ·  [简体中文](../zh-CN/two-edges.md)

# Two Edges

**Mark Claf** · 1 January 2027 · Combinatorial proof

[View PDF](pdf/two-edges.en.pdf) · [Download PDF](https://github.com/MarkClaf/Mark-Clafs-book/raw/refs/heads/main/chapters/01-two-domination/en/pdf/two-edges.en.pdf) · [LaTeX source](latex/two-edges-en.tex)

> If the half bound for $`2`$-domination were asymptotically sharp at minimum degree five, a maximum cut in a sparsest such sequence would have at least $`9/4`$ edges per vertex in the limit. Reversing colors along paths and cycles leaves room for only two.

In a finite simple undirected graph $`G`$, a set *$`2`$-dominates* if each vertex outside it has at least two neighbors in it. Write $`\gamma_2(G)`$ for its minimum possible size.

**Theorem.** *For some absolute $`\varepsilon>0`$, every such graph of order $`n>0`$ satisfies*

```math
\delta(G)\ge 5\quad\Longrightarrow\quad
\gamma_2(G)\le \bigl(\frac{1}{2}-\varepsilon\bigr)n .
```

**Proof.** Color the two sides of a maximum cut. Neighbors of the other color are *cross-neighbors*, those of the same color *supports*. Each vertex has at least three cross-neighbors, or reversing its color would enlarge the cut. Thus either side $`2`$-dominates $`G`$.

Suppose $`\gamma_2(G)/n\to 1/2`$. Choose such a sequence with the least limiting value of $`m/n`$, where $`m=|E(G)|`$. Keeping the union of five edges chosen at each vertex gives $`m\le 5n`$ without decreasing $`\gamma_2`$. We can thus take a convergent subsequence, then attain the infimum by a diagonal choice. Disjoint copies let us take $`n\to\infty`$.

Call $`o(n)`$ vertices or edges *few*. We claim that *deleting few vertices removes few edges*. Otherwise, along a subsequence, some $`S`$ of size $`o(n)`$ meets $`t\ge cn`$ edges, $`c>0`$. Index copies of $`G-S`$ by five-bit strings. For a vertex short of degree five by $`r`$, join copies whose labels differ in just one of the first $`r`$ positions. The total deficit per copy is at most $`t`$. Each new edge fills two units, so we add at most $`t/2`$ edges per copy on average.

Restrict a $`2`$-dominating set of the new graph $`G'`$ to any copy and restore $`S`$. This $`2`$-dominates $`G`$, since each vertex can replace its new neighbors by distinct neighbors in $`S`$. Hence

```math
\frac{\gamma_2(G')}{|V(G')|}\ge\frac{\gamma_2(G)-|S|}{n-|S|},
\qquad
\frac{|E(G')|}{|V(G')|}\le\frac{m-t/2}{n-|S|}.
```

The first ratio still tends to one half, but the second has a smaller subsequential limit, a contradiction. Thus a fixed-radius neighborhood of few vertices is still small.

## The balance of the two colors

Fix some vertices and call the others *free*. In an *admissible* coloring, with few exceptions, fixed vertices have at least two fixed cross-neighbors and free vertices at least three cross-neighbors. Balance needs only two cross-neighbors at almost every vertex. Adding the exceptions to either class gives a $`2`$-dominating set, so both classes have size $`n/2+o(n)`$.

Almost every free vertex has at most one support, hence at least four cross-neighbors. Indeed, reverse a vertex with at least two supports. It now has at least two cross-neighbors, other free vertices lose at most one, and fixed vertices rely on each other.

Almost every free vertex has at most two supported free cross-neighbors. Among three such neighbors, two would be nonadjacent, since each has at most one support. Reverse both and the center. Each end sees the center and its old support across the cut. The center sees both ends, and other free vertices lose at most two cross-neighbors.

For either move, avoid the radius-two neighborhood of all exceptions, including those to the first support bound when using the second move. If a positive fraction of centers worked, at least half would enlarge the same class. Choose a maximal set of these centers at mutual distance at least five. Their radius-four balls cover all candidates of that kind. Thus linearly many simultaneous moves would enlarge the same class by one each, contradicting balance.

## How many edges cross the cut?

In the original cut graph $`H`$, with no vertices fixed, all $`n_4`$ vertices of degree four have supports. Almost every vertex sees at most two of them in $`H`$. The exceptions meet few edges. Thus

```math
4n_4\le 2n+o(n),\qquad
2e(H)\ge 5n-n_4-o(n),\qquad
e(H)\ge \frac{9}{4} n-o(n).
```

## Two edges per new vertex

Write $`e_H(Z)`$ for the number of edges of $`H`$ inside $`Z`$. Reverse the original colors on $`Z`$ and fix these vertices. Require an admissible coloring and $`e_H(Z)\le 2|Z|`$. The empty set qualifies. Allowing subsequences, maximize the limit of $`|Z|/n`$ by a diagonal choice.

Put $`R=V(G)\setminus Z`$ and $`F=H[R]`$. If $`R`$ were small, we would have $`e(H)\le 2n+o(n)`$. Thus $`R`$ has positive density. Each original cut edge from $`R`$ to $`Z`$ now gives its free end a support. Almost every vertex in $`R`$ therefore has at most one such edge. Since it originally had at least four cross-neighbors, it has degree at least three in $`F`$.

Let $`T\subseteq R`$ avoid these exceptions and induce a disjoint union of paths and cycles in $`F`$. There is at most one edge per vertex on average within $`T`$, and at most one back to $`Z`$. Hence

```math
e_H(Z\cup T)-e_H(Z)
=\underbrace{e_F(T)}_{\le\,|T|}+
\underbrace{e_H(T,Z)}_{\le\,|T|}\le 2|T|.
```

Reverse and fix $`T`$. Except at path ends, each new fixed vertex has two fixed cross-neighbors along its path or cycle. If there are few ends and almost all remaining free vertices keep three cross-neighbors, maximality forces $`|T|=o(n)`$.

## Cycles and paths in the remainder

Cycles of bounded length in $`F`$ cover few vertices. Otherwise order cycles by length, breaking ties by the number of unsupported vertices. Take the first type covering a positive fraction of the graph along some subsequence. Avoiding bounded neighborhoods of earlier types and local exceptions still leaves a positive fraction covered. Each surviving cycle is chordless.

If an outside vertex $`x`$ meets the cycle twice, the shorter arc gives a shorter cycle unless the length is four, since $`F`$ is bipartite. On a four-cycle $`x`$ loses at most two cross-neighbors. If fewer than three remain, $`x`$ currently has four and hence a support. It shares two cross-neighbors with the two vertices of its color on the cycle. At most two of these three vertices are supported. Replacing an unsupported one by $`x`$ gives an earlier type, a contradiction.

Take a maximal family of the surviving cycles at pairwise distance at least three in $`F`$. A bounded neighborhood of their union $`T`$ covers all candidates, so $`T`$ has positive density. Each outside vertex meets at most one cycle. We may therefore reverse and fix $`T`$, a contradiction.

Let $`L\to\infty`$ so slowly that cycles of length at most $`L+1`$ cover few vertices. Avoid these and the exceptions. Take a maximal family of paths on $`L`$ vertices at mutual distance at least three in $`F`$. A chord or two contacts from outside would create a short cycle. Each remaining vertex thus loses at most one cross-neighbor. There are at most $`2n/L`$ ends, so we may reverse and fix the union $`T`$ of the paths. Hence $`|T|=o(n)`$.

Delete the avoided vertices and the radius-two neighborhood of $`T`$. No path on $`L`$ vertices remains, and there is no shorter cycle. We have lost only $`o(n)`$ edges to obtain a forest. Thus

```math
\frac{3}{2} |R|-o(n)\le e(F)\le |R|+o(n),
```

contradicting the positive density of $`R`$. ◻

---

[Chapter 1](README.md) · [Other proof · Five Neighbors and a Die](five-neighbors-and-a-die.md)

*AI tools assisted in developing and checking the proof and in preparing the manuscript.*
