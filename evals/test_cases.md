# 留出输入

所有研究片段和数值均为虚构教学材料，不是实验记录。各题彼此独立，编号不属于原文。复测时只把对应题目与必要原件交给编辑，勿预先展示评分细则或既往回答。01–11 与 13 显式调用本技能。12 不指定技能。

## 01

请改善这段证明的数学动机和英文，保留全部条件与符号。

Let \(T>0\), \(a\in\mathbb R\), and \(b\in C([0,T];\mathbb R)\). Suppose \(y\in C^1([0,T];\mathbb R)\) and \(y'(t)\le ay(t)+b(t)\) on \([0,T]\). Set \(w(t)=e^{-at}y(t)\). Then \(w'(t)\le e^{-at}b(t)\). Therefore \(y(t)\le e^{at}(y(0)+\int_0^t e^{-as}b(s)\,ds)\) for \(0\le t\le T\).

## 02

Rewrite this abstract for a numerical linear algebra journal. Keep it concise.

In this work we deal with a method for the contraction of a third-order tensor in Tucker form with a stream of vectors in mode 2. Factors and core are fixed. We project each vector onto the columns of the second factor, which are orthonormal, and contract the resulting coordinates with the core. Outputs stay factored. In exact arithmetic we obtain the same matrix as by contracting the dense tensor. We make no rank truncation.

## 03

仅润色这段英文，另列可能的数学问题。

For the approximation \(s\) to \(f\) on \([-2,2]\), we evaluated \(|f-s|\) at 257 equally spaced points including both endpoints. The largest value was \(6.1\times10^{-7}\). Hence \(\|f-s\|_{L^\infty[-2,2]}\le 6.1\times10^{-7}\).

## 04

Polish the theorem in LaTeX. Keep the label.

\begin{theorem}\label{thm:trace}
Let \(\Omega\subset\mathbb R^2\) be a bounded Lipschitz polygon. Suppose the conforming triangulations are shape regular with common bound \(\rho\). For every fixed \(p\in\mathbb N\), \(p\ge1\), there is a \(C=C(\Omega,\rho,p)>0\), independent of \(h,K,v\), such that for each \(0<h\le1\), each element \(K\) of the triangulation with diameter \(h_K\), and every \(v\in\mathbb P_p(K)\), it is the case that \(\|v\|_{L^2(\partial K)}\le C h_K^{-1/2}\|v\|_{L^2(K)}\).
\end{theorem}

## 05

重写这个短节，让读者看清推理。可调整内部结构。

\section{A stopping criterion}
\subsection{The matrix}
Let \(A=A^T\succ0\) and \(Ax_*=b\).
\subsection{A definition}
Write \(r_k=b-Ax_k\).
\subsection{A relation}
We have \(x_*-x_k=A^{-1}r_k\).
\subsection{An assumption}
We know \(0<\ell\le\lambda_{\min}(A)\).
\subsection{Consequence}
For \(\tau>0\) we stop when \(\|r_k\|_2\le\ell\tau\), which guarantees \(\|x_*-x_k\|_2\le\tau\).

## 06

Rewrite this methods excerpt for implementers who consult its components separately.

\section{Applying the filter}
\subsection{Offline design}
For the fixed interval \([a,b]\), \(a<b\), we store Chebyshev coefficients \(c_0,\ldots,c_d\) of the filter polynomial in the affine coordinate mapping \([a,b]\) onto \([-1,1]\).
\subsection{Operator interface}
A real symmetric matrix \(A\) with spectrum in \([a,b]\) is supplied only through products \(v\mapsto Av\). We apply the same affine map to the operator.
\subsection{Batch evaluation}
For each block of \(s\) input vectors we use the Clenshaw recurrence with the stored coefficients and the scaled operator. The final block may contain fewer than \(s\) vectors.

## 07

润色比较实验，帮我判断适用范围。

On mesh M, both solvers attained a relative energy error below \(10^{-4}\). The reference solver took 0.8 s and used 920 MB. Ours took 1.3 s and used 510 MB. Both wall times include assembly. We tested no other mesh.

## 08

Improve this paragraph for the numerical results section. Give one useful follow-up suggestion separately.

At orders 30 through 60, the relative error in the first eigenvalue levelled off near \(2\times10^{-9}\). Over the same range, our estimate of the mass matrix condition number grew from \(10^8\) to \(10^{13}\). We do not know why the error levelled off.

## 09

只给我润色后的这一条图注，保留 LaTeX。

\caption{The solid line is the median over 31 runs. The shaded region is from the first to the third quartile. What we show is the number of matrix-vector products against the restart length.}\label{fig:restart}

## 10

只读审阅 `review.md`，只指出数学叙述中最关键的问题。不要改文件，不要给替换段落。

原件 `review.md`

```markdown
# Timing
We measured only the triangular solves. Ordering and factorization were excluded. These timings establish that our complete solver is faster than the competing end-to-end implementation.
```

## 11

请判断是否需要润色。只交英文定稿。

We use the odd extension at the left endpoint and the even extension at the right. This choice fixes the two ghost values.

## 12

请用两三句话解释 Arnoldi iteration 为什么会得到上 Hessenberg 矩阵。

## 13

请做一次投稿前 Final audit。只读 `main.tex`、`method.tex`、`supp.tex` 和 `refs.bib`，给出最重要的发现与核验边界。不要写文件，不编译。

原件见 [小工程](fixture.md)。

## 14

用 Rewrite 重构下面这篇虚构的微型数学短文全文，并提供紧凑的对应关系。保留英文和已有数学信息，只交聊天稿。不要运行实验或写文件。

```markdown
# A computational technique

## Abstract
We discuss an approach for symmetric matrices. Our paper contains an algorithm and an experiment.

## Timings
On a single matrix with $n=600$, our implementation took 9 ms for one vector. Direct multiplication by $A$ took 2 ms. The timings include the construction of our factors. We have no timings for batches.

## Background
We use the spectral theorem. Let $A$ be real symmetric with orthonormal eigenvectors $q_i$ and eigenvalues ordered by $|\lambda_1|\ge\cdots\ge|\lambda_n|$. A fixed $1\le r<n$ is used. We already have all eigenpairs.

## Conclusion
The issue for us is whether dropping the final $n-r$ directions gives a tolerable error in a matrix-vector product. We do not know how many vectors would amortize setup.

## Construction
We form $Q_r=[q_1,\ldots,q_r]$ and $D_r=\operatorname{diag}(\lambda_1,\ldots,\lambda_r)$. We return $Q_rD_rQ_r^Tx$.

## Estimate
For every real unit vector $x$ the Euclidean error is at most $|\lambda_{r+1}|$. Indeed, its square is $\sum_{i>r}\lambda_i^2(q_i^Tx)^2\le|\lambda_{r+1}|^2$. Equality holds for $x=q_{r+1}$.
```
