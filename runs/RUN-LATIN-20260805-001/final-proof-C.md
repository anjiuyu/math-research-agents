# FinalProofArtifact C：经典界与拉丁方主指数渐近

- `run_id`: `RUN-LATIN-20260805-001`
- `artifact_id`: `FPA-LATIN-C-001`
- `artifact_version`: 1
- `producer_role`: `proof_constructor`
- `downstream_role`: `independent_verifier`
- `problem_ref`: `P-LATIN-20260805-001@1#sha256:a7e74cfa00b77e2475f029abdb50f54a7194030854506f51fb664f9091f24dc2`
- `proof_plan_ref`: `PT-LATIN-C-002#sha256:a14247ac74c3c2e45f6e75122afacb68c9eb8b154232e74fd5592c679b74f97e`
- `approval_ref`: `APPROVAL-LATIN-20260805-001`
- `proposition_id`: `P-LATIN-20260805-001`
- `status`: `COMPLETED`
- `freeze_status`: `FROZEN_FOR_VERIFICATION`

## 门禁与证据分层

批准摘要与计划文件实际 SHA-256 一致。批准工件没有另发逐义务摘要，故每个结果由批准计划摘要、义务 ID 和逐字陈述绑定。

本文件严格区分两层：

1. `VERIFIED_SOURCE_APPLICATION`：`PO-LATIN-C-001` 的永久式上下界直接应用批准来源 `RET-LATIN-007`，本轮不重证 Egorychev–Falikman 或 Brégman 定理。
2. `CURRENT_RUN_DERIVATION`：`PO-LATIN-C-002` 至 `C-005` 从该界出发，完整完成 Stirling 展开、求和误差、夹逼和等价改写。

全文 \(\log\) 表示自然对数。

## ProofResult `PO-LATIN-C-001`

**批准陈述（逐字）：** 对所有 n>=1，(n!)^(2n)/n^(n^2) <= L_n <= prod_{k=1}^n (k!)^(n/k)。

**状态：** `proved` via `VERIFIED_SOURCE_APPLICATION`

`RET-LATIN-007` 的已核验陈述以与 ProblemSpec 完全相同的对象 \(L_n\)（固定行、列、符号标号的 \(n\) 阶拉丁方数）和量词“每个正整数 \(n\)”给出
\[
\frac{(n!)^{2n}}{n^{n^2}}\le L_n\le\prod_{k=1}^n(k!)^{n/k}.
\]
来源定位为 Douglas S. Stones, *The Many Formulae for the Number of Latin Rectangles* (2010), §3 and §7, DOI `10.37236/487`。对象、量词和两端表达式均逐字匹配；无附加条件。此处只实例化批准结果，不声称本轮重证支撑该结果的永久式定理。

**闭合步骤：** 已批准、已核验来源的对象和条件与义务完全匹配。

## ProofResult `PO-LATIN-C-002`

**批准陈述（逐字）：** 经典下界的对数为 n^2 log n-2n^2+o(n^2)。

**状态：** `proved` by `CURRENT_RUN_DERIVATION`

下界 \(B_n^-=(n!)^{2n}/n^{n^2}\) 的对数为
\[
\log B_n^-=2n\log(n!)-n^2\log n.
\]
Stirling 估计以显式够用的余项写为
\[
\log(n!)=n\log n-n+O(\log(n+1)).
\]
代入得到
\[
\begin{aligned}
\log B_n^-
&=2n\bigl(n\log n-n+O(\log(n+1))\bigr)-n^2\log n\\
&=n^2\log n-2n^2+O(n\log(n+1))\\
&=n^2\log n-2n^2+o(n^2),
\end{aligned}
\]
因为 \(n\log(n+1)/n^2\to0\)。

**闭合步骤：** 从下界精确对数出发，余项明确为 \(O(n\log n)=o(n^2)\)。

## ProofResult `PO-LATIN-C-003`

**批准陈述（逐字）：** 经典上界的对数为 n^2 log n-2n^2+o(n^2)。

