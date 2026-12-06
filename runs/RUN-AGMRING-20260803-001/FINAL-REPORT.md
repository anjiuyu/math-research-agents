# 交替算术—几何均值环：本轮研究结论

运行编号：`RUN-AGMRING-20260803-001`

发布修订：`v2-editorial`。本次只改善价值分层和发布入口，不改变已确认的数学结论。

## 价值标签

- `KNOWN_GENERAL_INSTANCE`：现有一般理论已经覆盖的实例化结论。
- `INSTANCE_SPECIFIC_PROVED`：本轮针对该具体映射独立推导并通过验证、审稿的结论。
- `POTENTIALLY_NOVEL / NEEDS_EVIDENCE`：本轮未检索到相同结果，但尚不足以确认文献首次性。

## 结论总览

| 部分 | 状态 | 价值分类 | 本轮结论 |
|---|---|---|---|
| A 文献与新颖性 | `COMPLETED / NEEDS_EVIDENCE` | `KNOWN_GENERAL_INSTANCE`；`POTENTIALLY_NOVEL / NEEDS_EVIDENCE` | 连续严格 extended mean-type mapping 的一般理论可用于本映射；本轮未检索到完全相同映射或本文精确速率分类，但这不构成新颖性证明。 |
| B 全局收敛 | `PROVED / CONFIRMED` | 一般共识为 `KNOWN_GENERAL_INSTANCE`；S/Q 直接证明为 `INSTANCE_SPECIFIC_PROVED` | 每个正初值都收敛到唯一的正对角点 `(K,K,K,K)`；不存在非对角正周期轨道。 |
| C 极限均值 | `PROVED / CONFIRMED` | 一般不变均值存在性为 `KNOWN_GENERAL_INSTANCE`；具体性质为 `INSTANCE_SPECIFIC_PROVED` | `G ≤ K ≤ A`，等号仅在常向量；并证明不变性、齐次性、严格单调、连续性、半周旋转对称、凹而非凸及两条耗散级数。 |
| D 精确速率 | 原猜想 `DISPROVED`，正确分类 `PROVED / CONFIRMED` | `INSTANCE_SPECIFIC_PROVED`；首次性 `POTENTIALLY_NOVEL / NEEDS_EVIDENCE` | 非恒定数据在 `E={a=c,b=d}` 中的比值极限为 `0`；在 `E` 外为 `1/√2`；常向量产生 `0/0`。 |
| E 偶数环 | `PROVED / CONFIRMED`（部分速率仍 `OPEN`） | 一般共识为 `KNOWN_GENERAL_INSTANCE`；耗散、性质和速率上界为 `INSTANCE_SPECIFIC_PROVED`；首次性 `POTENTIALLY_NOVEL / NEEDS_EVIDENCE` | 每个自然交替的正偶数环都收敛到共同常数；横向线性化半径为 `cos(π/N)`，并得到每条轨道的最终上因子。 |

## B：四元系统的直接全局收敛

价值：`KNOWN_GENERAL_INSTANCE`（一般理论覆盖共识）；`INSTANCE_SPECIFIC_PROVED`（下述 S/Q 直接证明、等号集合与周期排除）。

令 `S=a+b+c+d`、`Q=abcd`。沿轨道有

`S(x)-S(Fx) = 1/2[(√b-√c)²+(√d-√a)²] ≥ 0`

以及

`Q(Fx)/Q(x) = [(a+b)/(2√ab)]·[(c+d)/(2√cd)] ≥ 1`。

正轨道被初始最小值和最大值夹在一个紧盒中。任一 ω-极限点必须同时落入两条耗散式的等号集合，即同时满足 `b=c,d=a` 与 `a=b,c=d`，因此只能在对角线上。`S` 的极限又唯一确定对角值，所以整条轨道收敛。有限周期轨道上的两个单调量必须逐步取等，故周期轨道只能是对角不动点。

## C：不变极限均值

价值：`KNOWN_GENERAL_INSTANCE`（唯一连续严格不变均值的一般存在性）；`INSTANCE_SPECIFIC_PROVED`（具体界、等号、对称性、凹性与级数）。

定义 `K(x)` 为共同极限，则 `K∘F=K`，并且

`(abcd)^(1/4) ≤ K(a,b,c,d) ≤ (a+b+c+d)/4`。

两端等号都当且仅当四个输入相等。进一步已确认：

