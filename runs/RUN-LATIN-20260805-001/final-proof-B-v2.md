# FinalProofArtifact B：三维强轴线模型与永久式系数

- `run_id`: `RUN-LATIN-20260805-001`
- `artifact_id`: `FPA-LATIN-B-002`
- `artifact_version`: 2
- `producer_role`: `proof_constructor`
- `downstream_role`: `independent_verifier`
- `problem_ref`: `P-LATIN-20260805-001@1#sha256:a7e74cfa00b77e2475f029abdb50f54a7194030854506f51fb664f9091f24dc2`
- `proof_plan_ref`: `PT-LATIN-B-002#sha256:ce02e9af6bf43851fa42baf2e9ad0ce295024957aa76eab6f97e942125fca3a5`
- `approval_ref`: `APPROVAL-LATIN-20260805-001`
- `proposition_id`: `P-LATIN-20260805-001`
- `status`: `COMPLETED`
- `freeze_status`: `FROZEN_FOR_VERIFICATION`
- `hash_scope`: `SHA-256 of the UTF-8 encoding of the full document after normalizing CRLF and CR line endings to LF and omitting exactly the single line whose literal prefix is "- \`content_hash\`:"; all other lines are retained in order and the final LF is preserved`
- `content_hash`: `sha256:9dcc885e2d246d0fca9c56d59366209a3d43e593440453855d6c0f8fd0bc239d`

## 门禁与记号

批准摘要与计划文件实际 SHA-256 一致。批准工件没有另发逐义务摘要，故每个结果由批准计划摘要、义务 ID 和下列逐字陈述绑定。令 \(X=(x_{ij})_{i,j\in[n]}\) 为含 \(n^2\) 个彼此独立交换不定元的矩阵，并令
\[
\operatorname{per}(X)=\sum_{\pi\in S_n}\prod_{i=1}^n x_{i,\pi(i)}.
\]

## ProofResult `PO-LATIN-B-001`

**批准陈述（逐字）：** 映射 A 对应的 0-1 数组 T(i,j,k)=1 当且仅当 A(i,j)=k；A 是拉丁方当且仅当 T 的每条坐标轴线之和均为 1。

**状态：** `proved`

由函数 \(A\) 定义 \(T(i,j,k)=\mathbf 1_{A(i,j)=k}\)。固定 \((i,j)\) 时，\(A(i,j)\) 有且仅有一个值，故 \(\sum_kT(i,j,k)=1\)。固定 \((i,k)\) 时，\(\sum_jT(i,j,k)=1\) 等价于符号 \(k\) 在第 \(i\) 行恰出现一次；对所有 \(k\) 成立即该行是 \([n]\) 的排列。固定 \((j,k)\) 时同理，\(\sum_iT(i,j,k)=1\) 等价于符号 \(k\) 在第 \(j\) 列恰出现一次。因此拉丁条件推出三类轴线和均为 1。

反之，若一个 0-1 数组三类轴线和均为 1，则第一类轴线为每个 \((i,j)\) 唯一选出一个 \(k\)，从而唯一恢复函数 \(A(i,j)=k\)。第二、第三类轴线分别保证每个符号在每行、每列恰出现一次，所以恢复的 \(A\) 是拉丁方。两构造逐格互逆。

**闭合步骤：** 三类轴线分别与函数性、行排列性、列排列性逐项等价。

## ProofResult `PO-LATIN-B-002`

**批准陈述（逐字）：** 固定 k 的切片 M_k=(T(i,j,k)) 是置换矩阵，且全部切片两两不交并逐格覆盖 n×n 网格。

**状态：** `proved`

固定 \(k\)。对每个 \(i\)，轴线条件 \(\sum_jT(i,j,k)=1\) 说明 \(M_k\) 每行恰有一个 1；对每个 \(j\)，\(\sum_iT(i,j,k)=1\) 说明每列恰有一个 1。因此 \(M_k\) 是置换矩阵。对每格 \((i,j)\)，条件 \(\sum_kT(i,j,k)=1\) 说明在所有带标号切片中恰有一片在该格取 1；所以切片支撑两两不交，并且其并集覆盖整个网格。

**闭合步骤：** 三类轴线和分别给出片内行列唯一性与跨片逐格唯一覆盖。

## ProofResult `PO-LATIN-B-003`

**批准陈述（逐字）：** 任意按 k 标号的 n 个两两不交且逐格覆盖的置换矩阵可唯一拼成满足强轴线条件的三维 0-1 数组及一个拉丁方。

**状态：** `proved`

