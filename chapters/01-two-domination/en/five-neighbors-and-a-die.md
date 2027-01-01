[Mark Claf's Book](../../../README.md)  /  [Chapter 1 · Two-Domination and the Half Bound](README.md)  ·  [简体中文](../zh-CN/five-neighbors-and-a-die.md)

# Five Neighbors and a Die

**Mark Claf** · 1 January 2027 · Probabilistic proof

[View PDF](pdf/five-neighbors-and-a-die.en.pdf) · [Download PDF](https://github.com/MarkClaf/Mark-Clafs-book/raw/refs/heads/main/chapters/01-two-domination/en/pdf/five-neighbors-and-a-die.en.pdf) · [LaTeX source](latex/five-neighbors-and-a-die-en.tex) · [Vector figure](latex/exchanges.pdf)

> In five rolls of a fair die, the face marked $`1`$ is just as likely to appear once as to stay hidden. We use this symmetry to thin out each side of a maximum cut and prove a uniform gap below one half for the $`2`$-domination ratio in graphs of minimum degree at least five.

In a finite simple undirected graph $`G`$, a set *$`2`$-dominates* if each vertex outside it has at least two neighbors in it. Write $`\gamma_2(G)`$ for its minimum possible size.

**Theorem.** *For some absolute $`\varepsilon>0`$, every such graph of order $`n>0`$ satisfies*

```math
\delta(G)\ge5 \quad\Longrightarrow\quad
\gamma_2(G)\le \bigl(\frac{1}{2}-\varepsilon\bigr)n .
```

**Proof.** Take a maximum cut $`(A,B)`$. Call a neighbor across the cut a *cross-neighbor*. At least half the neighbors of every vertex lie across the cut, for otherwise moving it would increase the cut. Thus every vertex has at least three cross-neighbors, and either side $`2`$-dominates $`G`$.

Start with all of $`A`$. If we add random vertices of $`B`$, we may delete vertices of $`A`$ that see two new neighbors, then repair any loss of domination on $`B`$. The danger is that a single roll might cost a vertex several of its neighbors at once. How much overlap can there be?

## When both sides are nearly optimal

Suppose $`\gamma_2(G)/n\to 1/2`$. Choose such a sequence with the least limiting value of $`m/n`$, where $`m=|E(G)|`$. Keeping the union of five edges chosen at each vertex gives $`m\le 5n`$ without decreasing $`\gamma_2`$. We can thus take a convergent subsequence, then attain the infimum by a diagonal choice. Disjoint copies let us take $`n\to\infty`$.

Call $`o(n)`$ vertices or edges *few*. We claim that *deleting few vertices removes few edges*. Otherwise, along a subsequence, some $`S`$ of size $`o(n)`$ meets $`t\ge cn`$ edges, $`c>0`$. Index copies of $`G-S`$ by five-bit strings. For a vertex short of degree five by $`r`$, join copies whose labels differ in just one of the first $`r`$ positions. The total deficit per copy is at most $`t`$. Each new edge fills two units, so we add at most $`t/2`$ edges per copy on average.

Restrict a $`2`$-dominating set of the new graph $`G'`$ to any copy and restore $`S`$. This $`2`$-dominates $`G`$, since each vertex can replace its new neighbors by distinct neighbors in $`S`$. Hence

```math
\frac{\gamma_2(G')}{|V(G')|}\ge\frac{\gamma_2(G)-|S|}{n-|S|},
\qquad
\frac{|E(G')|}{|V(G')|}\le\frac{m-t/2}{n-|S|}.
```

The first ratio still tends to one half, but the second has a smaller subsequential limit, a contradiction. Thus a fixed-radius neighborhood of few vertices is still small.

## Can we save a vertex locally?

Call $`b`$ *exceptional* if we can turn at least one side into a smaller $`2`$-dominating set by changing membership only in the ball of radius five about $`b`$.

Take a maximal family of such balls that remain disjoint when their radii increase to six. Changes starting from the same side can be made simultaneously, since each closed neighborhood meets at most one region of change. The number of balls is therefore at most

```math
(|A|-\gamma_2(G))+(|B|-\gamma_2(G))=n-2\gamma_2(G)=o(n).
```

Every exceptional vertex lies within distance twelve of a chosen center. Hence there are few exceptional vertices. Fix a nonexceptional vertex $`b`$.

## A common edge for the four-cycles

Within distance five of $`b`$, each vertex has at most one neighbor on its own side. Otherwise we could delete it from that side alone, leaving every vertex opposite with at least two selected neighbors. Call adjacent vertices on the same side *partners*. A vertex with a partner has at least four cross-neighbors, and one without a partner has at least five.

**Partners.** Suppose $`a`$ is within distance three of $`b`$. If two cross-neighbors of $`a`$ have partners, they must be partners of each other. Otherwise add $`a`$ and delete the two. Each sees its partner and $`a`$, while every other affected vertex opposite loses at most two of at least four cross-neighbors. In particular, at most two cross-neighbors of $`a`$ have partners.

**Common neighbors.** Suppose $`a`$ is within distance two of $`b`$. It shares at most two cross-neighbors with any other vertex. Indeed, try deleting three shared cross-neighbors. Any vertex opposite now left with fewer than two selected neighbors must have a partner, have had exactly four cross-neighbors, and be adjacent to all three deleted vertices. Looking from any one of the three, we see by the preceding paragraph that there are at most two such vertices. Add them all, making up the number to two from the original two centers. Each deleted vertex sees both additions. Again we have saved one vertex.

Consequently, *if we add such an $`a`$ and delete only cross-neighbors of $`a`$, we need check only the deleted vertices themselves*. Every other vertex opposite loses at most two neighbors.

**Shared rolls.** Among the cross-neighbors of $`b`$ without partners, mark the pair $`uv`$ if $`u`$ and $`v`$ share a second cross-neighbor $`c`$. This gives a four-cycle $`bucvb`$. If even one pair is marked, no cross-neighbor of $`b`$ can have a partner. Otherwise add $`b,c`$ and delete $`u,v`$ and a cross-neighbor with a partner. The latter still sees its partner and $`b`$. The same argument applies to $`c`$, which is only two steps from $`b`$.

Any two marked pairs meet. For disjoint pairs $`uv,wz`$, adding $`b`$ and their two other centers would let us delete all four ends. Now if $`uv,uw`$ are marked, the only pair meeting both but missing $`u`$ is $`vw`$. To rule out this triangle we turn the exchange around.

![Two exchanges, deleting solid vertices and adding open vertices](../exchanges.svg)

In each drawing delete the four solid vertices and add the three open ones.

The three centers $`c_{uv},c_{uw},c_{vw}`$ are distinct, since otherwise one of them would share three cross-neighbors with $`b`$. Add $`u,v,w`$ and delete $`b`$ and the three centers. Each deleted vertex sees at least two of the additions. Every cross-neighbor of a deleted vertex is without a partner and so had at least five cross-neighbors. To be left with fewer than two, it must meet all four deleted vertices. But $`b`$ and $`c_{uv}`$ already share $`u,v`$ and cannot share a third cross-neighbor.

Thus, if any pairs are marked, they have a common vertex $`u`$. All the corresponding four-cycles pass through one edge $`bu`$. *Set $`u`$ aside, and the remaining cross-neighbors use disjoint sets of rolls away from $`b`$.*

## Try each side in turn

Select one side. Roll independently at each vertex opposite, adding it on a $`1`$, called a *hit*. Designate the neighbors and decide which to set aside before rolling.

Why six faces? In five rolls there are $`5^5`$ ways to miss every time and $`5\cdot5^4`$ ways to hit exactly once. So the probability of at least two hits is

```math
q=1-2\left(\frac{5}{6}\right)^5=\frac{763}{3888},
\qquad \frac{29}{150}\lt q\lt\frac{1}{5} .
```

**Deletions.** In the graph induced by the starting side, give each isolated vertex five designated cross-neighbors. Delete it if at least two are hit. This has probability $`q`$.

On each isolated edge, if either end sees a hit, delete one such end and keep its partner. Unless both ends are exceptional they have at least $`4+4-2=6`$ distinct cross-neighbors between them. Just five give an average deletion probability per end of at least

```math
\frac{1}{2}\left[1-\left(\frac{5}{6}\right)^5\right]=\frac{1+q}{4}.
```

Leave larger components intact. Each deleted vertex sees two selected neighbors. Add all unselected vertices opposite that see fewer than two. The resulting set $`2`$-dominates $`G`$.

**Repairs.** Condition on a miss at a nonexceptional vertex $`b`$ opposite. Designate $`s=5`$ of its cross-neighbors if it has no partner, and $`s=4`$ otherwise. For $`b`$ to need repair, at least $`s-1`$ of these must have been deleted.

If any of the designated vertices have partners, set all such vertices aside. There are at most two, at most one is deleted, and the remaining vertices contain no marked pair. If none have partners, set aside the common vertex of the marked pairs among them, or any one vertex if there are no such pairs.

Either way we overlook at most one deletion. At least $`s-2`$ of the at most $`s-1`$ remaining vertices must be deleted. Given the miss at $`b`$, their deletions depend on disjoint sets of rolls. They are independent, each with probability at most $`q`$, since a forced miss can only hurt. A union bound gives

```math
\Pr(b\text{ needs repair}\mid b\text{ missed})\le
\binom{s-1}{s-2}q^{s-2}=(s-1)q^{s-2}.
```

**The saving.** Repeat with the sides interchanged. Each vertex has one chance to be deleted and one to be added. Counting both hits and repairs, we obtain from $`q<1/5`$

```math
\text{without a partner}\qquad \Pr(\text{added})\lt \frac{1}{6}+\frac{5}{6}\cdot\frac{4}{5^3}=\frac{29}{150}\lt q,
```

```math
\text{with a partner}\qquad \Pr(\text{added})\lt \frac{1}{6}+\frac{5}{6}\cdot\frac{3}{5^2}=\frac{4}{15}\lt \frac{1+q}{4}.
```

Any vertex with two same-side neighbors is exceptional. Thus same-side components meeting exceptions cover only those vertices and some of their neighbors. The remaining isolated vertices and edges save at least a fixed $`a>0`$ per vertex on average. The expected total size is at most $`n-an+o(n)`$, contradicting the lower bound $`2\gamma_2(G)=n-o(n)`$. ◻

**Why five is sharp.** Join two copies of $`K_4`$ by a perfect matching. Two vertices per copy suffice. Neither copy can be empty of selected vertices. Any three that work must split $`1+2`$. The three unselected vertices in the first copy would all need their matches, but only two of those can be selected.

---

[Chapter 1](README.md) · [Other proof · Two Edges](two-edges.md)

*AI tools assisted in developing and checking the proof and in preparing the manuscript.*
