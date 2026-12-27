# 算法、图表与证据 · 原创对照 11–16

以下所有算例、算法选择、数值、误差、时间和图形均为虚构教学材料。没有运行这些实验，任何数字都不能作为论文证据。

## 11　参数的来历和限度

**Before**　We tested block sizes 4, 8 and 16 on the calibration matrix. Size 8 took the least time to reach the specified tolerance. We decided to use this value everywhere in the remaining tests.

**After**　On the calibration matrix, a block size of 8 reached the prescribed tolerance in less time than either 4 or 16. We therefore fixed the block size at 8 for the remaining tests.

**Why this works**　把选择限定到一个校准问题、一组候选和一个判据，读者可以区分调参与后续测试。

**Mathematical content preserved**　三个候选、计时终点与后续设置完整保留。未声称全局最优或后续问题与校准集独立。

**适用与例外**　若后续每题重新选参，不能写 fixed。若用时差落在计时噪声内，应同时报告波动。

## 12　让第二组实验改变第一组的解释

**Before**　We also considered a cell average of the same scalar field, in the same units. On the same three meshes the absolute errors in the average were \(0.04,0.01,0.0025\). The maximum nodal errors were \(0.2,0.1,0.05\). We halved the mesh width at each step.

**After**　Each halving of the mesh width halved the maximum nodal error, from \(0.2\) to \(0.1\) to \(0.05\). The absolute error in the cell average decreased faster on the same meshes. It fell by a factor of four at each refinement, from \(0.04\) to \(0.01\) to \(0.0025\).

**Why this works**　同一离散化换一个观测量，读者可以判断“误差减半”究竟对什么量成立。

**Mathematical content preserved**　两串数据、三个网格和两次加密原样保留。只报告观测速率，没有证明超收敛。

**适用与例外**　若观测量单位或尺度不同，只比较各自的变化率，不直接比较大小。没有重排许可时保留段落顺序。

## 13　只改一条图注

**Before**　Errors for the two quadrature rules versus the number \(m\) of nodes. Circles denote rule A and squares denote rule B. We plot the absolute difference from the same reference integral \(I_*\).

**After**　Absolute quadrature error \(|Q_m-I_*|\) versus the number of nodes \(m\) for rule A (circles) and rule B (squares). Both rules use the same reference value \(I_*\).

**Why this works**　把误差口径放在读者最先找纵轴含义的地方。图例紧邻方法。

**Mathematical content preserved**　假定正文已用 \(Q_m\) 表示相应求积值。未将参考值称为真值。

**适用与例外**　正文无此记号时可写 “Absolute difference from the reference integral \(I_*\)” 并省去末句。无图时不能猜轴的对数尺度。

## 14　一个反常数值不应被悄悄抹平

**Before**　The discrete mass increased by \(3\times10^{-7}\) at step 60. Our output routine rounds the saved densities to six decimal places. It is unclear whether this accounts for the increase.

**After**　At step 60 the discrete mass rose by \(3\times10^{-7}\). The stored densities are rounded to six decimal places. How much of the increase, if any, comes from this rounding remains unclear.

**Why this works**　保留异常和竞争解释。可另向作者建议对同一状态分别在保存前和读回后用相同权重计算质量，检验输出环节的贡献。

**Mathematical content preserved**　时间步、正向变化、舍入位数与因果不确定性均未改变。没有把建议写成已实施的检查。

**适用与例外**　需先核对质量的计算位置。若原稿已说明质量在写盘前计算，就不能归咎于后续输出舍入。

## 15　把准备代价还给两种方法

**Before**　Method A took 1 s per right-hand side and B took 3 s. A required 12 s of setup and B required none. Both reached the same residual tolerance. The setup is reusable and the per-solve times are constant.

**After**　At the same residual tolerance, solving for \(k\) right-hand sides would take \(12+k\) seconds with A and \(3k\) seconds with B under the stated constant-cost model. The methods break even at six right-hand sides. B is faster for fewer than six.

**Why this works**　同一组数据解释了何时准备代价值得付。基线占优的范围清楚可见。

**Mathematical content preserved**　一次准备、每次成本与残差容差均可还原。临界点来自 \(12+k=3k\)。这里是恒定成本模型的推算。

**适用与例外**　若批处理、缓存或秩变化会改变增量成本，分别报告测得的用时。纯润色若不允许新增推论，仅并列实测量，把交叉点留作建议。

## 16　拟合后还剩什么证据

**Before**　Theory gives a decay exponent of 3. We fitted \(c\) in \(c j^{-3}\) using modes 10 through 40 and compared the fitted curve with the same modes. The curves nearly coincide there.

**After**　With the exponent fixed at the theoretical value of 3, we fitted \(c\) in \(c j^{-3}\) to modes 10 through 40. On this fitting interval the curve closely follows the measured amplitudes.

**Why this works**　读者能分辨理论给定的指数和数据选出的幅值，也能看到比较没有离开拟合区间。

**Mathematical content preserved**　指数、拟合对象、区间和定性吻合不变。不能说幅值由理论独立预测。

**适用与例外**　若另有留出模态，单独说明预测区间、评价量和误差。不要在未核查相关性的情况下声称统计独立。
