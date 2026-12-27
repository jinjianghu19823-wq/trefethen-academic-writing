# 首轮独立编辑回稿

下列是虚构教学输入的实际回稿，按题号重排，统一了 Markdown 标题和空行。08 保留未满足语言偏好的首次结果。结构、判据及后续核验见 [实测记录](evaluation_results.md)。各题原始材料见 [留出输入](test_cases.md)。

## 01

Let \(T>0\), \(a\in\mathbb R\), and \(b\in C([0,T];\mathbb R)\). Suppose that \(y\in C^1([0,T];\mathbb R)\) satisfies
\[
y'(t)\le ay(t)+b(t),\qquad 0\le t\le T.
\]
To eliminate \(y\) from the right-hand side, we seek a positive factor that turns \(y'(t)-ay(t)\) into the derivative of a product. Since \((e^{-at})'=-ae^{-at}\), we set \(w(t)=e^{-at}y(t)\). Then
\[
w'(t)=e^{-at}\bigl(y'(t)-ay(t)\bigr)\le e^{-at}b(t).
\]
Integrating from \(0\) to \(t\) and using \(w(0)=y(0)\), we obtain
\[
y(t)\le e^{at}\left(y(0)+\int_0^t e^{-as}b(s)\,ds\right),
\qquad 0\le t\le T.
\]

## 02

We contract a third-order tensor in Tucker form along mode 2 with each vector in a stream, keeping the core and factor matrices fixed. We project each incoming vector onto the orthonormal columns of the second factor and contract the core with the resulting coordinates. Each output matrix remains in factored form, with no rank truncation. In exact arithmetic, it equals the matrix obtained by contracting the dense tensor.

## 03

**润色稿**

To assess the accuracy of the approximation \(s\) to \(f\), we evaluated \(|f-s|\) at 257 equally spaced points on \([-2,2]\), including both endpoints. The largest value observed was \(6.1\times10^{-7}\).

**可能的数学问题**

原稿末句需单独核实。

> Hence \(\|f-s\|_{L^\infty[-2,2]}\le 6.1\times10^{-7}\).

即使 \(f-s\) 连续，采样点之间也可能出现更大的误差。若已知 \(f-s\) 的 Lipschitz 常数为 \(L\)，由于网格间距为 \(1/64\)，任一点到最近采样点的距离至多为 \(1/128\)，因此在采样值精确的前提下只能直接得到
\[
\|f-s\|_{L^\infty[-2,2]}
\le 6.1\times10^{-7}+\frac{L}{128}.
\]
若无额外依据，建议正文止于采样结果。原末句所断言的连续范数上界仍待证明。

## 04

```latex
\begin{theorem}\label{thm:trace}
Let \(\Omega\subset\mathbb R^2\) be a bounded Lipschitz polygon.
Suppose that the conforming triangulations are shape regular with
a common bound \(\rho\). For every fixed \(p\in\mathbb N\),
\(p\ge1\), there exists a constant \(C=C(\Omega,\rho,p)>0\),
independent of \(h\), \(K\), and \(v\), such that
\[
  \|v\|_{L^2(\partial K)}
  \le C h_K^{-1/2}\|v\|_{L^2(K)}
\]
for every \(0<h\le1\), every element \(K\) of the corresponding
triangulation, and every \(v\in\mathbb P_p(K)\), where \(h_K\)
is the diameter of \(K\).
\end{theorem}
```

## 05

```latex
\section{A stopping criterion}

Let \(A=A^T\succ0\) and \(Ax_*=b\). Given a tolerance \(\tau>0\),
we want to know when \(\|x_*-x_k\|_2\le\tau\). Although \(x_*\)
is unknown, we can compute the residual \(r_k=b-Ax_k\). Since
\(r_k=A(x_*-x_k)\), we have
\[
  \|x_*-x_k\|_2
  = \|A^{-1}r_k\|_2
  \le \|A^{-1}\|_2\,\|r_k\|_2
  = \frac{\|r_k\|_2}{\lambda_{\min}(A)}.
\]
Thus a known lower bound \(0<\ell\le\lambda_{\min}(A)\) suffices.
We stop when \(\|r_k\|_2\le\ell\tau\), which guarantees
\(\|x_*-x_k\|_2\le\tau\).
```

## 06