**状态：** `proved` by `CURRENT_RUN_DERIVATION`

令 \(B_n^+=\prod_{k=1}^n(k!)^{n/k}\)。则
\[
\log B_n^+=n\sum_{k=1}^n\frac{\log(k!)}k.
\]
对所有 \(k\ge1\)，同一 Stirling 余项给出
\[
\frac{\log(k!)}k=\log k-1+O\!\left(\frac{\log(k+1)}k\right).
\]
所以
\[
\log B_n^+
=n\sum_{k=1}^n\log k-n^2
+O\!\left(n\sum_{k=1}^n\frac{\log(k+1)}k\right).
\]
由 \(\log(k+1)\le \log(n+1)\) 及调和和 \(\sum_{k\le n}1/k=O(\log(n+1))\)，累计误差为 \(O(n\log^2(n+1))=o(n^2)\)。又 \(\sum_{k=1}^n\log k=\log(n!)=n\log n-n+O(\log(n+1))\)，故
\[
\begin{aligned}
\log B_n^+
&=n\bigl(n\log n-n+O(\log(n+1))\bigr)-n^2+o(n^2)\\
&=n^2\log n-2n^2+o(n^2).
\end{aligned}
\]

**闭合步骤：** 单项 Stirling 余项的总和至多 \(O(n\log^2 n)\)，严格小于 \(n^2\) 阶。

## ProofResult `PO-LATIN-C-004`

**批准陈述（逐字）：** log L_n=n^2 log n-2n^2+o(n^2)。

**状态：** `proved` by `CURRENT_RUN_DERIVATION`

由 `PO-LATIN-C-001` 且对数严格递增，
\[
\log B_n^-\le\log L_n\le\log B_n^+.
\]
`PO-LATIN-C-002` 与 `C-003` 说明两端都等于
\(a_n=n^2\log n-2n^2\) 加一个 \(o(n^2)\) 误差。因此
\[
\frac{\log L_n-a_n}{n^2}
\]
被两个都趋于 0 的量夹住，夹逼定理给出
\[
\log L_n=n^2\log n-2n^2+o(n^2).
\]

**闭合步骤：** 两端匹配到 \(o(n^2)\) 的对数界直接夹逼目标。

## ProofResult `PO-LATIN-C-005`

**批准陈述（逐字）：** L_n=(n/e^2+o(n))^(n^2)，且该式只表达对数主阶而非精确公式。

**状态：** `proved` by `CURRENT_RUN_DERIVATION`

`PO-LATIN-C-004` 等价于存在 \(\varepsilon_n\to0\) 使
\[
\log L_n=n^2(\log n-2+\varepsilon_n).
\]
指数化得到
\[
L_n=\left(ne^{-2}e^{\varepsilon_n}\right)^{n^2}.
\]
由于 \(e^{\varepsilon_n}=1+o(1)\)，括号内为
\[
\frac n{e^2}(1+o(1))=\frac n{e^2}+o(n).
\]
故
\[
L_n=\left(\frac n{e^2}+o(n)\right)^{n^2}.
\]
这里的 \(o(n)\) 位于随 \(n\) 变化的底数中；结论等价于对数精度 \(o(n^2)\)，并不推出 \(L_n/(n/e^2)^{n^2}\to1\)，更不是有限 \(n\) 的精确公式。

**闭合步骤：** 指数化和 \(e^{o(1)}=1+o(1)\) 给出获准形式，同时明确保持结论强度。

## 开放边界

- 本轮没有重证永久式上下界本身；它们是 `RET-LATIN-007` 的 `VERIFIED_SOURCE_APPLICATION`。
- 本轮完成的是从这些界到主指数渐近的 Stirling 推导。
- 不证明乘法因子尺度的逼近，不证明简单闭式不存在，不给出 \(n=12\) 精确值，不处理维数随 \(n\) 变化的高维问题。
- `main_problem_status`: `OPEN`。主问题的任意阶精确计数仍未关闭。
