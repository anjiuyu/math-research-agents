# FinalProofArtifact D：高维强轴线推广、兼容切片与固定维渐近

- `run_id`: `RUN-LATIN-20260805-001`
- `artifact_id`: `FPA-LATIN-D-001`
- `artifact_version`: 1
- `producer_role`: `proof_constructor`
- `downstream_role`: `independent_verifier`
- `problem_ref`: `P-LATIN-20260805-001@1#sha256:a7e74cfa00b77e2475f029abdb50f54a7194030854506f51fb664f9091f24dc2`
- `proof_plan_ref`: `PT-LATIN-D-002#sha256:e8106ef27a200bd3adac028420604cecbe06747423a6006e347f5ee047743cf7`
- `approval_ref`: `APPROVAL-LATIN-20260805-001`
- `proposition_id`: `P-LATIN-20260805-001`
- `status`: `COMPLETED`
- `freeze_status`: `FROZEN_FOR_VERIFICATION`

## 门禁与证据分层

批准摘要与计划文件实际 SHA-256 一致。批准工件没有另发逐义务摘要，故每个结果由批准计划摘要、义务 ID 和逐字陈述绑定。定义、二维双射和切片递归由本轮自足证明；`PO-LATIN-D-007` 的 Keevash 渐近仅标记为 `VERIFIED_SOURCE_APPLICATION`，不声称本轮重证。

## ProofResult `PO-LATIN-D-001`

**批准陈述（逐字）：** 采用 RET-LATIN-008 的约定：d 维 permutation 是 [n]^(d+1) 上的 0-1 数组，且每条坐标轴线之和为 1；P_d(n) 计数其固定标号实例。

**状态：** `proved`

对整数 \(d\ge1\)，本文件固定如下定义：\(d\) 维 permutation 是函数
\[
T:[n]^{d+1}\to\{0,1\},
\]
使得对每个坐标方向 \(r\in\{0,\ldots,d\}\)，固定其余 \(d\) 个坐标后都有
\[
\sum_{x_r=1}^n T(x_0,\ldots,x_d)=1.
\]
所有 \(d+1\) 个坐标均使用固定标号 \([n]\)，\(P_d(n)\) 定义为这种数组的数量。这完整登记了 `RET-LATIN-008` 的强轴线约定；它不是只要求若干平面边际平衡的弱定义。

**闭合步骤：** 数组维数、值域、全部轴线量词和固定标号计数均已明确。

## ProofResult `PO-LATIN-D-002`

**批准陈述（逐字）：** 在该约定下，2 维 permutations 与 n 阶拉丁方双射，故 P_2(n)=L_n。

**状态：** `proved`

给定拉丁方 \(A:[n]^2\to[n]\)，定义
\[
T(i,j,k)=1\iff A(i,j)=k.
\]
固定 \((i,j)\) 的 \(k\)-轴线恰一个 1，因为 \(A\) 是函数；固定 \((i,k)\) 的 \(j\)-轴线恰一个 1，因为符号 \(k\) 在第 \(i\) 行恰出现一次；固定 \((j,k)\) 的 \(i\)-轴线同理由列条件得到。故 \(T\) 是 2 维 permutation。

反之，三类轴线和为 1 的 \(T\) 对每个 \((i,j)\) 唯一选出 \(k\)，定义 \(A(i,j)=k\)；另外两类轴线保证每个符号在每行、每列各出现一次，故 \(A\) 为拉丁方。两构造逐条目互逆，并且三个坐标的固定标号分别对应行、列、符号标号。因此 \(P_2(n)=L_n\)。

**闭合步骤：** 指示数组编码及其逆映射已对全部轴线自足核对。

## ProofResult `PO-LATIN-D-003`

**批准陈述（逐字）：** 固定一个坐标值所得的每个切片都是一个 (d-1) 维 permutation。

**状态：** `proved`

设 \(d\ge2\)，\(T\) 为 \([n]^{d+1}\) 上的 \(d\) 维 permutation。任选坐标方向 \(r\) 及值 \(t\in[n]\)，固定 \(x_r=t\) 得到 \([n]^d\) 上的切片 \(S_t\)。在切片内任选一个剩余坐标方向 \(s\ne r\)，并固定其他 \(d-1\) 个剩余坐标；所得轴线正是原数组中方向 \(s\)、同时满足 \(x_r=t\) 的一条完整轴线。原强轴线条件给出其和为 1。对每个 \(s\ne r\) 都成立，故 \(S_t\) 是 \((d-1)\) 维 permutation。

**闭合步骤：** 切片内每条轴线均被识别为原数组的一条完整轴线。

## ProofResult `PO-LATIN-D-004`

**批准陈述（逐字）：** 同一坐标方向的 n 个切片满足逐位置兼容：每个剩余坐标位置在全部切片中恰出现一个 1。

**状态：** `proved`

仍固定切片方向 \(r\)。对任一剩余坐标位置
\(y=(x_0,\ldots,x_{r-1},x_{r+1},\ldots,x_d)\in[n]^d\)，各切片在该位置的值为 \(S_t(y)=T(x_r=t,y)\)。当 \(t\) 遍历 \([n]\) 时，这些条目恰构成原数组方向 \(r\) 的一条轴线，故
\[
\sum_{t=1}^n S_t(y)=1.
\]
因条目为 0-1 值，这就是说该位置在全部切片中恰出现一个 1。

