# FinalProofArtifact：偶数环上的交替算术—几何均值迭代

```yaml
artifact_id: FPA-AGMRING-E-001
artifact_type: FinalProofArtifact
artifact_version: 1
run_id: RUN-AGMRING-20260803-001
producer_role: proof_constructor
downstream_role: independent_verifier
proposition_id: P-AGMRING-001:E
status: COMPLETED
proof_plan_ref:
  artifact_id: PT-AGMRING-E-001
  file: runs/RUN-AGMRING-20260803-001/proof-plan-E.yaml
  byte_sha256: dddd4a44101c0e7da605f2e19ebdc86ea8c58a59fc59768d70a22003bd09e789
  obligation_digest: sha256:b2da68b6e56899654262044a465ce75dc4d19a734ac320813d9522e12595cd9d
parent_artifact_refs:
  - P-AGMRING-001@1#sha256:97b9340d05b129922b4529aef6b9b7130807795ebe1ad61f03a5a6cf53dad30a
  - AE-AGMRING-E-001@1#byte-sha256:d7edbac9fff8a05e4dd7d603bc45cd8ec2cb449b8745e892db316238e35294af
  - KU-AGMRING-B-GLOBAL-CONVERGENCE#byte-sha256:95c1edd182f3b78fafb373ce13b115ab92940660800d5874ee46b4c997127872
  - KU-AGMRING-C-LIMIT-MEAN#byte-sha256:e08188f18d19599edcbe6394ba610c2b4c5ba9314b4d8069393853ca280ba955
  - KU-AGMRING-D-EXACT-RATE#byte-sha256:a9e255e4f0aebaaab0feb2dd47b94d948ad656df59dd244574b7028cff67c3c5
isolation_attestation: >-
  只消费冻结 ProblemSpec、获准 E 证据、指定摘要的获准 ProofPlan、三个已确认知识单元，
  以及为核对 RET-AGMRING-002 所指一般定理而访问的原始论文；未读取其他 Agent 私有
  memory、验证策略或未批准草稿。
```

## 1. 输入绑定与门禁核验

1. `problem-spec.yaml` 的逐字节 SHA-256 为
   `691745d83b928b05d463ae6ad05f2e1fc05553cc64bd508c0e3cc6a8a67573dc`；其中冻结工件自报
   `content_hash` 为 `sha256:97b9340d05b129922b4529aef6b9b7130807795ebe1ad61f03a5a6cf53dad30a`。
2. 获准计划 `proof-plan-E.yaml` 的逐字节 SHA-256 与调度输入逐字匹配：
   `dddd4a44101c0e7da605f2e19ebdc86ea8c58a59fc59768d70a22003bd09e789`。
3. `PT-AGMRING-E-001` 的十五项义务均为 `status: approved`，共同审批人为
   `research_mentor`，审批时间为 `2026-08-03T14:22:00+08:00`，共同义务摘要为
   `sha256:b2da68b6e56899654262044a465ce75dc4d19a734ac320813d9522e12595cd9d`。
4. 十五项义务的 `proposition_id` 均逐字等于 `P-AGMRING-001:E`；以下按证明树的拓扑顺序
   闭合依赖，最后闭合根义务 `PO-E-015`。
5. 一般扩展均值定理的本地引用标识为 `RET-AGMRING-002`。工作区未提供以该标识命名的独立
   报告文件；本证明仅为核对该定理而查验其原始开放获取论文：Paweł Pasteczka,
   “Invariance Property for Extended Means”, *Results in Mathematics* 78, 146 (2023),
   DOI `10.1007/s00025-023-01922-6`，具体使用 Definition (3.1)、关联图定义、Proposition 1
   与 Theorem 2。原文假设在第 9 节逐项匹配。

## 2. 记号与最终定理

固定任意偶数 (N=2m\ge2)，指标均模 (N) 解释，并取代表元 (1,\ldots,N)。令

\[
A(u,v)=\frac{u+v}{2},\qquad G(u,v)=\sqrt{uv},
\]

且

\[
(F_Nx)_i=
\begin{cases}
A(x_i,x_{i+1}),&i\text{ 为奇数},\\
G(x_i,x_{i+1}),&i\text{ 为偶数}.
\end{cases}
\tag{2.1}
\]

当 (N=2) 时，两条有向坐标对正是 ((1,2)) 与 ((2,1))，故 (2.1) 是经典二元 AGM
迭代。写

\[
S(x)=\sum_{i=1}^N x_i,\quad Q(x)=\prod_{i=1}^N x_i,\quad
A_N(x)=\frac{S(x)}N,\quad G_N(x)=Q(x)^{1/N}.
\]

再令 ({\bf1}=(1,\ldots,1)^T)，

\[
P_N=I-\frac1N{\mathbf{1}}{\bf1}^T,
\qquad (Sh)_i=h_{i+1},
\qquad W_N=\frac{I+S}{2},
\qquad r_N=\cos\frac\pi N.
\]

**定理（冻结自然约定下的偶数环推广）。** 对每个 (x\in(0,\infty)^N)，存在唯一
(K_N(x)>0) 使

\[
F_N^n(x)\longrightarrow K_N(x){\bf1}.
\tag{2.2}
\]

每个正的有限周期轨道都是对角不动点。函数 (K_N) 满足：