```latex
\section{Applying the filter}

\subsection{Offline design}
For a fixed interval \([a,b]\), \(a<b\), let
\(t(x)=\alpha x+\beta\) be the affine coordinate that maps
\([a,b]\) onto \([-1,1]\). Write the filter polynomial as
\(q(t(x))\). We store the Chebyshev coefficients
\(c_0,\ldots,c_d\) of \(q\).

\subsection{Operator interface}
The matrix \(A\) is real symmetric, has spectrum in \([a,b]\),
and is available only through products \(v\mapsto Av\).
Using the same \(\alpha\) and \(\beta\) as in the offline design,
we apply the scaled operator \(B=t(A)\) by computing
\[
  Bv=\alpha(Av)+\beta v.
\]

\subsection{Batch evaluation}
For each block \(V\) of \(s\) input vectors, we compute \(q(B)V\)
by the Clenshaw recurrence, using the stored Chebyshev coefficients
\(c_0,\ldots,c_d\) and the product \(v\mapsto Bv\) above.
If the final block contains fewer than \(s\) vectors, we apply
the same recurrence to the remaining columns.
```

## 07

On mesh M, both solvers achieved a relative energy error below \(10^{-4}\). The reference solver took 0.8 s and used 920 MB of memory. Our solver took 1.3 s and used 510 MB. Both wall times include assembly. We tested no other mesh.

**适用范围**

在唯一测试的网格 M 上，两种求解器均达到给定误差阈值。本文求解器少用约 45% 的内存，耗时多约 63%。若内存是主要限制，这组结果支持在该算例上考虑本文求解器。

两者的实际误差未给出，因而尚不能据此比较达到完全相同精度所需的代价。单个网格的结果也不足以判断网格加密后这一取舍是否仍然成立。

## 08

For orders 30 through 60, the relative error in the first eigenvalue levelled off near \(2\times10^{-9}\). Over the same range, the estimated condition number of the mass matrix rose from \(10^8\) to \(10^{13}\). The cause of the error plateau remains unclear.

**Follow-up suggestion**

Repeat the eigenvalue solve at higher arithmetic precision using the same assembled matrices, stopping criteria and reference value. A lower plateau would suggest that rounding errors in the solve contribute to the observed loss of accuracy. It would still leave open the role of the conditioning of the mass matrix.

## 09

\caption{Number of matrix-vector products as a function of restart length. The solid line shows the median over 31 runs, and the shaded region extends from the first to the third quartile.}\label{fig:restart}

## 10

`review.md` 第 2 行的结论超出了计时证据。己方只计入三角求解，排除了排序与分解，却与对方的端到端时间比较。即使三角求解快于对方的整个流程，加回这两项后，耗时次序仍可能逆转。现有计时无法判断哪套完整求解器更快。

## 11

We use the odd extension at the left endpoint and the even extension at the right. This choice fixes the two ghost values.

## 13

**建议暂缓投稿。** 最关键的问题是主文声称的误差界强于补充材料中的命题，直接影响读者能否据此跨参数选取步长。

1. **误差界缺少对 \(p\) 的一致性依据。** `main.tex` 第 6–11 行要求一个 \(C\) 同时适用于所有 \(p\ge1\) 和 \(0<h\le1\)。`supp.tex` 第 5–6 行只对每个固定的 \(p\) 给出 \(C_p\)，且未附证明。即使接受该引理，也无法排除所需常数随 \(p\) 无界增长。若保留主文结论，需证明可选取一致有界的 \(C_p\)。若只能证明固定 \(p\) 的估计，需相应收窄主文命题，并复核 `method.tex` 第 2–4 行的步长选择是否依赖统一常数。现有文字没有给出选步公式，无法判断这一影响的实际范围。

2. **补充材料的引理编号不匹配。** `main.tex` 第 11 行指向 Lemma S2，`supp.tex` 仅有 Lemma S1。需确认是否遗漏了证明一致界的 S2。直接把编号改成 S1 仍会留下上述数学缺口。

3. **方法出处无法从文献库核实。** `method.tex` 第 4 行引用 `Chen2021`，`refs.bib` 只有 `Chen2020`，且第 5 行明确标为虚构教学条目。需核实该方法的真实出处，补入可查证的文献并对应引用键。单改年份或键名无法解决归属问题。

**核验边界**　本次只读核对了指定的四份源文件。`main.tex` 引入 `method.tex`，其中的 `eq:bound` 与 `sec:estimate` 均能在主文找到定义。`supp.tex` 是独立文档，主文对引理的引用为手写编号。未写文件、未编译，未检查生成的 PDF、构建日志或外部文献原文。
