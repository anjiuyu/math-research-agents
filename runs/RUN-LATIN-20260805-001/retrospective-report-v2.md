# RUN-LATIN-20260805-001 公开研究复盘 v2

- 报告：`RR-LATIN-20260805-001-V2`
- 角色：`research_retrospector`
- 生成时间：`2026-08-05T16:54:05+08:00`
- 运行终态：`completed`
- 复盘状态：`COMPLETED`
- 数学结果：四个知识单元保持 `CONFIRMED`；任意阶精确计数主问题保持 `OPEN`。
- 权限声明：本报告只读取本运行已提交的结构化工件和脱敏过程事件；未读取任何 Agent 的私有 memory、chain-of-thought、scratchpad 或未提交草稿；未修改 manifest、证明、验证、审稿决定或知识库状态。

## 一、v1 四项缺口的复核结论

| v1 缺口 | 后续证据 | v2 结论 |
|---|---|---|
| manifest 未终态 | `EV-LATIN-0031`；manifest 现为 `status: completed`、`completed_at: 2026-08-05T16:50:00+08:00`，并列出四个知识单元和 `FINAL-REPORT` | 已闭合，`resolved`。`[execution_fact]` |
| 后半程 `HandoffEdge` 缺失 | manifest 新增 `EDGE-LATIN-0010..0023`，覆盖 proof→verification、verification→review、review→storage、storage→retrospective | 已闭合，`resolved`。`[execution_fact]` |
| B v1 required actions 未落实 | `EV-LATIN-0026..0029`；`FPA-LATIN-B-002@2`、`VR-LATIN-B-002@1`、`AB-LATIN-B-003`、`AD-LATIN-B-003` 逐项满足 `AD-LATIN-B-001` 的三项要求 | 已闭合，`resolved`；不是豁免或静默收缩。`[artifact_fact + decision_rationale]` |
| 旧时间戳逆因果 | manifest 明示 `event_order_policy`：墙钟冲突时以 `parent_event_ids` 和事件列序为准；旧值保留 | 数学与流程终态不受阻断，但原墙钟值不可恢复，保留为非阻塞 `record_gap`。`[execution_fact]` |

`EV-LATIN-0032` 是本次 v2 复盘启动事件，manifest 中保持 `running`，因为本角色只读。其业务动作由本报告及同名 YAML 的实际生成闭合；该闭合只在本复盘工件中记录，不回写源账本。`[execution_fact: EV-LATIN-0032]`

## 二、结论摘要

本轮确认四个独立知识单元，且没有把其中任何一个升级为主问题的完整解：

1. `KU-LATIN-A-NORMALIZATION`：对所有 \(n\ge1\)，固定行、列、符号标号时
   \[
   L_n=n!(n-1)!R_n.
   \]
2. `KU-LATIN-B-EXACT-ENCODINGS`：\(L_n\) 等于强轴线三维 0-1 数组数、兼容的有序置换矩阵切片族数，且
   \[
   L_n=\left[\prod_{i,j}x_{ij}\right]\operatorname{per}(X)^n.
   \]
3. `KU-LATIN-C-BOUNDS-ASYMPTOTIC`：经典永久式界推出
   \[
   \log L_n=n^2\log n-2n^2+o(n^2),\qquad
   L_n=(n/e^2+o(n))^{n^2},
   \]
   后式只表达对数主阶，不是比值渐近。
4. `KU-LATIN-D-HIGH-DIMENSION`：强轴线高维 permutations 与有序、逐位置兼容的低一维切片族双射；\(P_2(n)=L_n\)；固定 \(d\) 时
   \[
   P_d(n)=(n/e^d+o(n))^{n^d}.
   \]

四项均由终态知识单元直接给出。A/C/D 分别绑定 `AD-LATIN-A-002`、`AD-LATIN-C-002`、`AD-LATIN-D-002`；B 的当前生命周期绑定 `AD-LATIN-B-003`。`[artifact_fact + decision_rationale]`

任意给定 \(n\) 的一般精确计数仍为 `OPEN`；简单闭式分支仍开放，\(n=12\) 精确值仍为 `NEEDS_EVIDENCE`。`[decision_rationale: D-LATIN-20260805-001; artifact_fact: knowledge-unit-A..D]`

## 三、问题形成期与来源归因

### 3.1 `USER_ORIGIN`