- (K_N\circ F_N=K_N)，且 (G_N\le K_N\le A_N)，任一端点取等当且仅当输入为常向量；
- (G_N(F_N^nx)\uparrow K_N(x))，(A_N(F_N^nx)\downarrow K_N(x))；
- (K_N) 连续、一次正齐次、每个坐标严格递增、凹但不凸，并在任意偶数步旋转下不变；
- 两条耗散展开式 (8.1)、(8.2) 成立；
- 任一正对角点的导数为 (W_N)，其平均零子空间上的二范数为 (r_N)。对每个
  \(\varepsilon>0\) 及每条正轨道，存在 (n_0) 使
  \[
  \|P_Nx^{(n+1)}\|_2\le(r_N+\varepsilon)\|P_Nx^{(n)}\|_2\quad(n\ge n_0).
  \tag{2.3}
  \]

这里 (2.3) 只是最终上因子，不是全轨道精确比值断言。交替二值子空间具有经典 AGM 的
二次收敛，横向误差比趋于 (0)；兼容的偶周期子空间继承较小偶数环动力学。对 (N>4)，
完整的逐轨道精确比值分类保持 **OPEN**。

在扩展范围中，任意 A/G 标签排列只有在保持同一前向关联图时才套用一般定理；任意局部方向
只有在其依赖图强连通（本地自环使其自动非周期）时才推出共识。可约依赖图不作共识断言。

## 3. `PO-E-001`：两条耗散恒等式及等号集合

> **获准陈述（逐字）：** For N=2m under the frozen forward convention, establish the stated S- and Q-dissipation identities and show that their equality loci are respectively the even G-edge equalities and the odd A-edge equalities, whose intersection is exactly the consensus diagonal.

**步骤 E001-S1（有限和恒等式）。** 奇数边与偶数边各自都是顶点集的一个完美匹配。因此

\[
\begin{aligned}
S(x)-S(F_Nx)
&=\sum_{i\ {\rm even}}\left(\frac{x_i+x_{i+1}}2-\sqrt{x_ix_{i+1}}\right)\\
&=\frac12\sum_{i\ {\rm even}}(\sqrt{x_i}-\sqrt{x_{i+1}})^2.
\end{aligned}
\tag{3.1}
\]

所以 (S(F_Nx)\le S(x))，等号当且仅当

\[
x_i=x_{i+1}\qquad(i\ {\rm even}).
\tag{3.2}
\]

**步骤 E001-S2（有限积恒等式）。** 偶数边与奇数边都是完美匹配，故

\[
\prod_{i\ {\rm even}}\sqrt{x_ix_{i+1}}=\sqrt{Q(x)},\qquad
\prod_{i\ {\rm odd}}\sqrt{x_ix_{i+1}}=\sqrt{Q(x)}.
\]

于是

\[
\frac{Q(F_Nx)}{Q(x)}
=\prod_{i\ {\rm odd}}
\frac{x_i+x_{i+1}}{2\sqrt{x_ix_{i+1}}}\ge1.
\tag{3.3}
\]

由二元 AM–GM 的等号条件，(3.3) 取等当且仅当

\[
x_i=x_{i+1}\qquad(i\ {\rm odd}).
\tag{3.4}
\]

**步骤 E001-S3（交集）。** (3.2) 与 (3.4) 合在一起给出环上每一对相邻坐标相等；环连通，
故交集恰为 ({c{\mathbf{1}}:c>0})。当 (N=2) 时，偶边 ((2,1)) 与奇边 ((1,2))
分别给出同一个等式 (x_1=x_2)，结论仍成立。

```yaml
proof_result:
  result_id: PR-AGMRING-E-001
  obligation_id: PO-E-001
  obligation_digest: sha256:b2da68b6e56899654262044a465ce75dc4d19a734ac320813d9522e12595cd9d
  status: proved
  closing_step_id: E001-S3
  matches_statement_verbatim: true
  unresolved: []
```

## 4. `PO-E-002`：任意偶数环的直接全局收敛与周期轨道

> **获准陈述（逐字）：** Using only the S/Q monotonicity and equality information, prove directly that every positive orbit of F_N for even N converges to a positive consensus and that every positive finite periodic orbit is diagonal.

令 (x^{(n)}=F_N^n(x))，(S_n=S(x^{(n)}))，(Q_n=Q(x^{(n)}))。

**步骤 E002-S1（远离边界的紧陷阱）。** 由 (3.1)、(3.3)，(S_n\downarrow S_\infty)，
(Q_n\uparrow Q_\infty)。又 (Q_n\ge Q_0>0)、每个坐标不超过 (S_0)，所以对每个
(i,n)，

\[
\frac{Q_0}{S_0^{N-1}}\le x_i^{(n)}\le S_0.
\tag{4.1}
\]

轨道因而包含在 ((0,\infty)^N) 内的一个紧盒中；其 (omega)-极限集非空。

**步骤 E002-S2（每个极限点同时落入两个等号集）。** 取子列
(x^{(n_j)}\to y)。连续性给出 (x^{(n_j+1)}\to F_Ny)，同时

\[
S(y)=S(F_Ny)=S_\infty,\qquad Q(y)=Q(F_Ny)=Q_\infty.
\]

由 E001-S1、E001-S2 的双向等号条件，(y) 同时满足全部偶边等式和全部奇边等式；由
E001-S3，(y=c{\mathbf{1}})。此外 (S(y)=S_\infty) 强制 (c=S_\infty/N)，故所有
(omega)-极限点都是同一个向量。由 (4.1)，(c>0)。紧轨道只有一个聚点即意味着整条轨道
收敛，从而得到 (2.2)。这是对任意偶数 (N) 的直接证明，没有调用未经核验的推广定理。

