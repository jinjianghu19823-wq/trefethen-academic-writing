# 定理与证明 · 原创对照 06–10

以下均为虚构教学案例。数学推导可直接核算，未声称来自某篇论文或实验。

## 06　一个辅助函数为什么有这个系数

**Before**　Let \(f\in C^2[0,1]\) and let \(p\) interpolate \(f\) linearly at \(0,1\). Fix \(0<x<1\). Put \(w(t)=f(t)-p(t)-[f(x)-p(x)]t(t-1)/[x(x-1)]\). Then \(w''(\xi)=0\) for some \(0<\xi<1\).

**After**　Let \(p\) interpolate \(f\in C^2[0,1]\) linearly at \(0,1\), and fix \(0<x<1\). The error \(f-p\) already vanishes at both endpoints. To give it a third zero at \(x\) without disturbing the first two, subtract a multiple of \(t(t-1)\). The condition \(w(x)=0\) gives
\[
w(t)=f(t)-p(t)-\frac{f(x)-p(x)}{x(x-1)}t(t-1).
\]
Applying Rolle's theorem twice gives \(w''(\xi)=0\) for some \(0<\xi<1\).

**Why this works**　先说明为什么需要三个零点，再让读者自己算出倍数。

**Mathematical content preserved**　插值节点、光滑性、区间和存在量词不变。内点条件排除了零分母。两次 Rolle 分别给出两个一阶导数零点和一个二阶导数零点。

**适用与例外**　若稿件已解释三点消失的策略，省去重复动机。端点重合时不能照搬该构造。

## 07　让一个定理留下明确的缺口

**Before**　Theorem 1 gives \(\|u-u_h\|_V\le Ch^p\) for the exact discrete solution \(u_h\). We compute only the iterate \(u_h^k\). Theorem 2 gives \(\|u_h-u_h^k\|_V\le Dq^k\), \(0<q<1\).

**After**　Theorem 1 bounds \(\|u-u_h\|_V\) by \(Ch^p\) for the exact discrete solution \(u_h\). In the computation we have only the iterate \(u_h^k\). Theorem 2 controls the remaining term in the triangle inequality, \(\|u_h-u_h^k\|_V\le Dq^k\), with \(0<q<1\).

**Why this works**　两个估计的中间对象相同。读者知道第二个估计为何值得证明。

**Mathematical content preserved**　两个误差、范数、常数和指数不变。没有添加 \(D,q\) 关于 \(h\) 一致的假设。

**适用与例外**　只在两定理的适用条件相容且使用同一范数时这样连接。若第二个估计控制残差，还缺稳定性论证。

## 08　补出决定方向的正交性

**Before**　Let \(P=P^*=P^2\) on \(\mathbb C^n\). For \(y\in\operatorname{ran}P\), clearly \(\|x-y\|_2^2=\|(I-P)x\|_2^2+\|Px-y\|_2^2\).

**After**　Let \(P=P^*=P^2\) on \(\mathbb C^n\) and take \(y\in\operatorname{ran}P\). In \(x-y=(I-P)x+(Px-y)\), the first term lies in \(\ker P\) and the second in \(\operatorname{ran}P\). These spaces are orthogonal since \(P=P^*\). Hence
\[
\|x-y\|_2^2=\|(I-P)x\|_2^2+\|Px-y\|_2^2.
\]

**Why this works**　用一句话指出交叉项消失的理由，读者也能看出为何不能直接推广到斜投影。

**Mathematical content preserved**　幂等性给出第一项在核内，自伴性给出正交性，复数域和二范数保持不变。

**适用与例外**　若正交分解刚在上一行证明，只引用即可。加权情形需核对伴随的内积。

## 09　压缩重复计算，留下唯一需要检验的端点

**Before**　Let \(a_0=a_n=0\), \(n\ge2\). The first difference is \(a_1-a_0\). The second is \(a_2-a_1\). Continuing in this manner, the last is \(a_n-a_{n-1}\). The sum is zero.

**After**　For \(n\ge2\), the sum telescopes to \(\sum_{j=1}^{n}(a_j-a_{j-1})=a_n-a_0=0\), since \(a_0=a_n=0\).

**Why this works**　求和范围足以重建所有中间项，剩下两个端点仍写出来供核对。

**Mathematical content preserved**　保留原下界和两个端点分别为零的假设。没有借机把假设弱化为仅要求端点相等。

**适用与例外**　系数随 \(j\) 变化时要先计算内部余项，不能照用消去。

## 10　拒绝一句读起来更顺的定理

**Before**　For every fixed \(p\ge1\) there exists \(C_p>0\) such that \(E_{h,p}\le C_p h^2\) for all \(0<h\le1\).

**Rejected**　The error is uniformly second order in \(h\) for all \(p\ge1\).

**After**　For each fixed \(p\ge1\), the bound \(E_{h,p}\le C_p h^2\) holds for all \(0<h\le1\) with some \(C_p>0\).

**Why this works**　被拒句容易读成存在一个对全部 \(p\) 有效的常数。取 \(E_{h,p}=ph^2\) 即可区分两个结论。

**Mathematical content preserved**　量词顺序、\(C_p\) 的依赖、区间和上界方向不变。没有改成精确渐近式。

**适用与例外**　仅当原证明另给 \(\sup_p C_p<\infty\) 等足够依据，并获准调整命题时才考虑一致结论。
