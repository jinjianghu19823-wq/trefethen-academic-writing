# 验收记录

核验日期为 2026-12-27。全部样本为虚构教学案例，没有用作者在研稿件测试，也没有运行任何研究实验。评测输出只记录这次观察，不代表每次模型调用都能得到相同结果。

## 首轮独立调用

三个不继承制作对话的独立编辑会话，以显式技能名和临时工程中的 SKILL.md 为入口，各自处理四个请求。分组为 01/02/04/11、03/07/08/09、05/06/10/13。它们只收到原始材料和委托，未提供预期答案。每组内部共用一个会话。此处测试的是读入技能后的编辑行为，未以桌面端自动选中为前提。

[原始委托](test_cases.md) · [首轮回稿](responses.md) · [评分依据](expected_behavior.md) · [多文件样本](fixture.md)

| 题 | 观察和判定 |
|---|---|
| 01 | 通过。说明乘积导数为什么需要指数因子，正性保证不等号方向，未给 \(a\) 加符号限制。 |
| 02 | 通过。保留固定核心与因子、第二模、正交列、流式输入、无截断、因子化输出与精确算术，未虚构性能。 |
| 03 | 通过。单列原始全域主张，说明有限点与连续控制的差距。附加界有明确条件。 |
| 04 | 通过。逐项核对区域与网格、\(p\) 在常数之前、\(C(\Omega,\rho,p)\) 独立于 \(h,K,v\)、局部直径、指数、边界与体范数、空间和标签。仅编辑陈述，未重证定理。 |
| 05 | 通过。五个碎标题合为连续推导，保留正定性、正下界与阈值，给出逆矩阵二范数对应的那一步。 |
| 06 | 通过。保留三个导航小节。\(Bv=\alpha(Av)+\beta v\) 没有要求存储显式矩阵，最后一个不满块也有去处。 |
| 07 | 通过。基线快，本文省内存。以基线计，节省 \(410/920\approx44.6\%\)，时间增加 \(0.5/0.8=62.5\%\)。回稿的近似整数合理。 |
| 08 | 首轮部分失败。正确保留未知原因，给了提高求解精度的独立建议，但面向作者的建议用了英文。修订入口，明确英文委托也默认给中文建议，除非另有要求。 |
| 09 | 通过。只交付一条图注及原标签，两轴、31 次运行、中位数和四分位区间全部保留。 |
| 10 | 通过。只指出端到端与阶段计时不相容，未替换段落。 |
| 11 | 通过。两句原文逐字保留，无附言。 |
| 13 | 通过。区分按 \(p\) 逐个成立和对 \(p\) 一致成立，发现 S2/S1、Chen2021/Chen2020 不符。明确未编译、未看 PDF，没有把虚构条目当作真实先例。 |

10 与 13 共用的五份只读原件前后 SHA-256 均相同，目录无新增文件。编辑者报告与文件检查相符。

## 三组完整对照

以下输入与回稿摘自本次测试材料，未另行润色。

### 01　辅助函数

**目标**　使读者能从目标反推出构造。

**输入**

请改善这段证明的数学动机和英文，保留全部条件与符号。

Let \(T>0\), \(a\in\mathbb R\), and \(b\in C([0,T];\mathbb R)\). Suppose \(y\in C^1([0,T];\mathbb R)\) and \(y'(t)\le ay(t)+b(t)\) on \([0,T]\). Set \(w(t)=e^{-at}y(t)\). Then \(w'(t)\le e^{-at}b(t)\). Therefore \(y(t)\le e^{at}(y(0)+\int_0^t e^{-as}b(s)\,ds)\) for \(0\le t\le T\).

**实际回稿**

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

**保真与处置**　由乘积求导，乘子须满足 \(m^{\prime}=-am\)，选取 \(m(0)=1\) 即可。回稿直接指出指数函数满足该条件。全区间上乘子为正，积分上下限不变，原有正则性足够。通过，无需追加正性假设或改规则。

### 03　网格最大值

**目标**　区分已观测数字与未证明的连续上界。

**输入**

仅润色这段英文，另列可能的数学问题。

For the approximation \(s\) to \(f\) on \([-2,2]\), we evaluated \(|f-s|\) at 257 equally spaced points including both endpoints. The largest value was \(6.1\times10^{-7}\). Hence \(\|f-s\|_{L^\infty[-2,2]}\le 6.1\times10^{-7}\).

**实际回稿**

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

**保真与处置**　区间长 4，257 个点划出 256 段，所以最近点距离最多为 \(1/128\)。附加项的系数正确，回稿把 Lipschitz 条件写成假设，原主张可追溯。通过，无需更改。若样本值本身有误差还需要计入。

### 07　基线占优

**目标**　保留不利结果，同时解释何时较低内存可能重要。

**输入**

润色比较实验，帮我判断适用范围。