**闭合步骤：** 跨切片同一位置精确等于被固定坐标方向的一条轴线。

## ProofResult `PO-LATIN-D-005`

**批准陈述（逐字）：** 任意按固定坐标值标号的 n 个 (d-1) 维 permutations，若满足逐位置恰一的兼容条件，则可唯一拼成 d 维 permutation。

**状态：** `proved`

设 \(S_t:[n]^d\to\{0,1\}\)（\(t\in[n]\)）为按切片值标号的 \(n\) 个 \((d-1)\) 维 permutations，并满足对每个 \(y\in[n]^d\)，\(\sum_tS_t(y)=1\)。定义拼接数组
\[
T(x_r=t,y)=S_t(y).
\]
沿方向 \(r\) 的轴线和由兼容条件等于 1。沿任意其他方向 \(s\ne r\) 的轴线固定在某一切片 \(t\) 内，其和由 \(S_t\) 的 \((d-1)\) 维 permutation 条件等于 1。因此 \(T\) 满足全部 \(d+1\) 类强轴线条件，是 \(d\) 维 permutation。每个条目都必须等于所属切片的相应条目，所以拼接唯一。

**闭合步骤：** 跨片方向和片内方向分开核对，覆盖全部轴线并给出唯一性。

## ProofResult `PO-LATIN-D-006`

**批准陈述（逐字）：** P_d(n) 等于满足逐位置兼容条件的、按标号排列的 n 元 (d-1) 维 permutation 切片族数量。

**状态：** `proved`

固定任一坐标方向。由 `PO-LATIN-D-003` 与 `D-004`，每个 \(d\) 维 permutation 的按值标号切片构成满足逐位置恰一条件的 \(n\) 元 \((d-1)\) 维 permutation 族。由 `PO-LATIN-D-005`，每个这样的带标号兼容族唯一拼回一个 \(d\) 维 permutation。取切片与拼接逐条目互逆，故形成双射，计数相等。

特别注意，兼容条件是双射成立的必要组成；结论不等于 \(P_d(n)=P_{d-1}(n)^n\)。

**闭合步骤：** 自足的取片/拼接互逆双射闭合精确递归描述。

## ProofResult `PO-LATIN-D-007`

**批准陈述（逐字）：** 对每个固定 d，P_d(n)=(n/e^d+o(n))^(n^d)；该结论不覆盖 d 随 n 变化。

**状态：** `proved` via `VERIFIED_SOURCE_APPLICATION`

批准来源 `RET-LATIN-009` 以 `PO-LATIN-D-001` 完全相同的强轴线定义和固定标号计数 \(P_d(n)\) 陈述：对每个固定维数 \(d\)，当 \(n\to\infty\) 时
\[
P_d(n)=\left(\frac{n}{e^d}+o(n)\right)^{n^d}.
\]
来源定位为 Peter Keevash, *The Existence of Designs II* (2018), Theorem 1.8, arXiv `1802.05900`。其条件明确要求 \(d\) 固定、\(n\to\infty\)、每条坐标线恰一个 1，与本义务逐项匹配。本轮仅应用该已核验来源，不重证 Keevash 定理，也不把它外推到 \(d=d(n)\)。

**闭合步骤：** `VERIFIED_SOURCE_APPLICATION`；定义与固定维量词逐项匹配。

## ProofResult `PO-LATIN-D-008`

**批准陈述（逐字）：** 强轴线高维推广兼容二维拉丁方，具有逐位置兼容切片的精确递归描述，并在固定 d 时满足 P_d(n)=(n/e^d+o(n))^(n^d)。

**状态：** `proved`

`PO-LATIN-D-002` 自足证明 \(d=2\) 与标号拉丁方双射；`PO-LATIN-D-006` 自足证明任意 \(d\ge2\) 的对象与按标号排列、逐位置兼容的 \(n\) 个低一维切片形成互逆双射；`PO-LATIN-D-007` 通过 `VERIFIED_SOURCE_APPLICATION` 给出每个固定 \(d\) 的主指数渐近。三项在共同的强轴线定义和固定标号约定下合取，恰得到获准陈述。没有加入无兼容堆叠，也没有加入变维渐近。

**闭合步骤：** 二维特例、精确切片双射和固定维来源应用三项合取，范围完全一致。

## 开放边界

- Keevash 渐近是 `VERIFIED_SOURCE_APPLICATION`，不是本轮重证；本轮自足完成的是二维指标双射与一般兼容切片双射。
- 不覆盖弱平面平衡的 Latin cube，不覆盖无兼容条件的切片堆叠，不给出有限阶高维精确计数，不证明 \(d=d(n)\) 时的渐近。
- 不证明简单闭式不存在，也不提供或证明 \(n=12\) 的精确拉丁方数。
- `main_problem_status`: `OPEN`。高维推广结果与主问题的任意阶精确计数均不等于关闭主问题。