`ProblemGenesis` 的唯一选中版本是汇总后的用户原始工件。用户要求研究固定标号 \(n\) 阶拉丁方总数，明确不要求一般闭式，并授权精确值、等价模型、系数公式、递推/算法、上下界、渐近和明确定义的高维推广。用户同时给出二维排列、三维切片/投影、规范化关系 \(L_n=n!(n-1)!R_n\) 三组起点。`[artifact_fact: PG-LATIN-20260805-001, PGR-LATIN-20260805-001]`

更早逐轮对话、直觉的原始消息 ID 和时间戳不可用，故不得把这些材料归因给助手或 Agent 群体。`[unresolved/record_gap: PGAP-LATIN-001]`

### 3.2 `PRE_RUN_PROPOSAL` 与 `USER_ACCEPTED_REFINEMENT`

现有 genesis 未登记助手或调度器提出的运行前扩写，也未登记此类扩写的用户接受/拒绝事件；不能事后虚构。`[unresolved: PG-LATIN-20260805-001]`

### 3.3 `FORMALIZER_REFINEMENT`

形式化只做语义保持处理：把“任意阶”显式化为 \(n\in\mathbb Z_{\ge1}\)，把网格定义写成函数 \(A:[n]^2\to[n]\) 的行列排列条件，并冻结固定行、列、符号标号的计数约定。高维直觉因对象未唯一只登记为非阻断歧义。`[artifact_fact: CHG-LATIN-001..003, A-LATIN-002]`

### 3.4 `IN_RUN_DERIVATION`

运行内没有改变根目标，只把用户直觉派生为可验证子命题：常纤维规范化、强轴线三维 0-1 模型、兼容切片、永久式系数、逐行永久式界，以及强轴线高维 permutations。`[artifact_fact: STRUCT-LATIN-001,002,004,006,008; decision_rationale: D-LATIN-20260805-001]`

## 四、32 个登记事件的完整业务时间线

旧墙钟值原样保留；以下顺序依 manifest 列序与父事件边恢复，符合 `event_order_policy`。

1. `EV-LATIN-0001`：创建运行，根输入为 `USER-LATIN-001`。`[execution_fact]`
2. `EV-LATIN-0002`：生成并冻结 `ProblemGenesis` 与 `ProblemSpec`。`[execution_fact]`
3. `EV-LATIN-0003`：原始灵感独立提交 5 个候选和同期轨迹。`[execution_fact]`
4. `EV-LATIN-0004`：结构拓展独立提交 8 个候选和同期轨迹；其 `16:05` 时间戳与下游父子关系冲突，顺序以父引用为准。`[execution_fact + record_gap]`
5. `EV-LATIN-0005`：检索提交 11 条证据、用途矩阵和公开轨迹。`[execution_fact]`
6. `EV-LATIN-0006`：攻击首轮在限定窗口内未提交，状态 `ABSTAINED`。`[execution_fact]`
7. `EV-LATIN-0007`：新上下文攻击重试提交五项发现，含两个最小反例，状态 `COUNTEREXAMPLE_FOUND`。`[execution_fact]`
8. `EV-LATIN-0008`：导师消费四路探索，生成研究决定与候选账本。`[execution_fact]`
9. `EV-LATIN-0009`：证明规划首轮未提交，状态 `ABSTAINED`。`[execution_fact]`
10. `EV-LATIN-0010`：新上下文规划重试生成 A–D 四份计划，并修订初版范围错误。`[execution_fact]`
11. `EV-LATIN-0011`：导师批准四个只闭合各自知识单元的计划；主问题保持开放。`[execution_fact]`
12. `EV-LATIN-0012`：证明角色生成四份分离的冻结证明 A–D。`[execution_fact]`
13. `EV-LATIN-0013`：A 独立验证 `PASSED`。`[execution_fact]`
14. `EV-LATIN-0014`：B v1 独立验证 `PASSED`。`[execution_fact]`
15. `EV-LATIN-0015`：C 独立验证 `PASSED`。`[execution_fact]`
16. `EV-LATIN-0016`：D 独立验证 `PASSED`。`[execution_fact]`
17. `EV-LATIN-0017`：A v1 包因稳定 ID/摘要绑定不一致被 `QUARANTINE`。`[decision_rationale]`
18. `EV-LATIN-0018`：B v1 包因绑定失败被 `QUARANTINE`，并明确要求新证明版本、新独立验证、新包及保留旧记录。`[decision_rationale]`
19. `EV-LATIN-0019`：打包 v2 分离稳定内容摘要和完整文件摘要，生成 A–D 四个新包。`[execution_fact]`
20. `EV-LATIN-0020`：A v2 `ACCEPT`。`[decision_rationale]`
21. `EV-LATIN-0021`：B v2 曾 `ACCEPT`；此决定保留为历史记录，后续治理返工以 v3 生命周期取代知识单元绑定。`[decision_rationale]`
22. `EV-LATIN-0022`：C v2 `ACCEPT`。`[decision_rationale]`
23. `EV-LATIN-0023`：D v2 `ACCEPT`。`[decision_rationale]`
24. `EV-LATIN-0024`：四个知识单元首次写入受控存储。`[execution_fact]`
25. `EV-LATIN-0025`：v1 复盘以 `INCOMPLETE_TRACE` 报告四项过程缺口。`[execution_fact]`
26. `EV-LATIN-0026`：B 签发治理元数据修订版 `FPA-LATIN-B-002@2`，数学语义不变。`[execution_fact + artifact_fact]`
27. `EV-LATIN-0027`：新鲜隔离上下文对 B v2 证明生成 `VR-LATIN-B-002@1`，结论 `PASSED`。`[execution_fact + artifact_fact]`
28. `EV-LATIN-0028`：`AB-LATIN-B-003` 逐项登记 required actions 的满足证据，`AD-LATIN-B-003` 终态 `ACCEPT`。`[decision_rationale]`
29. `EV-LATIN-0029`：受控存储把 B 知识单元绑定更新到 v3 生命周期。`[execution_fact]`
30. `EV-LATIN-0030`：导师基于四个知识单元生成用户研究报告 `FINAL-REPORT`。`[execution_fact]`
31. `EV-LATIN-0031`：manifest 终态化并补齐缺失的后半程交接边。`[execution_fact]`
32. `EV-LATIN-0032`：v2 复盘在修复后的追踪状态上启动；本 MD 与 YAML 工件构成其业务完成证据，manifest 保持只读。`[execution_fact]`