**步骤 E002-S3（有限周期轨道）。** 若 (x^{(p)}=x^{(0)})，则

\[
S_0\ge S_1\ge\cdots\ge S_p=S_0,
\qquad
Q_0\le Q_1\le\cdots\le Q_p=Q_0.
\]

每一步两式均取等，因此周期中的每个点同时属于 (3.2)、(3.4)，从而是对角向量；对角向量
由 (F_N) 固定。

```yaml
proof_result:
  result_id: PR-AGMRING-E-002
  obligation_id: PO-E-002
  obligation_digest: sha256:b2da68b6e56899654262044a465ce75dc4d19a734ac320813d9522e12595cd9d
  status: proved
  closing_step_id: E002-S3
  matches_statement_verbatim: true
  unresolved: []
```

## 5. `PO-E-003`：极限均值、端点等号与嵌套界

> **获准陈述（逐字）：** Define K_N by the consensus limit and establish F_N-invariance, G_N<=K_N<=A_N, constant-only equality at either endpoint, and the nested convergence G_N(F_N^n x) upward to K_N and A_N(F_N^n x) downward to K_N.

**步骤 E003-S1（定义与不变性）。** 由 PO-E-002 定义 (K_N(x)) 为 (2.2) 的公共坐标。
删去轨道首项不改变极限，故

\[
K_N(F_Nx)=K_N(x).
\tag{5.1}
\]

**步骤 E003-S2（嵌套界）。** 由 (3.1)、(3.3)，

\[
A_N(F_N^nx)=\frac{S_n}{N}\downarrow\frac{NK_N(x)}N=K_N(x),
\]

\[
G_N(F_N^nx)=Q_n^{1/N}\uparrow(K_N(x)^N)^{1/N}=K_N(x).
\tag{5.2}
\]

取 (n=0) 即 (G_N(x)\le K_N(x)\le A_N(x))。

**步骤 E003-S3（算术端点仅常向量取等）。** 若 (A_N(x)=K_N(x))，则 (5.2) 中的
递减序列从首项起恒等于极限，所以 (S_0=S_1=S_2)。由第一次等号，
(x_i=x_{i+1}) 对每个偶数 (i)。令 (y=F_Nx)，第二次等号又给
(y_i=y_{i+1}) 对每个偶数 (i)。此时

\[
y_i=x_i,\qquad y_{i+1}=\frac{x_{i+1}+x_{i+2}}2=\frac{x_i+x_{i+2}}2,
\]

故 (x_i=x_{i+2})。沿偶数指标绕环并结合偶边配对，得到所有坐标相等。反向显然。

**步骤 E003-S4（几何端点仅常向量取等）。** 若 (G_N(x)=K_N(x))，则
(Q_0=Q_1=Q_2)。第一次等号给 (x_i=x_{i+1}) 对每个奇数 (i)。令
(y=F_Nx)，第二次等号给 (y_i=y_{i+1}) 对每个奇数 (i)，而

\[
y_i=x_i,\qquad y_{i+1}=\sqrt{x_{i+1}x_{i+2}}=\sqrt{x_ix_{i+2}}.
\]

正性使 (x_i=x_{i+2})，再沿环与奇边配对即得常向量。反向显然。(N=2) 时任一配对
等式已经给出常向量，亦包含在上述论证中。

```yaml
proof_result:
  result_id: PR-AGMRING-E-003
  obligation_id: PO-E-003
  obligation_digest: sha256:b2da68b6e56899654262044a465ce75dc4d19a734ac320813d9522e12595cd9d
  status: proved
  closing_step_id: E003-S4
  matches_statement_verbatim: true
  unresolved: []
```

## 6. `PO-E-004`：连续性、齐次性与逐坐标严格单调性

> **获准陈述（逐字）：** Verify the applicable continuous strict extended-means theorem hypotheses for the forward even-cycle system and use them to establish that K_N is continuous, positively homogeneous, and strictly increasing in each coordinate.

**步骤 E004-S1（逐项核对外部定理假设）。** 使用来源 `SRC-RET-002-PRIMARY` 的 Theorem 2：

1. 区间是 (I=(0,\infty))，(p=N\in\mathbb N)，({\bf d}=(2,\ldots,2))。
2. 第 (i) 个基均值是二元 (A) 或 (G)。二者在 (I^2) 上连续；输入不等时均严格位于
   两输入之间，故是严格均值。
3. 取 (alpha_i=(i,i+1))。按原文关联图定义，边为 (i\to i) 与 (i+1\to i)。其中
   (i\to i) 是每点自环；边 (i+1\to i) 构成遍历全部顶点的有向环。因此图强连通
   （原文称 irreducible），且因存在长度 (1) 的环而非周期，故是 ergodic。
4. (A,G) 对每个变量非降并且一次正齐次。

故原文 Theorem 2 的全部假设成立。它给出迭代在紧集上一致收敛到连续不变严格均值；由
PO-E-002 的极限唯一性，该均值就是 (K_N)。因此 (K_N) 连续且坐标非降。齐次性也可直接
核对：(F_N(tx)=tF_N(x))，令 (n\to\infty) 得