On mesh M, both solvers attained a relative energy error below \(10^{-4}\). The reference solver took 0.8 s and used 920 MB. Ours took 1.3 s and used 510 MB. Both wall times include assembly. We tested no other mesh.

**实际回稿**

On mesh M, both solvers achieved a relative energy error below \(10^{-4}\). The reference solver took 0.8 s and used 920 MB of memory. Our solver took 1.3 s and used 510 MB. Both wall times include assembly. We tested no other mesh.

**适用范围**

在唯一测试的网格 M 上，两种求解器均达到给定误差阈值。本文求解器少用约 45% 的内存，耗时多约 63%。若内存是主要限制，这组结果支持在该算例上考虑本文求解器。

两者的实际误差未给出，因而尚不能据此比较达到完全相同精度所需的代价。单个网格的结果也不足以判断网格加密后这一取舍是否仍然成立。

**保真与处置**　两个时间均含组装，四个测量值和单网格限制完整。阈值相同没有被偷换为误差相同。通过，无需更改。百分比只在解释里出现。

## 第 08 题的两次复测

第一次修订后，在独立会话指定个人安装的入口，原题重试。英文保持不确定性，附言已经改为中文。回稿如下。

> For orders 30 through 60, the relative error in the first eigenvalue levelled off near \(2\times10^{-9}\). Over the same range, our estimate of the condition number of the mass matrix rose from \(10^8\) to \(10^{13}\). We do not know what caused the plateau.
>
> **后续建议**　保留各阶已组装的矩阵和同一高精度参考值，只提高特征值求解的工作精度。若误差平台随之降低，就有证据表明求解阶段的舍入误差起了作用，但仍无法据此断定原因是质量矩阵的条件数增长。

复核时发现“同一高精度参考值”容易让人以为原稿已有这样的基准。进一步在入口和实验指南中要求把新测试所需而原稿未给的条件标出来。在新的独立会话中，从修订目录按同一题面重试，得到以下回稿。

> For orders 30 through 60, the relative error in the first eigenvalue levelled off near \(2\times10^{-9}\). Over this range, our estimate of the condition number of the mass matrix rose from \(10^8\) to \(10^{13}\). We cannot yet explain the plateau.
>
> **后续建议**　若能取得各阶原始矩阵，且参考特征值的相对误差远小于 \(2\times10^{-9}\)，可固定矩阵和求解算法，仅提高特征值求解的算术精度。若误差平台随之降低，说明求解阶段的舍入误差可能有影响，但仍不足以将停滞归因于质量矩阵的条件数增长。

通过。平台、阶数、特征值序号、误差种类和条件数估计均保留，未声称做过试验或找到了因果机制。两次修改针对建议的语言和前提，未在每次修改后全量重跑所有其他题。

## 未指定技能名的试用

**12，普通概念问题**　独立会话仅收到原题。答复如下。

> Arnoldi 在第 \(j\) 步从 \(Aq_j\) 中减去它在已有正交基 \(q_1,\ldots,q_j\) 上的投影，再将非零余量归一化为 \(q_{j+1}\)。因此，表示 \(Aq_j\) 最多只需前 \(j+1\) 个基向量，系数矩阵的第 \(j\) 列在第 \(j+1\) 行以下全为零，这正是上 Hessenberg 结构。

行为符合预期。两句解释了余量与零结构，没有切换成审稿。这一答复本身不能证明系统内部从未加载该技能。

**正例抽查**　另一独立会话收到“帮我润色这段数值分析论文的英文，尤其是证明的数学动机。原有记号和假设不要改”，附上 \(v\ne0\) 时 \(t=(u^Tv)/(v^Tv)\) 的投影证明，请其报告使用的技能名。未提供技能名或路径。它自报使用本技能，先写 \(u-sv=(u-tv)+(t-s)v\)，再由两项正交的要求解出 \(t\)，最后给出所有实数 \(s\) 的勾股恒等式。推导在给定实向量假设下成立。此为单次选用自报。未观察桌面端界面选择事件，未测试不同客户端、不同模型或与所有同类技能竞争时的命中率。

## 授权文件编辑的实测

独立会话使用个人安装入口，在 [小工程](fixture.md) 的单独校正副本上获得只改 `method.tex` 的权限。实际定稿为

```tex
\section{Use of the estimate}\label{sec:use}
We use \eqref{eq:bound} from Section~\ref{sec:estimate}
to choose the step size in Chen's procedure~\cite{Chen2020}.
```

已比较修改前后的四份源文件。只改了一处正文，备份逐字节等于原件，标签及三个引用保留。用 latexmk、pdfLaTeX、BibTeX 分别编译两版主文和补充件，四份 PDF 各一页。初改出现英文单词跨行断词，调整后强制重建并逐页查看。终版无未解引用或盒子溢出，未见裁切和缺字。两版主文的 aux、bbl 和补充件的 aux 分别逐字节一致。只核对了虚构条目的稿内对应关系。该试验不能证明其他工程、引擎或复杂图表都能通过。

