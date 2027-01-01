[第一章　二控制数与半数界](../README.md) · [English](../../en/latex/README.md)

# LaTeX 源码

[下载两篇源码和矢量插图](https://github.com/MarkClaf/Mark-Clafs-book/raw/refs/heads/main/chapters/01-two-domination/zh-CN/latex-zh-CN.zip)

- [五个邻点与一枚骰子](five-neighbors-and-a-die-zh.tex) · [在线阅读](../five-neighbors-and-a-die.md)
- [两条边](two-edges-zh.tex) · [在线阅读](../two-edges.md)

在同一目录中保留第一篇所需的 [矢量插图](exchanges.pdf)。图中标记由 LaTeX 排印。两篇稿件均使用 XeLaTeX 编译，每条命令各运行两遍。

```sh
xelatex five-neighbors-and-a-die-zh.tex
xelatex two-edges-zh.tex
```

中文排版优先使用完整的华文宋体、华文中宋、华文楷体和黑体组合，其次使用 TeX Live 的 Fandol 字体，再次使用 Noto Serif/Sans CJK SC 字体。请确保至少安装其中一组字体及 XeLaTeX、fontspec、amsmath、amssymb、graphicx、geometry、xcolor 和 hyperref。