\[
K_N(tx)=tK_N(x)\qquad(t>0).
\tag{6.1}
\]

**步骤 E004-S2（严格次序传播）。** 若 (x\le y) 且至少一个坐标严格，则因为 (A,G)
都对每个正变量严格递增，严格坐标集合 (D) 经一次迭代至少扩张为

\[
D\longmapsto D\cup(D-1).
\]

至多 (N-1) 步后，

\[
u:=F_N^{N-1}(y)>v:=F_N^{N-1}(x)
\tag{6.2}
\]

逐坐标严格成立。正性使 (t:=\min_i u_i/v_i>1)，从而 (u\ge tv)。利用 E004-S1
所得非降性、(6.1) 与不变性，

\[
K_N(y)=K_N(u)\ge K_N(tv)=tK_N(v)>K_N(v)=K_N(x).
\tag{6.3}
\]

特别地，只增大任意一个坐标就严格增大 (K_N)。

```yaml
proof_result:
  result_id: PR-AGMRING-E-004
  obligation_id: PO-E-004
  obligation_digest: sha256:b2da68b6e56899654262044a465ce75dc4d19a734ac320813d9522e12595cd9d
  status: proved
  closing_step_id: E004-S2
  matches_statement_verbatim: true
  unresolved: []
```

## 7. `PO-E-005` 与 `PO-E-006`：凹而不凸、偶数步旋转对称

### 7.1 `PO-E-005`

> **获准陈述（逐字）：** Establish that K_N is concave on the positive cone but is not convex.

**步骤 E005-S1（凹性）。** (A) 是仿射且坐标非降。对 (G(u,v)=\sqrt{uv})，其 Hessian
二次型为

\[
(p,q)\nabla^2G(u,v)(p,q)^T
=-\frac1{4\sqrt{uv}}
\left(\sqrt{\frac vu}p-\sqrt{\frac uv}q\right)^2\le0,
\]

故 (G) 凹且坐标非降。因此 (F_N) 的每个坐标函数凹且坐标非降。若一个向量映射的坐标
凹，而外层映射坐标凹且非降，则其复合仍逐坐标凹；归纳得 (F_N^n) 的每个坐标均凹。
对任意 (x,y>0)、(0\le\theta\le1)，令 (n\to\infty)，由逐点收敛得到

\[
K_N(\theta x+(1-\theta)y)
\ge\theta K_N(x)+(1-\theta)K_N(y).
\tag{7.1}
\]

**步骤 E005-S2（显式非凸见证）。** 固定 (0<\delta<1)，取

\[
x=(1+\delta,1-\delta,1,\ldots,1),\quad
y=(1-\delta,1+\delta,1,\ldots,1).
\]

二者正、非恒定，且 (A_N(x)=A_N(y)=1)，所以由 PO-E-003 的严格端点条件，
(K_N(x)<1)、(K_N(y)<1)。但 ((x+y)/2={\bf1})，故

\[
K_N\left(\frac{x+y}2\right)=1>\frac{K_N(x)+K_N(y)}2,
\]

这严格违反凸性不等式。

```yaml
proof_result:
  result_id: PR-AGMRING-E-005
  obligation_id: PO-E-005
  obligation_digest: sha256:b2da68b6e56899654262044a465ce75dc4d19a734ac320813d9522e12595cd9d
  status: proved
  closing_step_id: E005-S2
  matches_statement_verbatim: true
  unresolved: []
```

### 7.2 `PO-E-006`

> **获准陈述（逐字）：** Prove that K_N is invariant under rotation by any even number of sites (equivalently under the generator rotating by two sites).

**步骤 E006-S1。** 令 ((Rx)_i=x_{i+2})。因 (i) 与 (i+2) 同奇偶，直接由 (2.1)
得 (F_NR=RF_N)。于是

\[
F_N^n(Rx)=R(F_N^nx)\longrightarrow R(K_N(x){\bf1})=K_N(x){\bf1}.
\]

极限唯一性给 (K_N(Rx)=K_N(x))。(R) 的幂恰为所有偶数步旋转。这里没有声称一般的
一步旋转对称；(N=2) 时两步旋转就是恒等置换。

```yaml
proof_result:
  result_id: PR-AGMRING-E-006
  obligation_id: PO-E-006
  obligation_digest: sha256:b2da68b6e56899654262044a465ce75dc4d19a734ac320813d9522e12595cd9d
  status: proved
  closing_step_id: E006-S1
  matches_statement_verbatim: true
  unresolved: []
```

## 8. `PO-E-007`：两条收敛耗散级数

> **获准陈述（逐字）：** Derive the two convergent orbit-dissipation representations: the arithmetic representation of K_N with coefficient 1/(2N), and the logarithmic-geometric representation of log K_N with coefficient 1/N.

把 (x^{(n)}=F_N^n(x)) 代入 (3.1)，从 (n=0) 到 (M-1) 望远镜求和，再令
(M\to\infty)，由 (S_M\to NK_N(x)) 得

\[
\boxed{
K_N(x)=A_N(x)-\frac1{2N}\sum_{n=0}^{\infty}
\sum_{i\ {\rm even}}
\left(\sqrt{x_i^{(n)}}-\sqrt{x_{i+1}^{(n)}}\right)^2.}
\tag{8.1}
\]

各项非负，部分和由 (S_0-S_M\le S_0) 控制，所以级数收敛。

对 (3.3) 取对数并望远镜求和，利用
(Q_M\to K_N(x)^N>0)，得到