- `K` 一次正齐次、连续、逐坐标严格递增；
- `K(a,b,c,d)=K(c,d,a,b)`，但一般不具一步循环旋转的完全对称性；
- `K` 是凹函数，但不是凸函数；
- 算术平均沿轨道递减到 `K`，几何平均沿轨道递增到 `K`；
- `K` 同时具有由 `S` 的损耗和 `log Q` 的增益得到的两条收敛级数表示。

显式闭式、积分表示和变分刻画仍为 `OPEN`。

## D：原始精确速率猜想为何失败

价值：`INSTANCE_SPECIFIC_PROVED`；文献首次性为 `POTENTIALLY_NOVEL / NEEDS_EVIDENCE`。

原猜想“每个非恒定正初值的横向二范数比都趋于 `1/√2`”是错误的。精确反例可取

`(a,b,c,d)=(1,4,1,4)`。

更完整的分类是：

- 常向量：分子分母恒为零，比值是未定义的 `0/0`；
- `E={a=c,b=d}` 中的非恒定向量：系统退化为经典二元 AGM，误差二次收敛，比值趋于 `0`；
- `E` 外的所有正初值：比值趋于 `1/√2`。

在线性化中，主横向特征值为 `(1±i)/2`。复特征值确实造成方向旋转，但对应二维块是按 `1/√2` 缩放的正交旋转，因此不会破坏欧氏范数比的存在。

## E：自然偶数环推广

价值：`KNOWN_GENERAL_INSTANCE`（满足图假设时的共识）；`INSTANCE_SPECIFIC_PROVED`（自然交替环的直接耗散证明、`K_N` 性质、傅里叶线性化及最终上因子）；文献首次性为 `POTENTIALLY_NOVEL / NEEDS_EVIDENCE`。

对 `N=2m`，按冻结约定令奇坐标使用 `(x_i+x_{i+1})/2`，偶坐标使用 `√(x_i x_{i+1})`。任意正初值都收敛到 `K_N(x)·1`。证明仍由总和递减、乘积递增及二者等号集合交于共识对角线完成。

`K_N` 继承 `G_N≤K_N≤A_N`、常向量唯一等号、连续性、正齐次性、严格坐标单调性、凹而非凸、两格旋转不变性和两条耗散级数。

在正对角点，Jacobian 是相邻平均算子 `W_N=(I+S)/2`，傅里叶特征值为

`λ_k=(1+exp(2πik/N))/2`，

平均零子空间上的二范数为

`r_N=cos(π/N)`。

因此对每条正轨道和每个 `ε>0`，充分大的 `n` 满足

`||P_N x^(n+1)||₂ ≤ [cos(π/N)+ε] ||P_N x^n||₂`。

这不是全轨道精确比值定理。交替二值子空间的比值为 `0`；兼容的较短偶周期子空间继承小环动力学。对 `N>4` 的完整逐轨道精确速率分类仍为 `OPEN`。

任意 A/G 标签若保留同一个前向关联图，则连续严格均值的一般理论仍给出共识，但不变均值和专用 `S/Q` 恒等式可能改变。任意局部方向只有在依赖图强连通（结合自环即 ergodic）时才得到该一般结论；可约图没有无条件共识结论。

## 文献边界

本轮核对到 Pasteczka 2023 的 extended means 定理可直接覆盖“存在唯一连续严格不变均值并在紧集上一致收敛”的一般部分：<https://doi.org/10.1007/s00025-023-01922-6>。它不提供本映射的上述耗散恒等式、闭式极限或精确速率分类。

完整检索记录见 `literature-report.md`。准确表述是“本轮未检索到完全相同映射或相同速率结论”，而不是“从未有人研究”。因此所有新颖性判断保持 `NEEDS_EVIDENCE`。

## 已确认知识单元

- `KU-AGMRING-B-GLOBAL-CONVERGENCE`
- `KU-AGMRING-C-LIMIT-MEAN`
- `KU-AGMRING-D-EXACT-RATE`
- `KU-AGMRING-E-EVEN-CYCLES`

## 发布版入口

- B 排版修订版：`publication/proof-B.md`
- D 排版修订版：`publication/proof-D.md`
- 修订记录与静态检查：`publication/EDITORIAL-CHECK.md`

这些文件是非规范化发布视图；知识库仍绑定原始 `final-proof-B.md` 与 `final-proof-D.md` 的已验证精确哈希。