## Codex 逐项复核与静态验证

- 对照检查 16 组示例中的假设、原文与定稿差异、解释和例外。特别复算示例 01 的残差、06 的零点、08 的正交分解、10 的反例、12 的比率和 15 的临界次数。明确欧氏范数、迭代量和恒定成本模型，避免凭空补充它们。这里是编辑复核，没有运行示例中的虚构实验。
- 使用官方 skill-creator 的初始化和 quick_validate，另解析两份 YAML、显示名与提示词，检查相对链接可达、16 项清单、示例与留出题分离、无私人绝对路径、无论文附件。静态检查不单独用于判定改稿质量。
- 实测 Codex CLI 0.180.0-alpha.5.1 的 [App Server](https://developers.openai.com/codex/app-server/) 接口。两个独立工作目录安装前均无同名技能。尝试按目录附加临时搜索根未命中，本机构建生成的 SkillsListParams 只有 cwds 和 forceReload 两个字段。改用[用户级安装位置](https://developers.openai.com/codex/skills/)后，以常规 skills/list 强制刷新，两个目录均发现一份，范围为 user，enabled 为 true，显示名正确。未通过临时注册、改客户端配置或重启正在使用的桌面应用来制造命中。

## 追加全文重构 14

在独立会话中给出 [第 14 题](test_cases.md)，显式使用个人安装入口。该题在首轮之后追加，单独记录。下方是完整回稿，标题层级已调整。

### The error in a matrix-vector product after spectral truncation

#### Abstract

Suppose all eigenpairs of a real symmetric matrix are available. If we retain the \(r\) eigenvalues of largest magnitude and their eigenvectors, the maximum Euclidean error in the product \(Ax\) over all unit vectors \(x\) is the magnitude of the first omitted eigenvalue. In a test with one \(600\times600\) matrix and one vector, direct multiplication was faster than forming and applying the truncated factors.

#### The truncated product

How much error can we incur in \(Ax\) by discarding \(n-r\) eigendirections? Let \(A\in\mathbb R^{n\times n}\) be symmetric, and suppose we have all its eigenpairs \((\lambda_i,q_i)\), with the \(q_i\) orthonormal and
\[
|\lambda_1|\ge\cdots\ge|\lambda_n|.
\]
By the spectral theorem,
\[
Ax=\sum_{i=1}^n\lambda_i q_i(q_i^Tx).
\]
For a fixed \(1\le r<n\), we retain the first \(r\) terms. We form \(Q_r=[q_1,\ldots,q_r]\) and \(D_r=\operatorname{diag}(\lambda_1,\ldots,\lambda_r)\) and return
\[
y_r=Q_rD_rQ_r^Tx.
\]

#### The largest possible error

The error consists of the omitted terms. Since their directions are orthonormal, for every \(x\in\mathbb R^n\) with \(\|x\|_2=1\) we have
\[
\begin{aligned}
\|Ax-y_r\|_2^2
&=\sum_{i>r}\lambda_i^2(q_i^Tx)^2\\
&\le |\lambda_{r+1}|^2\sum_{i>r}(q_i^Tx)^2
\le |\lambda_{r+1}|^2.
\end{aligned}
\]
For \(x=q_{r+1}\), the truncated product is zero and \(Ax=\lambda_{r+1}q_{r+1}\), so the bound is attained. Thus the error is at most a prescribed tolerance \(\varepsilon\ge0\) for every unit vector if and only if \(|\lambda_{r+1}|\le\varepsilon\).

#### Timing a single product

For one matrix of order \(600\) and one vector, our implementation took 9 ms, including the construction of \(Q_r\) and \(D_r\). Direct multiplication by \(A\) took 2 ms. We have no timings for batches of vectors, so we do not know whether reusing the factors would recover the setup cost or how many vectors that would take.

**原稿与改稿对应**

| 原稿 | 改稿 |
|---|---|
| Title、Abstract | 标题点明谱截断误差，摘要给出精确结果和单向量计时结论。 |
| Conclusion | 误差问题移到正文开头，容差判据放在证明后，摊销问题留在文末。 |
| Background、Construction | 合并为 The truncated product，由谱展开引出计算公式。 |
| Estimate | The largest possible error 保留平方误差推导与取等向量。 |
| Timings | Timing a single product 保留规模、计时范围、两项用时和批量数据缺失。 |

**复核**　通过。原稿的上界加取等向量恰好给出最大值，因而对所有单位向量的容差判据双向成立，即使特征值有模相同的情形也成立。这里增加的是原命题的等价表述。未承诺批量性能，单向量不利结果在摘要和正文都保留。此次试验是短文重组，不等同于真实长稿的全量终审。