\[
\boxed{
\log K_N(x)=\log G_N(x)+\frac1N\sum_{n=0}^{\infty}
\sum_{i\ {\rm odd}}
\log\frac{x_i^{(n)}+x_{i+1}^{(n)}}
{2\sqrt{x_i^{(n)}x_{i+1}^{(n)}}}.}
\tag{8.2}
\]

对数项由 AM–GM 非负，部分和等于
(N^{-1}(\log Q_M-\log Q_0))，故收敛到有限端点
(\log K_N-\log G_N)。

```yaml
proof_result:
  result_id: PR-AGMRING-E-007
  obligation_id: PO-E-007
  obligation_digest: sha256:b2da68b6e56899654262044a465ce75dc4d19a734ac320813d9522e12595cd9d
  status: proved
  closing_step_id: E007-S2
  matches_statement_verbatim: true
  unresolved: []
```

## 9. `PO-E-008` 与 `PO-E-009`：对角线性化和傅里叶谱

### 9.1 `PO-E-008`

> **获准陈述（逐字）：** At every positive diagonal point, compute the derivative of F_N and identify it with the adjacent averaging operator W_N=(I+S)/2, noting that the derivatives of the A and G coordinates coincide there.

在 (c>0) 处，

\[
DA_{(c,c)}(u,v)=\frac{u+v}{2},\qquad
DG_{(c,c)}(u,v)=\frac12u+\frac12v.
\]

故对任意 (h\in\mathbb R^N)，

\[
[DF_N(c{\mathbf{1}})h]_i=\frac{h_i+h_{i+1}}2,\qquad
DF_N(c{\mathbf{1}})=W_N=\frac{I+S}{2}.
\tag{9.1}
\]

({\rm span}\{{\bf1}\}) 是特征值 (1) 的共识方向；平均零子空间
(H_N={\bf1}^{\perp}) 被 (S,W_N) 保持。

```yaml
proof_result:
  result_id: PR-AGMRING-E-008
  obligation_id: PO-E-008
  obligation_digest: sha256:b2da68b6e56899654262044a465ce75dc4d19a734ac320813d9522e12595cd9d
  status: proved
  closing_step_id: E008-S1
  matches_statement_verbatim: true
  unresolved: []
```

### 9.2 `PO-E-009`

> **获准陈述（逐字）：** Diagonalize W_N by the discrete Fourier basis, obtain lambda_k=(1+exp(2*pi*i*k/N))/2, and prove that its Euclidean operator norm on the mean-zero transverse subspace is r_N=cos(pi/N).

令 (omega=e^{2\pi i/N})，(v^{(k)}_j=\omega^{k(j-1)})，(0\le k<N)。则

\[
Sv^{(k)}=\omega^k v^{(k)},\qquad
W_Nv^{(k)}=\lambda_kv^{(k)},\qquad
\lambda_k=\frac{1+e^{2\pi ik/N}}2.
\tag{9.2}
\]

傅里叶基正交，故 (W_N) 正规。(k=0) 是共识模态；在 (H_N) 上只取
(k=1,\ldots,N-1)，且

\[
|\lambda_k|=\left|\cos\frac{\pi k}{N}\right|.
\]

离 (0\pmod N) 最近的非零频率是 (k=1,N-1)，所以

\[
\|W_N|_{H_N}\|_{2\to2}
=\max_{1\le k<N}|\lambda_k|
=\cos\frac\pi N=r_N.
\tag{9.3}
\]

特别地，(N=2) 时唯一横向特征值为 (0=r_2)；(N=4) 时为
(r_4=1/\sqrt2)。

```yaml
proof_result:
  result_id: PR-AGMRING-E-009
  obligation_id: PO-E-009
  obligation_digest: sha256:b2da68b6e56899654262044a465ce75dc4d19a734ac320813d9522e12595cd9d
  status: proved
  closing_step_id: E009-S2
  matches_statement_verbatim: true
  unresolved: []
```

## 10. `PO-E-010` 与 `PO-E-011`：最终非线性上因子及其尺度

### 10.1 `PO-E-010`

> **获准陈述（逐字）：** For every positive nonconstant orbit and every epsilon>0, establish an n_0 such that ||P_N x^(n+1)||_2 <= (r_N+epsilon)||P_N x^(n)||_2 for all n>=n_0, where P_N is orthogonal projection onto the mean-zero transverse subspace.

固定正初值 (x) 与 (\varepsilon>0)，写其极限为 (c{\mathbf{1}})，并令

\[
a_n=\frac1N S(x^{(n)}),\qquad z_n=P_Nx^{(n)},\qquad
x^{(n)}=a_n{\mathbf{1}}+z_n.
\]

由 PO-E-002，(a_n\to c)、(z_n\to0)。(F_N) 在正锥内是 (C^1)，而由 (9.1)，
(DF_N(a{\mathbf{1}})=W_N) 对所有 (a>0) 都成立。取包含
({a{\mathbf{1}}:c/2\le a\le3c/2}) 的小紧邻域。导数一致连续，故邻域可取得足够小，使

\[
\|F_N(a{\mathbf{1}}+z)-a{\mathbf{1}}-W_Nz\|_2\le
\varepsilon\|z\|_2
\tag{10.1}
\]

对该邻域内的 (a{\mathbf{1}}+z)（(z\in H_N)）一致成立。具体地，(10.1) 来自线段积分式

