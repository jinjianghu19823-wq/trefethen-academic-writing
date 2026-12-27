# 叙述与取舍 · 原创对照 01–05

全为虚构教学案例。下文任何实验设置、计时、数据和研究背景只供编辑练习，不能当成真实运行结果。

## 01　从丢失的信息引出研究问题

**Before**　This work addresses the important issue of eigenvector approximation. Our inputs are \(A_\delta=\operatorname{diag}(1,1+\delta)\), \(\delta>0\), and \(v=(1,1)^T/\sqrt2\). The residual for the Rayleigh quotient is \(\delta/2\) in Euclidean norm. We study the effect of the gap.

**After**　For \(A_\delta=\operatorname{diag}(1,1+\delta)\), \(\delta>0\), the unit vector \(v=(1,1)^T/\sqrt2\) makes an angle of \(45^\circ\) with each coordinate axis. Yet its Rayleigh quotient residual has Euclidean norm \(\delta/2\). How much does a small residual tell us about the direction of an eigenvector when the gap is small?

**Why this works**　读者先看到一个固定的角度，再看到可以任意小的残差。谱隙为何进入问题就清楚了。

**Mathematical content preserved**　商为 \(1+\delta/2\)，残差两分量为 \(\mp\delta/(2\sqrt2)\)。角度由给定向量直接得出。未把特例当成一般界。

**适用与例外**　这里明确使用欧氏几何。换成非正规矩阵或加权内积后须重算。若前文已经提出问题，可以止于残差。

## 02　摘要先指出能省下的运算

**Before**　We present a study of shifted systems \((A+\sigma I)x=b\) for real symmetric \(A\) and a fixed nonzero \(b\). The paper discusses the spectral decomposition and the solution procedure. We reuse the decomposition and the transformed right-hand side for all nonsingular shifts. We report times for twenty shifts.

**After**　We solve \((A+\sigma I)x=b\) for a real symmetric matrix \(A\), a fixed nonzero right-hand side \(b\), and shifts for which \(A+\sigma I\) is nonsingular. A single eigendecomposition of \(A\) and a single transformation of \(b\) suffice for all the shifts. We report timings for twenty shifts.

**Why this works**　“复用什么”比章节顺序更能让读者判断方法是否适合自己的问题。

**Mathematical content preserved**　固定右端、非奇异限制与二十个计时样本都在。仍需逐个求解并变回原坐标，未声称加速或创新。

**适用与例外**　若右端随位移改变，不能沿用第二个 single。若计时有明确的交叉点，可优先报告该结果。

## 03　让定义回答一个需要

**Before**　For a finite-dimensional real inner product space \(V\) and a linear functional \(r\), define \(\eta(r)=\sup_{\|v\|=1}|r(v)|\). Here \(V\ne\{0\}\). We want a measure of the residual that is independent of the length of the test vector.

**After**　Scaling a test vector also scales the residual \(r(v)\). To measure the largest response at unit length, we set \(\eta(r)=\sup_{\|v\|=1}|r(v)|\), where \(r\) is a linear functional on a nonzero finite-dimensional real inner product space \(V\) and \(v\in V\).

**Why this works**　单位球面直接来自要消除的尺度自由度。

**Mathematical content preserved**　线性、空间和范数约束均保留。没有换成未归一化的上确界，也没有把对偶量写成原变量误差。

**适用与例外**　若已定义对偶范数，直接引用即可。若只测试有限方向，应另写离散版本。

## 04　Discussion 从失败边界提出一个问题

**Before**　For a fixed time step we reused the factorization at all 80 steps. After the step size changed the matrix changed, and we refactorized it. Many exciting future directions remain.

**After**　With a fixed time step, one factorization served all 80 steps. A change in step size changed the matrix, and we factored it again. Could the old factors still serve as a preconditioner after a small change in step size?

**Why this works**　开放问题指向本次实现丢失复用能力的具体环节。它有可检验的对象，也不承诺迭代次数。

**Mathematical content preserved**　保留 80 步、固定步长和实际重新分解的事实。最后一句明确是拟议问题。

**适用与例外**　适用于获准提出研究问题的重写。纯润色时把新问题放在作者建议中。若前人已有回答，应说明还有什么条件没覆盖。

## 05　已经清楚就停手

**Before**　The two meshes have the same vertices but different diagonals. We use the same nodal values on both meshes.

**After**　The two meshes have the same vertices but different diagonals. We use the same nodal values on both meshes.

**Why this works**　第一句定位唯一提到的几何差别，第二句交代数据。改成抽象的 “mesh-dependent effects” 会丢失信息。

**Mathematical content preserved**　顶点和节点值相同，对角线不同。没有暗示两个分片线性函数处处相等。

**适用与例外**　若附近没有交代哪些单元更换对角线，应建议补图或定位。不能自行假定整张网格都做了翻转。
