# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Erdős and Graham’s conjecture on the positive lower density of endpoints requiring six factorials

## Original statement

    Do there exist a real number $\varepsilon>0$ and a positive integer $N$ such that $D_6(n)>\varepsilon n$ for every integer $n\ge N$?

## Source or original work

    Paul Erdős and Ronald L. Graham, On products of factorials, 1976, pp. 341 and 353–354. This is the positive lower density question in Erdős Problem 374.

## Definitions and assumptions

    All factorial arguments are positive integers. For $m\in\mathbb{Z}_{>0}$, a $j$-factor representation, with $j\ge 2$, consists of $1\le a_1<\cdots<a_j=m$ and an integer $y\ge 0$ such that $\prod_{i=1}^{j}a_i!=y^2$. For $k\ge 2$, write $D_k$ for the set of endpoints that admit a $k$-factor representation and admit none with $2\le j<k$. Write $D_k(n)=\lvert D_k\cap\{1,\ldots,n\}\rvert$, with $n$ a positive integer.

## Source attribution

Authors: Paul Erdős, Ronald L. Graham

Location: On products of factorials, p. 341, Products which are squares, and p. 354, opening conjecture following the Six factors subsection and Fact 14 on p. 353.

Erdős and Graham gave the six-factor construction, the fixed-cofactor theorem, and the least member. Rafik Zeraoulia strengthened the fixed-cofactor lower bound. Jonathan S. Hartley and Matthew A. Olson, and independently Fedir Yudin, give proofs of positive lower density.

Previous manuscript commit: `52af74a556babf9ea14547a466ec8cfdac30df00`

## 中文题名

埃尔德什和格雷厄姆关于恰需六个阶乘的端点有正下密度的猜想

## 中文题面

是否存在实数 $\varepsilon>0$ 和正整数 $N$，使每个整数 $n\ge N$ 都满足 $D_6(n)>\varepsilon n$？

## 中文假设

阶乘的自变量都是正整数。给定 $m\in\mathbb{Z}_{>0}$ 和 $j\ge 2$，若存在 $1\le a_1<\cdots<a_j=m$ 及非负整数 $y$，使 $\prod_{i=1}^{j}a_i!=y^2$，就称它们为一个 $j$ 项表示。对于 $k\ge 2$，令 $D_k$ 为存在 $k$ 项表示、且对所有 $2\le j<k$ 都不存在 $j$ 项表示的端点集合。记 $D_k(n)=\lvert D_k\cap\{1,\ldots,n\}\rvert$，其中 $n$ 为正整数。

## 中文来源说明

保罗·埃尔德什、罗纳德·L·格雷厄姆，《论阶乘的乘积》，1976 年，第 341 页及第 353–354 页。对应埃尔德什问题第 374 题中的正下密度问。

## Mathematical value

A precise asymptotic lower bound tests whether a positive proportion of endpoints require the full six factors in the Erdős–Graham construction. Its quantifiers let a formal solution verify a uniform eventual bound or a formal disproof verify arbitrarily large failures for every positive coefficient.

## 中文价值说明

明确的渐近下界检验是否有正比例的端点必须用满六项。固定这些量词后，形式化解答可验证统一的最终下界，形式化否证则可验证每个正系数都在任意大的截点失效。