\[
F_N(a{\mathbf{1}}+z)-F_N(a{\mathbf{1}})-W_Nz
=\int_0^1[DF_N(a{\mathbf{1}}+tz)-W_N]z\,dt.
\]

取 (n_0) 使所有 (n\ge n_0) 的 (x^{(n)}) 落入该邻域。因正交投影范数为 (1)，
(W_NH_N\subset H_N)，由 (9.3) 得

\[
\begin{aligned}
\|P_Nx^{(n+1)}\|_2
&=\|P_NF_N(a_n{\mathbf{1}}+z_n)\|_2\\
&\le\|W_Nz_n\|_2+\varepsilon\|z_n\|_2\\
&\le(r_N+\varepsilon)\|P_Nx^{(n)}\|_2.
\end{aligned}
\]

余项估计沿整条轨道尾部一致；即使某步已经落在对角线上，两边同为 (0)，不等式仍成立。
本步骤没有推出极限比值等于 (r_N)。

```yaml
proof_result:
  result_id: PR-AGMRING-E-010
  obligation_id: PO-E-010
  obligation_digest: sha256:b2da68b6e56899654262044a465ce75dc4d19a734ac320813d9522e12595cd9d
  status: proved
  closing_step_id: E010-S2
  matches_statement_verbatim: true
  unresolved: []
```

### 10.2 `PO-E-011`

> **获准陈述（逐字）：** Deduce r_4=1/sqrt(2), r_N tends to 1 as N tends to infinity through even values, and 1-r_N is asymptotic to pi^2/(2N^2).

由 (r_N=\cos(\pi/N))，

\[
r_4=\cos\frac\pi4=\frac1{\sqrt2},\qquad
\lim_{N\to\infty,\ 2\mid N}r_N=1.
\]

再由 (1-\cos t\sim t^2/2)（(t\to0)），

\[
1-r_N=1-\cos\frac\pi N\sim\frac{\pi^2}{2N^2}.
\tag{10.2}
\]

```yaml
proof_result:
  result_id: PR-AGMRING-E-011
  obligation_id: PO-E-011
  obligation_digest: sha256:b2da68b6e56899654262044a465ce75dc4d19a734ac320813d9522e12595cd9d
  status: proved
  closing_step_id: E011-S1
  matches_statement_verbatim: true
  unresolved: []
```

## 11. `PO-E-012`：交替二值与偶周期子环异常

> **获准陈述（逐字）：** Classify the approved rate exceptions without asserting a universal exact ratio: alternating two-value data form an invariant classical AGM subsystem with asymptotic error ratio 0, compatible even-periodic coordinate subspaces inherit the corresponding smaller-ring dynamics and may have smaller rates, and the complete exact all-orbit ratio classification for N>4 remains OPEN.

**步骤 E012-S1（交替二值子空间）。** 定义

\[
E_2=\{(a,b,a,b,\ldots,a,b):a,b>0\}.
\]

由 (2.1)，

\[
F_N(a,b,a,b,\ldots)=(A(a,b),G(a,b),A(a,b),G(a,b),\ldots),
\]

故 (E_2) 不变且与经典二元 AGM 共轭。若 (a_n\ne b_n)，则

\[
\frac{\|P_Nx^{(n+1)}\|_2}{\|P_Nx^{(n)}\|_2}
=\frac{|A(a_n,b_n)-G(a_n,b_n)|}{|a_n-b_n|}
=\frac{|\sqrt{a_n}-\sqrt{b_n}|}{2(\sqrt{a_n}+\sqrt{b_n})}
\longrightarrow0.
\tag{11.1}
\]

所以该非恒定子系统的横向误差比为 (0)，而不是一般线性化半径 (r_N)。

**步骤 E012-S2（兼容偶周期子空间）。** 令偶数 (L\mid N)，定义重复嵌入

\[
(\iota_{N,L}y)_i=y_{\,i\bmod L}.
\]

因为 (L) 为偶数，重复后奇偶标签一致，逐坐标核对得

\[
F_N\iota_{N,L}=\iota_{N,L}F_L.
\tag{11.2}
\]

重复向量的均值不变，故

\[
P_N\iota_{N,L}=\iota_{N,L}P_L,\qquad
\|\iota_{N,L}v\|_2=\sqrt{N/L}\,\|v\|_2.
\tag{11.3}
\]

于是，只要分母非零，(N) 环上该子空间的相邻横向范数比逐项等于 (L) 环的比值。
这严格证明了较小偶数环动力学的继承。例：(L=2) 给出 (11.1)；若 (4\mid N)，则由已确认
知识单元 `KU-AGMRING-D-EXACT-RATE`，(L=4) 的非交替轨道可具有精确比值
(1/\sqrt2<\cos(\pi/N))（当 (N>4)）。

**步骤 E012-S3（范围审计）。** (10.1) 只给最终上界；线性化谱也不能排除首阶模态系数消失、
非线性耦合或周期子空间降阶。因此本产物不声称所有非恒定轨道的精确比值都是 (r_N)。
对 (N=2)，所有非恒定数据都属于二元 AGM 情形；对 (N=4)，已确认知识单元给出交替类比值
(0)、其余类比值 (1/\sqrt2)。对每个 (N>4)，完整的全轨道精确比值分类明确保持
**OPEN**。