给定按 \(k\in[n]\) 标号的置换矩阵 \(M_k\)，定义 \(T(i,j,k)=M_k(i,j)\)。每个 \(M_k\) 是置换矩阵，故固定 \((i,k)\) 或 \((j,k)\) 的轴线和为 1。逐格恰被一片覆盖说明固定 \((i,j)\) 时 \(\sum_kT(i,j,k)=1\)。因此 \(T\) 满足全部强轴线条件；由 `PO-LATIN-B-001` 唯一得到 \(A(i,j)=k\iff M_k(i,j)=1\)。数组条目已被切片逐项规定，故拼接唯一。取切片再拼接以及拼接再取切片都逐条目为恒等。

**闭合步骤：** 显式拼接给出逆映射、全部轴线检查和唯一性。

## ProofResult `PO-LATIN-B-004`

**批准陈述（逐字）：** per(X)^n 的展开项由按顺序标号的 n 个置换矩阵组成，其单项式记录各网格变量被这些矩阵使用的次数。

**状态：** `proved`

按永久式定义直接展开：
\[
\operatorname{per}(X)^n
=\sum_{(\pi_1,\ldots,\pi_n)\in S_n^n}
\prod_{k=1}^n\prod_{i=1}^n x_{i,\pi_k(i)}.
\]
第 \(k\) 个置换 \(\pi_k\) 对应置换矩阵 \(M_k(i,j)=\mathbf1_{j=\pi_k(i)}\)，且因乘积的因子位置 \(k\) 有序，它们正是按 \(k\) 标号的 \(n\) 个置换矩阵。变量 \(x_{ij}\) 在相应单项式中的指数为
\[
m_{ij}=|\{k\in[n]:\pi_k(i)=j\}|=\sum_{k=1}^nM_k(i,j),
\]
即该网格位置被使用的次数。

**闭合步骤：** 展开索引、切片标号和每个变量指数均已显式识别。

## ProofResult `PO-LATIN-B-005`

**批准陈述（逐字）：** 展开项贡献单项式 prod_{i,j}x_ij 当且仅当相应 n 个置换矩阵两两不交且逐格覆盖。

**状态：** `proved`

由 `PO-LATIN-B-004`，目标单项式 \(\prod_{i,j}x_{ij}\) 出现当且仅当对每个 \((i,j)\) 都有 \(m_{ij}=1\)。这恰好说每格被 \(n\) 个矩阵中的唯一一个使用，即支撑两两不交且逐格覆盖。永久式及其幂的所有展开系数均为非负整数，每个有序置换元组贡献 1，故不存在符号抵消，也没有额外权重。

**闭合步骤：** 逐变量指数比较给出充要条件，非负系数排除抵消。

## ProofResult `PO-LATIN-B-006`

**批准陈述（逐字）：** L_n 等于强轴线三维 0-1 数组数、兼容的有序置换矩阵切片族数，并满足 L_n=[prod_{i,j}x_ij]per(X)^n。

**状态：** `proved`

`PO-LATIN-B-001` 给出标号拉丁方与强轴线三维 0-1 数组的双射；`PO-LATIN-B-002` 与 `PO-LATIN-B-003` 给出这些数组与按符号 \(k\) 标号、两两不交且逐格覆盖的置换矩阵族的双射；`PO-LATIN-B-004` 与 `PO-LATIN-B-005` 说明目标系数恰逐个计数同一批有序矩阵族。因此
\[
L_n
=\#\{\text{强轴线三维 0-1 数组}\}
=\#\{\text{兼容的有序置换矩阵切片族}\}
=\left[\prod_{i,j=1}^n x_{ij}\right]\operatorname{per}(X)^n.
\]

**闭合步骤：** 两个显式双射与系数逐项计数串联，三种计数完全相同。

## 来源与开放边界

- 永久式系数公式与 `RET-LATIN-004`（Stones, Theorem 5.1）一致，但本文件已经从永久式定义自足推导，不把文献陈述当作省略双射的替代品。
- “兼容”必含逐格恰一条件；本证明不允许独立任取 \(n\) 个置换矩阵。
- 本知识单元给出精确等价模型和系数表示，不证明其可多项式时间计算，不证明简单闭式不存在，不给出 \(n=12\) 精确值，也不处理变维渐近。
- `main_problem_status`: `OPEN`。

## Change log

- `revision`: `FPA-LATIN-B-001@1` → `FPA-LATIN-B-002@2`
- `change_class`: `governance_metadata_only`
- `description`: 纯治理元数据修订：签发新的稳定工件 ID 与版本，补充明确的 `hash_scope` 和可复算的 `content_hash`。六个 ProofResult、数学推导、结论、来源说明与开放边界均与 v1 语义完全相同。
- `trigger_ref`: `AD-LATIN-B-001/findings/R-B-001`
- `semantic_effect`: `none`