队列 `Q-LATIN-0001` 按 `queued → running → completed` 转换，攻击重试使用 fresh context，没有把排队误报为研究失败。`[execution_fact]`

## 五、四路独立探索：全部候选及命运

### 5.1 原始灵感（5 项）

| 候选 | 关键测试 | 最终命运 |
|---|---|---|
| `IDEA-LATIN-RAW-001` 常纤维规范化 | 穷举 \(n\le4\) 得 \((L_n,R_n)=(1,1),(2,1),(12,1),(576,4)\) | `selected`，进入 A。`[artifact_fact + decision_rationale]` |
| `IDEA-LATIN-RAW-002` 永久式幂的全覆盖系数 | \(n=2,3\) 目标系数为 2、12 | `selected`，进入 B；必须携带跨切片逐格兼容。`[artifact_fact + decision_rationale]` |
| `IDEA-LATIN-RAW-003` 列禁集动态规划 | 逐行剪枝得到 1、2、12、576 | `limited`；保留为精确算法框架，未独立入库。`[decision_rationale]` |
| `IDEA-LATIN-RAW-004` 逐行永久界 | 允许矩阵为正则，小阶值落在候选界内 | `selected`，进入 C。`[artifact_fact + decision_rationale]` |
| `IDEA-LATIN-RAW-005` 轴线拉丁超立方 | \(H_{d,2}=2\)，重复切片暴露新增方向缺口 | `limited`，由 `STRUCT-LATIN-008` 精确替代后进入 D。`[artifact_fact + decision_rationale]` |

### 5.2 结构拓展（8 项）

| 候选 | 处置与下游价值 |
|---|---|
| `STRUCT-LATIN-001` 三维强轴线数组等价 | `advanced`，进入 B/D。 |
| `STRUCT-LATIN-002` 置换切片须满足 \(\sum_kP_k=J_n\) | `advanced`，纠正独立切片错误。 |
| `STRUCT-LATIN-003` 有序一因子分解 | `advanced`，连接图状态递推。 |
| `STRUCT-LATIN-004` 永久式系数 | `advanced`，进入 B。 |
| `STRUCT-LATIN-005` 剩余正则图递归 | `advanced`，但未独立入库；否定仅按度数连乘。 |
| `STRUCT-LATIN-006` 唯一两步规范化 | `advanced`，进入 A；排除额外列置换因子。 |
| `STRUCT-LATIN-007` 轨道须按稳定子加权 | `advanced`，作为同位/同构计数防误用边界。 |
| `STRUCT-LATIN-008` 高维兼容切片双射 | `advanced`，进入 D；明确只在相应特例恢复普通拉丁方。 |