```yaml
proof_result:
  result_id: PR-AGMRING-E-012
  obligation_id: PO-E-012
  obligation_digest: sha256:b2da68b6e56899654262044a465ce75dc4d19a734ac320813d9522e12595cd9d
  status: proved
  closing_step_id: E012-S3
  matches_statement_verbatim: true
  unresolved: []
```

## 12. `PO-E-013`：固定前向关联图上的任意 A/G 标签排列

> **获准陈述（逐字）：** For any assignment of A/G labels on the same forward incidence graph, verify the continuous strict extended-means theorem hypotheses and conclude consensus, while recording that K and the special S/Q Lyapunov identities may change but the diagonal Jacobian W_N is unchanged.

固定任意标签 (sigma_i\in\{A,G\})，令

\[
(F_N^\sigma x)_i=\sigma_i(x_i,x_{i+1}).
\]

每个 (sigma_i) 都是 ((0,\infty)) 上连续严格的二元均值；索引仍为
(alpha_i=(i,i+1))，故关联图仍有全部自环及有向 Hamilton 环，正是 E004-S1 已核对的 ergodic
图。来源 `SRC-RET-002-PRIMARY` 的 Theorem 2 因而适用，给出

\[
(F_N^\sigma)^n(x)\longrightarrow K_N^\sigma(x){\bf1}.
\]

这里的结论以“同一前向关联图、每个标签仍为连续严格均值”为明确条件。标签排列改变后，
(K_N^\sigma) 一般可能改变；(3.1)、(3.3) 使用了奇、偶边分别构成指定 A/G 完美匹配，故也
不把那两条特殊恒等式迁移到任意 (sigma)。另一方面，(A,G) 在正对角处的微分相同，所以

\[
DF_N^\sigma(c{\mathbf{1}})=W_N
\]

对每个标签排列都成立。

```yaml
proof_result:
  result_id: PR-AGMRING-E-013
  obligation_id: PO-E-013
  obligation_digest: sha256:b2da68b6e56899654262044a465ce75dc4d19a734ac320813d9522e12595cd9d
  status: proved
  closing_step_id: E013-S2
  matches_statement_verbatim: true
  unresolved: []
```

## 13. `PO-E-014`：全局反向共轭与任意局部方向的条件边界

> **获准陈述（逐字）：** Handle orientation changes by proving that reversal of every edge is permutation-conjugate to the forward convention, and by formulating and verifying the sufficient continuous-strict-means plus ergodic/strongly-connected dependency-graph hypotheses for arbitrary local orientations; make no consensus assertion for reducible dependency graphs.

**步骤 E014-S1（全局反向的显式共轭）。** 记冻结标签为 (M_i=A)（奇 (i)）或
(M_i=G)（偶 (i)），并定义

\[
(F_N^-x)_i=M_i(x_i,x_{i-1}).
\]

令 (phi(i)\equiv2-i\pmod N)，取 (1,\ldots,N) 中代表元，并令
((Jx)_i=x_{\phi(i)})。因 (N) 偶，(phi) 保持奇偶；且 (J^2=I)、
(phi(\phi(i)+1)=i-1)。因此逐坐标有

\[
(JF_NJx)_i
=M_{\phi(i)}(x_i,x_{i-1})
=M_i(x_i,x_{i-1})
=(F_N^-x)_i.
\tag{13.1}
\]

所以 (F_N^-=JF_NJ^{-1})，全局反向与前向系统置换共轭。

**步骤 E014-S2（任意局部方向的一般定理条件）。** 对每个 (i) 选
(s_i\in\{-1,+1\})，并令

\[
(H x)_i=M_i(x_i,x_{i+s_i}),
\]

其中每个 (M_i) 是 (A) 或 (G)（更一般地，可取任意 ((0,\infty)) 上连续严格二元
均值）。其关联图按原始论文定义具有边

\[
i\to i,\qquad i+s_i\to i.
\tag{13.2}
\]

若该图强连通，则所有自环使它自动非周期，故它 ergodic；连续严格均值假设与
`SRC-RET-002-PRIMARY` Theorem 2 的其余假设也逐项满足，于是且仅在这些已核对的充分条件下，
(H^n(x)) 收敛到共识。

在上述“每坐标恰选一个左右邻点”的最近邻类中，若 (N>2)，强连通事实上迫使所有方向
一致：去掉自环后共有 (N) 条边且每点入度为 (1)；强连通迫使每点出度至少为 (1)，故
每点出度恰为 (1)，非自环部分必须是覆盖全部顶点的一个有向环，而无向底图只有顺、逆两个
这种 Hamilton 定向。混合方向因而产生可约图。无论是否采用这一特化刻画，本证明对任何可约
依赖图都**不作共识断言**；原始论文也展示了非 ergodic 图可能具有多个不变均值或非共识极限。

```yaml
proof_result:
  result_id: PR-AGMRING-E-014
  obligation_id: PO-E-014
  obligation_digest: sha256:b2da68b6e56899654262044a465ce75dc4d19a734ac320813d9522e12595cd9d
  status: proved
  closing_step_id: E014-S2
  matches_statement_verbatim: true
  unresolved: []
```

## 14. `PO-E-015`：逻辑装配与量词/范围审计

> **获准陈述（逐字）：** Assemble the even-cycle theorem under the frozen natural convention, its K_N properties and series, the Fourier linearization and eventual upper rate bound, and the conditionally stated arrangement/orientation extensions, preserving every declared OPEN and novelty boundary.

