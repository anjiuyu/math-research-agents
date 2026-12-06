# A. 文献与新颖性调查

状态：`NEEDS_EVIDENCE`（针对“精确映射或精确速率是否已有出处”）；一般理论的适用性证据为 `VERIFIED_SOURCE`。

## 检索结论分层

1. **可直接适用的一般理论。** Pasteczka, *Invariance Property for Extended Means*（2023）的 extended mean-type mapping 定理覆盖稀疏局部均值：本题的基均值是 `(A,G,A,G)`，索引族是 `((1,2),(2,3),(3,4),(4,1))`。四个二元均值连续且严格；依赖图含每个顶点的自环，并含有向 Hamilton 环，因而不可约且非周期。该定理可推出对角收敛、唯一连续严格不变均值以及紧集上一致收敛；单调性和正齐次性也可继承。来源：https://doi.org/10.1007/s00025-023-01922-6

2. **可在弱收缩性确认后适用的一般理论。** Matkowski–Pasteczka, *Mean-type Mappings and Invariance Principle*（2021）把有限维 mean-type mapping 的轨道收敛与不变均值唯一性联系起来；本题的弱收缩性不能只由“每个坐标是严格二元均值”直接推出，需由上一条图定理或本轮直接证明补足。来源：https://doi.org/10.7153/mia-2021-24-15

3. **相似但不能直接套用。** Matkowski（1999）的经典 mean-type mapping 理论通常把坐标均值视为全变量严格均值；本题每个坐标忽略两个变量，存在稀疏假设差异。来源：https://journals.us.edu.pl/index.php/AMSIL/article/view/14150

4. **相似的混合算术—几何共识。** Krause（2006）的 arithmetic-geometric discrete systems 属于同一邻近方向，但所展示的模型使用不同的权重/稠密结构，并未给出本题的精确坐标映射。来源：https://doi.org/10.1080/10236190500457811

5. **相似的迭代均值收敛率。** Pasteczka（2016）研究全输入 quasi-arithmetic Gaussian products 的快收敛估计；本题是稀疏环形局部映射，其速率结论不可直接迁移。来源：https://doi.org/10.4064/cm6479-2-2016

6. **其他邻近但不同的模型。** Krause（2009）的 proper compromise/consensus 定理要求一步严格缩小凸包，而本题例如 `(a,a,b,b)` 会保留原极值，故不能直接应用。连续时间 geometric-mean consensus 与本题的离散异质 A/G 系统也不同。Borchardt 四变量 AGM 的坐标公式同样不同。

## 精确匹配与新颖性边界

- 本轮没有定位到与
  `((a+b)/2, sqrt(bc), (c+d)/2, sqrt(da))`
  完全相同的公开映射。
- 本轮也没有定位到该精确映射的欧氏投影误差比值、异常初值全集或 `cos(pi/N)` 偶数环分类。
- 以上只能写成“**本轮未检索到**”，不能写成“从未被研究”或“新定理”。替代记号、非英语文献和未数字化资料仍可能存在。
- 因此：全局收敛可视为已有一般理论的具体实例，同时本轮提供直接证明；极限均值的专门界、精确速率分类与自然偶数环结论，在完成独立验证前只属于本轮推导，且新颖性均标记为 `NEEDS_EVIDENCE`。