本表各行均来自同期结构轨迹，证据标签为 `[artifact_fact]`。

### 5.3 攻击与反例（5 项）

| 攻击 | 结果 | 影响 |
|---|---|---|
| `ATK-LATIN-C1` 规范化 | 存活 | A 必须固定标号和确定性映射。 |
| `ATK-LATIN-C2` 三投影模型 | 核心存活但受限 | B 必须使用离散互异体素和支撑投影。 |
| `ATK-LATIN-C3` 独立置换切片 | \(n=2\) 最小反例，`rejected` | 触发两两不交且覆盖的兼容条件。 |
| `ATK-LATIN-C4` 常纤维无碰撞 | 受限版本存活 | 纤维必须指规范化映射的逆像集合。 |
| `ATK-LATIN-C5` 无约束高维堆叠 | \(n=2\) 最小反例，`rejected` | 触发逐位置横向排列条件。 |

本表各行均为 `[artifact_fact]`。

### 5.4 检索（11 项）

| 证据 | 条件匹配与实际用途 | 不能支持的结论 |
|---|---|---|
| `RET-LATIN-001` | `exact`；核验规范化关系，进入 A | 同构类统一因子、\(R_n\) 简单闭式 |
| `RET-LATIN-002` | `exact`；核验 11 阶原始枚举 | \(n\ge12\) 精确值、闭式不存在性 |
| `RET-LATIN-003` | `exact`；给出 \(n=1..11\) 表并交叉核验 | 独立证明、由未列项推出无人计算 |
| `RET-LATIN-004` | `exact`；永久式系数进入 B | 多项式时间、独立切片乘法 |
| `RET-LATIN-005` | `exact`；有限和反驳“没有公式” | 易计算闭式、其他闭式不存在 |
| `RET-LATIN-006` | `partial`；精确图状态递推 | 只依赖 \(n\) 的简单递推、低复杂度保证 |
| `RET-LATIN-007` | `exact`；上下界与主指数进入 C | 比值渐近、精细乘法误差 |
| `RET-LATIN-008` | `exact`；冻结强轴线高维对象 | 弱 Latin cube、统计采样、变维结论 |
| `RET-LATIN-009` | `exact`；固定维高维渐近进入 D | 有限阶精确值、\(d=d(n)\) |
| `RET-LATIN-010` | `exact` 但 `limited`；高维小阶旁证 | 普通 \(L_n\)、弱定义 |
| `RET-LATIN-011` | `partial`；只授权“本轮未命中” | 新颖性、不存在性、穷尽性 |

这些判断直接来自 `RUM-LATIN-20260805-001`。`[artifact_fact]`

## 六、否定与恢复链

1. **独立二维切片 → 兼容切片。** `ATK-LATIN-C3` 用两个相同恒等置换切片在 \(n=2\) 产生不满的 \(xy\) 投影；保留“单片为置换矩阵”，补入支撑两两不交并覆盖 \([n]^2\)，由 `STRUCT-LATIN-002`、B 证明和 B 验证闭合。`[artifact_fact]`
2. **无约束高维堆叠 → 逐位置兼容。** `ATK-LATIN-C5` 复制同一 2 阶拉丁方，使新增坐标线为常值；保留片内合法性，补入每个旧位置沿新坐标取遍 \([n]\)，由 `STRUCT-LATIN-008`、D 证明和 D 验证闭合。`[artifact_fact]`
3. **“没有公式” → 有精确表示但计算困难。** `RET-LATIN-004..006` 提供系数式、有限和和图状态递推；简单闭式仍开放，`RET-LATIN-011` 只允许限定覆盖内未命中。`[artifact_fact + decision_rationale]`
4. **部分知识单元误称关闭根问题 → scope-only 修订。** 初版计划错误增强终态；`ISS-LATIN-0002` 要求 A–D 分别只关闭自身知识单元，批准记录明确 `main_problem_status: OPEN`。`[execution_fact]`
5. **A/B v1 绑定隔离 → 稳定绑定。** A 通过 v2 打包闭合；B 先有 v2 打包接受记录，随后根据 v1 更强 required actions 签发新证明、重新验证并以 v3 生命周期最终绑定。`[decision_rationale]`