**步骤 E015-S1（装配）。** PO-E-001 至 PO-E-003 给出任意偶数 (N) 的直接全局收敛、
周期轨道分类与 (K_N) 的基本均值性质；PO-E-004 至 PO-E-007 给出连续性、齐次性、逐坐标
严格递增、凹而不凸、偶数步旋转对称及两条级数；PO-E-008 至 PO-E-011 给出完整傅里叶
线性化、(r_N) 与最终非线性上因子；PO-E-012 明确处理两种降阶机制；PO-E-013、014 只在
逐项核验的一般定理条件下陈述标签与方向扩展。因此第 2 节的定理正文逐项成立。

**步骤 E015-S2（量词与开放边界审计）。** 本证明的主定理量词是“每个偶数
(N\ge2)、每个正初值”；(2.3) 的量词是“固定轨道后，对每个 (\varepsilon>0)，存在依赖于
轨道与 (\varepsilon) 的 (n_0)”。没有把它加强为一致于所有初值的 (n_0)，也没有把上界
加强为精确比值。以下范围保持未解决：

1. (N>4) 的完整逐轨道精确比值分类：**OPEN**；
2. 一般 (K_N) 的闭式：**OPEN**；
3. 该偶数环结果的新颖性：**NEEDS_EVIDENCE**；“检索未发现”不构成新颖性证明；
4. 任意局部方向的可约依赖图：无无条件共识结论；
5. 任意 A/G 标签排列下的具体不变均值与特殊 (S/Q) 恒等式：未与冻结交替系统等同。

这五点都不是对已批准义务的证明缺口，而是 ProblemSpec/ProofPlan 明令保留的结论边界。

```yaml
proof_result:
  result_id: PR-AGMRING-E-015
  obligation_id: PO-E-015
  obligation_digest: sha256:b2da68b6e56899654262044a465ce75dc4d19a734ac320813d9522e12595cd9d
  status: proved
  closing_step_id: E015-S2
  matches_statement_verbatim: true
  unresolved: []
```

## 15. 义务状态总表

| 义务 | 状态 | 闭合步骤 | 关键内容 |
|---|---|---|---|
| PO-E-001 | proved | E001-S3 | (S/Q) 恒等式、双向等号集、(N=2) |
| PO-E-002 | proved | E002-S3 | 紧陷阱、直接 (omega)-极限证明、周期轨道 |
| PO-E-003 | proved | E003-S4 | (K_N)、不变性、嵌套界、端点严格性 |
| PO-E-004 | proved | E004-S2 | 一般定理全部假设、连续/齐次/坐标严格单调 |
| PO-E-005 | proved | E005-S2 | 凹性及显式非凸见证 |
| PO-E-006 | proved | E006-S1 | 两步旋转交换关系 |
| PO-E-007 | proved | E007-S2 | 系数 (1/(2N))、(1/N) 的两级数 |
| PO-E-008 | proved | E008-S1 | (DF_N(c{\mathbf{1}})=W_N) |
| PO-E-009 | proved | E009-S2 | 傅里叶特征值及横向范数 (r_N) |
| PO-E-010 | proved | E010-S2 | 统一可微余项与最终上因子 |
| PO-E-011 | proved | E011-S1 | (r_4)、大 (N) 极限及间隙渐近 |
| PO-E-012 | proved | E012-S3 | 交替 AGM、偶周期降阶、(N>4) OPEN |
| PO-E-013 | proved | E013-S2 | 固定前向图的条件化标签排列扩展 |
| PO-E-014 | proved | E014-S2 | 全局反向共轭、局部方向图条件 |
| PO-E-015 | proved | E015-S2 | 定理装配及开放/新颖性边界 |

## 16. 来源与可复核定位

1. `P-AGMRING-001@1`，冻结 ProblemSpec，任务 E 及 `theorem_application: verify_all_hypotheses`。
2. `AE-AGMRING-E-001@1`，冻结自然约定、批准主张与开放范围。
3. `PT-AGMRING-E-001`，获准证明树；逐字节 SHA-256 见第 1 节。
4. `KU-AGMRING-B-GLOBAL-CONVERGENCE`、`KU-AGMRING-C-LIMIT-MEAN`、
   `KU-AGMRING-D-EXACT-RATE`，三个已确认上游知识单元。
5. `SRC-RET-002-PRIMARY`：Paweł Pasteczka, “Invariance Property for Extended Means”,
   *Results in Mathematics* 78, 146 (2023),
   <https://doi.org/10.1007/s00025-023-01922-6>。核对位置：式 (3.1) 的 averaging mapping；
   关联图边 ((\alpha_{i,j},i)) 的定义；“irreducible + aperiodic = ergodic”的定义；
   Proposition 1（严格均值 + ergodic 图推出 uniformly weak contractive）；Theorem 2
   （连续严格均值下的唯一连续严格不变均值、紧集一致共识收敛、单调性与正齐次性）。

## 17. 最终状态

```yaml
artifact_status: COMPLETED
root_obligation: PO-E-015
root_status: proved
all_approved_obligations_closed: true
mathematical_unresolved_within_approved_scope: []
preserved_open_scope:
  - "Complete exact orbitwise rate classification for all N>4: OPEN"
  - "Closed forms for K_N: OPEN"
  - "Novelty: NEEDS_EVIDENCE"
  - "No unconditional consensus for reducible dependency graphs"
```


