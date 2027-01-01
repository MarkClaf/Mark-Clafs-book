[Mark Claf's Book](../../../README.zh-CN.md) · [章节索引](../../README.zh-CN.md) · [English](../en/README.md)

# 第一章　二控制数与半数界

**Mark Claf**　·　2027 年 1 月 1 日

在最大割中，每个顶点至少有一半邻点在对侧。最小度为五时，任选一侧便能二控制全图。若两侧恰好等大，还能省下固定比例的顶点吗？

## 定理

一个点集若使集外每个顶点都至少有两个邻点在集内，就称为二控制集。记其最小大小为 $`\gamma_2(G)`$。

存在绝对常数 $`\varepsilon>0`$，使每个 $`n`$ 阶非空有限简单无向图 $`G`$ 都满足

```math
\delta(G)\ge 5 \quad\Longrightarrow\quad \gamma_2(G)\le \left(\frac{1}{2}-\varepsilon\right)n.
```

## 证明一 · [五个邻点与一枚骰子](five-neighbors-and-a-die.md)

五次掷骰，恰好命中一次与一次也未命中的概率相等。要把这个巧合用在图上，先须看清哪些邻点共用同一枚骰子。

[在线阅读](five-neighbors-and-a-die.md) · [下载 PDF](https://github.com/MarkClaf/Mark-Clafs-book/raw/refs/heads/main/chapters/01-two-domination/zh-CN/pdf/five-neighbors-and-a-die.zh-CN.pdf) · [LaTeX 源码](latex/five-neighbors-and-a-die-zh.tex)

## 证明二 · [两条边](two-edges.md)

沿着路和圈翻转颜色，每个新点平均至多带进两条割边。若能逼近半数界，最大割在极限下却至少要有每四点九条边。

[在线阅读](two-edges.md) · [下载 PDF](https://github.com/MarkClaf/Mark-Clafs-book/raw/refs/heads/main/chapters/01-two-domination/zh-CN/pdf/two-edges.zh-CN.pdf) · [LaTeX 源码](latex/two-edges-zh.tex)

---

[浏览源码](latex/README.md) · [下载本章 LaTeX 源码与插图](https://github.com/MarkClaf/Mark-Clafs-book/raw/refs/heads/main/chapters/01-two-domination/zh-CN/latex-zh-CN.zip)

## 作者附记