## 七、证明、验证与终态审稿

### A：规范化

证明依次完成唯一符号规范化、固定首行的唯一行规范化、直积编码、显式逆映射和计数；A 验证重查参数独立性、\(n=1\) 边界和 \(n\le4\) 枚举，结论 `PASSED`；`AD-LATIN-A-002` 在修复 stable-ref/exact-file 绑定后 `ACCEPT`。`[artifact_fact + decision_rationale]`

### B：强轴线、兼容切片与永久式系数

B 证明分别核对三类轴线、切片兼容、逆拼接、\(\operatorname{per}(X)^n\) 的有序展开和逐变量指数；v1 验证 `PASSED`。`AD-LATIN-B-001` 的数学、来源和范围门禁均通过，但绑定门禁失败，明确提出：

- 新证明须有稳定 ID、版本、`hash_scope`、`content_hash`；
- 修订后必须重新独立验证；
- 新包必须精确引用新报告并保留旧包/旧决定。

后续链逐项满足：`FPA-LATIN-B-002@2` 是 `governance_metadata_only` 新版本；`VR-LATIN-B-002@1` 在 fresh context 中重新验证为 `PASSED`；`AB-LATIN-B-003.requirement_disposition` 三项均为 `satisfied`；`AD-LATIN-B-003.previous_required_actions.status` 为 `SATISFIED` 并终态 `ACCEPT`；`KU-LATIN-B-EXACT-ENCODINGS` 现绑定 v2 proof/v2 verification/v3 review。`[artifact_fact + decision_rationale]`

因此 v1 所称“B required action 收缩依据缺失”已被后续实际履行取代，不再是开放缺口。v2 `AD-LATIN-B-002` 仍作为历史审计记录保留，不作为当前 B 知识单元绑定。`[artifact_fact]`

### C：经典界与主指数渐近

证明把经典界明确标作 `VERIFIED_SOURCE_APPLICATION`，再自足完成下界 \(O(n\log n)\)、上界 \(O(n\log^2n)\) 的误差估计、夹逼和指数化。验证核对来源条件与“不升级为比值渐近”的范围，结论 `PASSED`；`AD-LATIN-C-002` `ACCEPT`。`[artifact_fact + decision_rationale]`

### D：高维推广

证明冻结 \([n]^{d+1}\) 上的强轴线定义，自足完成 \(P_2(n)=L_n\) 和兼容切片双射，只把 Keevash 固定维渐近作为来源应用。验证核对维数平移、固定标号、有序切片和固定 \(d\) 量词，结论 `PASSED`；`AD-LATIN-D-002` `ACCEPT`。`[artifact_fact + decision_rationale]`

## 八、显式交接图

manifest 现登记 23 条边：

- `EDGE-LATIN-0001..0003`：formalizer → 原始灵感/结构拓展/检索；
- `EDGE-LATIN-0004..0007`：四路探索 → 导师选择；
- `EDGE-LATIN-0008`：导师决定 → 证明规划；
- `EDGE-LATIN-0009`：批准计划 → 证明构造；
- `EDGE-LATIN-0010..0013`：A/B/C/D 证明 → 独立验证；
- `EDGE-LATIN-0014..0016`：A/C/D 验证 → 科学审稿；
- `EDGE-LATIN-0017`：B 新证明 → B 新验证；
- `EDGE-LATIN-0018`：B 新验证 → B v3 审稿；
- `EDGE-LATIN-0019..0022`：A/B/C/D 终态审稿 → 受控存储；
- `EDGE-LATIN-0023`：四个知识单元 → v2 复盘。

这些边使 proof→verification→review→storage→retrospective 后半程不再需要事后推断。`[execution_fact]`

## 九、问题日志与系统观察

| 问题 | 处理与当前状态 |
|---|---|
| `ISS-LATIN-0001` 攻击首轮未提交 | fresh-context 缩约重试；`resolved`。 |
| `ISS-LATIN-0002` 初版计划范围过强 | scope-only 修订；`resolved`。 |
| `ISS-LATIN-0003` 规划首轮未提交 | fresh-context 重试；`resolved`。 |
| `ISS-LATIN-0004` A/B v1 绑定失败 | A v2、B v3 生命周期闭合；`resolved`。 |
| `ISS-LATIN-0005` B 治理 required actions | 新证明、新验证、新包、新审稿全部完成；`resolved`。 |
| `ISS-LATIN-0006` v1 追踪缺口 | manifest 终态化、补边、声明事件排序策略；`resolved_with_record_gap`。 |
| 旧结构事件墙钟逆因果 | 原值不可改写；按 `event_order_policy` 非阻塞处理；`record_gap`。 |
| 形成期更早对话缺失 | 只能归因到汇总后的用户原始工件；`record_gap`。 |
| B 验证首次未剪枝穷举超时 | 改用剪枝枚举；无结果尝试未参与结论；`resolved`。 |
| C 验证首次哈希 API 不兼容 | 改用兼容 SHA-256 API；`resolved`。 |

未发现新的数学错误、隔离违规、版本冲突或未闭合的审稿阻断项。`[artifact_fact]`

## 十、改进行动

1. **P0 / scheduler-maintainer**：未来写入事件时同时校验墙钟单调性与父子拓扑；若冲突，新增不可变的 `logical_sequence` 与 `timestamp_quality`，不要覆盖原时间。对应逆因果 `record_gap`。
2. **P0 / scheduler-maintainer**：把跨角色消费的 `HandoffEdge` 设为提交事务的必填副产物；本次已补齐，但应防止再次依赖终态修复。对应 `ISS-LATIN-0006`。
3. **P1 / admission-packager**：模板继续强制区分稳定 `content_hash` 与 `exact_file_hash`，并逐项生成 `requirement_disposition`。对应 `ISS-LATIN-0004/0005`。
4. **P1 / proof-planner**：计划模板默认 `closes_original_problem: false`，仅在有独立终态依据时允许改为 true。对应 `ISS-LATIN-0002`。
5. **P1 / genesis-maintainer**：保留逐轮用户/助手提案 ID、时间戳和接受证据，减少形成期来源缺口。对应 `PGAP-LATIN-001`。
6. **P2 / verification-tooling**：小阶枚举默认使用有预算的剪枝实现，并明确 `NO_RESULT` 不参与结论。对应 B 工具超时。

## 十一、仍开放的研究分支

- 任意 \(n\) 的容易计算简单闭式：`OPEN`；已有一般精确表达，不能声称“没有公式”。
- \(n=12\) 精确值：`NEEDS_EVIDENCE`；本轮核验至 \(n=11\)。
- 图状态递推/列禁集动态规划的有效对称压缩：保留开放，未形成独立知识单元。
- 同位类、同构类、主类的完整轨道枚举：未完成。
- 高维有限阶精确计数、精细次主项及 \(d=d(n)\) 变维渐近：未完成。
- 旧结构探索真实墙钟时间和 genesis 更早逐轮历史：不可由现有公开工件恢复，保留 `record_gap`。

## 十二、追踪性与完成声明

- manifest：`runs/RUN-LATIN-20260805-001/manifest.yaml#sha256:5f86ba68946760c4bfdb01b4ddb82554d3499c7a83cbf5e43fc454c723afde28`
- v1 MD：`retrospective-report.md#sha256:79f88b3f56f9dfbc393b45961cefb1be265a8bb217b8347f905d0f0e7b27caf9`
- v1 YAML：`retrospective-report.yaml#sha256:7946a522c2c71fe7b4c774bab691a009bd61abfb0537aff68a322c9374295fc2`
- 已覆盖事件：`EV-LATIN-0001..EV-LATIN-0032`，共 32 项。
- 已覆盖交接：`EDGE-LATIN-0001..EDGE-LATIN-0023`，共 23 条。
- 已覆盖队列：`Q-LATIN-0001`。
- 已覆盖终态知识单元：A、B、C、D。
- 缺失事件 ID：无。
- 未支持主张：未声称一般闭式不存在、\(n=12\) 从未被计算、主问题已关闭、变维渐近成立或任何 Agent 具有未公开动机。

**报告状态：`COMPLETED`。** v1 的前三项过程缺口已由后续事件闭合；旧时间戳冲突按 manifest 的排序策略保留为非阻塞 `record_gap`。四个数学结论及其终态审稿不变，主问题保持 `OPEN`。
