---
artifact_id: PUB-AGMRING-D-001
artifact_type: PublicationView
artifact_version: 1
run_id: RUN-AGMRING-20260803-001
producer_role: proof_constructor
downstream_role: independent_verifier
problem_ref: "P-AGMRING-001@1#sha256:97b9340d05b129922b4529aef6b9b7130807795ebe1ad61f03a5a6cf53dad30a"
proposition_id: "P-AGMRING-001:D"
proof_plan_ref: "PT-AGMRING-D-001@1#sha256:e0f52fa3041653c18edf26664abe58114dbc4937c3ee5dc1014fbe64fbd0489d"
obligation_digest: "sha256:b00fac6d0b17d904d763f3c47bb1a500bfc1cc46bc1ed086f1282480c63e430f"
parent_artifact_refs:
  - "P-AGMRING-001@1#sha256:97b9340d05b129922b4529aef6b9b7130807795ebe1ad61f03a5a6cf53dad30a"
  - "PT-AGMRING-D-001@1#sha256:e0f52fa3041653c18edf26664abe58114dbc4937c3ee5dc1014fbe64fbd0489d"
approved_dependency_refs:
  - KU-AGMRING-B-GLOBAL-CONVERGENCE
  - KU-AGMRING-C-LIMIT-MEAN
  - AE-AGMRING-D-001
source_artifact_ref: "FPA-AGMRING-D-001@1#sha256:96176c9a96938f051a2ddf2d0175e8cd4ae92d58ed7bbd8bd9ca538b47ac031c"
editorial_scope: "LaTeX and readability corrections only; no mathematical claim or proof step changed."
admission_status: "NON_CANONICAL_VIEW; confirmed knowledge remains bound to the source artifact."
status: READY_FOR_PUBLICATION
claim_status:
  universal_one_over_sqrt_two_conjecture: DISPROVED
  corrected_stratified_classification: PROVED
  novelty: NEEDS_EVIDENCE
methods_used:
  - exact_algebra
  - equality_case_analysis
  - confirmed_global_convergence
  - uniform_multivariable_Taylor_estimate
  - singular_value_perturbation
  - geometric_comparison
  - exact_AGM_reduction
excluded_methods:
  - stable_manifold_theorem
---

# 任务 D：欧氏横向误差的精确渐近率与例外分类

## 结论

令
\[
 F(a,b,c,d)=\left(\frac{a+b}{2},\sqrt{bc},\frac{c+d}{2},\sqrt{da}\right),
 \qquad x^{(n+1)}=F(x^{(n)}),
\]
并令 \(P\) 为到对角线 \(\Delta=\{(t,t,t,t):t>0\}\) 的正交补的欧氏正交投影。定义
\[
 E=\{(a,b,c,d):a=c,\ b=d\}.
\]
则全部正初值恰分为下列三类：

1. \(x^{(0)}\in\Delta\)：每一步都有 \(Px^{(n)}=0\)，所以所问比值是未定义的 \(0/0\)；
2. \(x^{(0)}\in E\setminus\Delta\)：每个有限步的分母都非零，且
   \[
   \frac{\|Px^{(n+1)}\|_2}{\|Px^{(n)}\|_2}\longrightarrow0;
   \]
3. \(x^{(0)}\notin E\)：每个有限步的分母都非零，且
   \[
   \frac{\|Px^{(n+1)}\|_2}{\|Px^{(n)}\|_2}\longrightarrow\frac1{\sqrt2}.
   \]

因此，“所有非恒定初值的比值都趋于 \(1/\sqrt2\)”这一原始普遍猜想为 **DISPROVED**；上述分层分类为 **PROVED**。不存在比值极限不收敛的非恒定初值类。关于该分类的文献新颖性，现有获准输入不足以确认，状态保持 **NEEDS_EVIDENCE**。

## 完整证明

以下以 \(x=(a,b,c,d)\)、\(x'=F(x)\) 表示一步迭代。

### 1. 精确坐标递推与投影范数（PO-AGMRING-D-002）

取坐标
\[
 s=\frac{a+b+c+d}{4},\quad q=\frac{a-b+c-d}{4},\quad
 u=\frac{a-c}{2},\quad v=\frac{b-d}{2}.
\]
其逆变换为
\[
 (a,b,c,d)=(s+q+u,\ s-q+v,\ s+q-u,\ s-q-v).
\]
记
\[
 r=\sqrt{bc}=\sqrt{(s-q+v)(s+q-u)},\qquad
 t=\sqrt{da}=\sqrt{(s-q-v)(s+q+u)},
\]
以及 \(H=r+t>0\)。由定义直接得到
\[
 u'=\frac{u+v}{2},\qquad q'=\frac{2s-H}{4}.
\]
另一方面，
\[
 r^2-t^2
 =2\bigl((s+q)v-(s-q)u\bigr),
\]
故由 \(r-t=(r^2-t^2)/H\) 得
\[
 v'=\frac{r-t}{2}
 =\frac{(s+q)v-(s-q)u}{H}.
\]
于是对 \(z=(u,v)^T\) 有精确递推
\[
 z'=M(s,q,u,v)z,
 \qquad
 M(s,q,u,v)=
 \begin{pmatrix}
 \frac12&\frac12\\[2mm]
 -\frac{s-q}{H}&\frac{s+q}{H}
 \end{pmatrix}.
\tag{1}
\]

由于对角投影的均值坐标就是 \(s\)，
\[
 x-s\mathbf1=(q+u,-q+v,q-u,-q-v).
\]
展开平方并消去交叉项，得到精确恒等式
\[
 \boxed{\ \|Px\|_2^2=4q^2+2u^2+2v^2=4q^2+2\|z\|_2^2.\ }
\tag{2}
\]

### 2. 原像分类与有限时间不可到达性（PO-AGMRING-D-003）

在上述坐标中 \(E=\{u=v=0\}\)。若 \(F(x)\in E\)，则 \(u'=0\) 给出 \(v=-u\)。再由 \(v'=0\)、\(H>0\) 及 (1) 得
\[
 0=(s+q)(-u)-(s-q)u=-2su.
\]
正初值保证 \(s>0\)，所以 \(u=v=0\)，即 \(x\in E\)。反向包含由 (1) 立即成立，故
\[
 \boxed{F^{-1}(E)=E.}
\tag{3}
\]

若 \(F(x)\in\Delta\)，则先由 (3) 得 \(u=v=0\)。此时正性给出 \(|q|<s\)，并且
\[
 H=2\sqrt{(s-q)(s+q)}=2\sqrt{s^2-q^2}.
\]
再由 \(q'=0\) 得 \(H=2s\)，平方后为 \(q^2=0\)，故 \(q=0\) 且 \(x\in\Delta\)。反向包含来自对角点为不动点。因此
\[
 \boxed{F^{-1}(\Delta)=\Delta.}
\tag{4}
\]

反复应用 (3) 可知，轨道若从 \(E\) 外开始，就永不进入 \(E\)。反复应用 (4) 可知，任何非恒定轨道都不可能在有限时间到达 \(\Delta\)。这同时保证后文所有非恒定轨道的有限步投影范数均非零。

### 3. 三类初值的穷尽划分（PO-AGMRING-D-004）

因为 \(\Delta\subset E\)，正锥恰为以下三个两两不交集合的并：
\[
 \Delta,\qquad E\setminus\Delta,\qquad (0,\infty)^4\setminus E.
\tag{5}
\]
由 (3)–(4)，这三个分类边界在所需意义下动态分离：第三类永不进入 \(E\)，后两类中的非恒定轨道永不在有限时间进入 \(\Delta\)。因而常值 \(0/0\) 边界规则和非恒定有限命中规则都未被改写。

### 4. 从全局收敛进入统一局部邻域（PO-AGMRING-D-006）

冻结问题的定义域、映射和迭代与已确认知识单元 KU-AGMRING-B-GLOBAL-CONVERGENCE 的假设完全相同。因此，对任意正初值存在 
\(\kappa=K(x^{(0)})>0\)，使
\[
 x^{(n)}\longrightarrow \kappa\mathbf1.
\tag{6}
\]
KU-AGMRING-C-LIMIT-MEAN 进一步确认同一 \(K\) 是正的、不变的极限均值。坐标变换是线性的，故
\[
 s_n\to\kappa,\qquad (q_n,u_n,v_n)\to(0,0,0).
\tag{7}
\]
所以轨道尾部进入并永远留在任意预先选定的、闭包仍位于正锥内的充分小的 \((\kappa,0,0,0)\) 邻域。

### 5. 正对角处的完整横向线性化（PO-AGMRING-D-007）

令 \(w=(q,u,v)\)，并把一步递推的横向部分记为
\(T(s,w)=(q',u',v')\)。在每个正对角点 \((s,0)\) 上，\(H=2s\)。由第 1 节公式直接求导，得到
\[
 D_wT(s,0)=A=
 \begin{pmatrix}
 0&0&0\\
 0&\frac12&\frac12\\
 0&-\frac12&\frac12
 \end{pmatrix}.
\tag{8}
\]
所以 \(q\) 方向的特征值为 \(0\)，而 \(z=(u,v)\) 平面上的块为
\[
 B=\frac12\begin{pmatrix}1&1\\-1&1\end{pmatrix}.
\tag{9}
\]
其特征多项式为
\((\lambda-\frac12)^2+\frac14\)，故复特征值为
\[
 \lambda_\pm=\frac{1\pm i}{2}.
\]
同时
\[
 B^TB=\frac12I.
\tag{10}
\]
因此 \(B=2^{-1/2}R_{-\pi/4}\)：它先将实方向旋转 \(-\pi/4\)，并统一缩小 \(1/\sqrt2\)。复特征值所代表的相位旋转不会引入线性欧氏范数振荡，因为 (10) 对每个实方向都给出同一个范数倍率。

### 6. 一个邻域内的统一 Taylor 估计（PO-AGMRING-D-008）

固定当前轨道的正极限 
\(\kappa\)。选取 
\(\delta>0\) 足够小，使紧集
\[
 \mathcal U=\{(s,w):|s-\kappa|\le \kappa/4,\ \|w\|_2\le\delta\}
\tag{11}
\]
经逆坐标变换后仍严格位于正锥内。这里所有平方根的被开方数均有统一正下界，因而 \(T\) 与矩阵函数 \(M\) 在 
\(\mathcal U\) 的一个邻域内为 \(C^2\)，其所需一、二阶导数在 
\(\mathcal U\) 上一致有界。

注意对该紧集中的每个 \(s\)，都有 \(T(s,0)=0\) 和同一个导数 (8)。Taylor 公式及一致有界的二阶余项遂给出某个常数 \(C>0\)，使所有 \((s,w)\in\mathcal U\) 满足
\[
 \|T(s,w)-Aw\|_2\le C\|w\|_2^2.
\tag{12}
\]
令
\[
 \rho_n=(q_n^2+u_n^2+v_n^2)^{1/2}=\|w_n\|_2.
\]
由 (8)、(10) 可知 
\(\|A\|_{2\to2}=1/\sqrt2\)。结合 (12)，
\[
 \rho_{n+1}\le \frac1{\sqrt2}\rho_n+C\rho_n^2.
\tag{13}
\]
给定任意固定的 
\(c\in(1/\sqrt2,1)\)，由 
\(\rho_n\to0\)，轨道足够靠后时 
\(C\rho_n\le c-1/\sqrt2\)，所以
\[
 \boxed{\rho_{n+1}\le c\rho_n\quad\text{最终成立}.}
\tag{14}
\]

由于 (8) 的 \(q\) 分量为零，(12) 的分量估计还给出
\[
 \boxed{|q_{n+1}|\le C\rho_n^2.}
\tag{15}
\]
最后，\(M(s,0,0,0)=B\) 对所有允许的 \(s\) 都成立。矩阵函数 \(M\) 在同一紧集上的一阶导数一致有界，故可增大 \(C\) 使
\[
 \boxed{\|M(s,q,u,v)-B\|_{2\to2}\le C\rho.}
\tag{16}
\]
由 (7)，(11)–(16) 对同一条轨道的整个充分后尾部使用同一个邻域和同一组常数；这正是所需的统一局部估计。

### 7. \(E\) 外的 \(z\) 下界（PO-AGMRING-D-009）

设 \(x^{(0)}\notin E\)。由 (3)，每个 \(z_n\ne0\)。由 (16) 及 
\(\rho_n\to0\)，\(M_n:=M(s_n,q_n,u_n,v_n)\to B\)。而 (10) 表明 \(B\) 的最小奇异值也是 
\(1/\sqrt2\)。故对任何固定 
\(d<1/\sqrt2\)，充分大的 \(n\) 有
\[
 \begin{aligned}
 \|z_{n+1}\|_2
 &=\|M_nz_n\|_2\\
 &\ge \|Bz_n\|_2-\|(M_n-B)z_n\|_2\\
 &\ge \left(\frac1{\sqrt2}-\|M_n-B\|\right)\|z_n\|_2
 \ge d\|z_n\|_2.
 \end{aligned}
\tag{17}
\]

### 8. 二次 \(q\) 模相对旋转 \(z\) 模可忽略（PO-AGMRING-D-010）

选取
\[
 \frac1{\sqrt2}<c<\sqrt{\frac1{\sqrt2}}.
\]
则 \(c^2<1/\sqrt2\)，可再选
\[
 c^2<d<\frac1{\sqrt2}.
\tag{18}
\]
取足够大的共同起始指标 \(N\)，使 (14)、(15)、(17) 对所有 \(n\ge N\) 同时成立。迭代 (14) 得
\[
 \rho_{n-1}\le \rho_Nc^{n-1-N},
\]
而迭代 (17) 得
\[
 \|z_n\|_2\ge \|z_N\|_2d^{n-N}.
\]
利用 (15)，对 \(n\ge N+1\)，
\[
 \frac{|q_n|}{\|z_n\|_2}
 \le
 \frac{C\rho_N^2c^{2(n-1-N)}}{\|z_N\|_2d^{n-N}}
 =C_*\left(\frac{c^2}{d}\right)^{n-N}.
\tag{19}
\]
由 (18)，右端趋于零。因此在每条 \(E\) 外轨道上
\[
 \boxed{q_n=o(\|z_n\|_2).}
\tag{20}
\]
该论证只使用精确递推与统一 Taylor 估计，并未假定任何非零“渐近相位系数”，也未使用稳定流形黑箱。

### 9. \(E\) 外的精确欧氏比值（PO-AGMRING-D-011）

对 \(z_n\ne0\)，由 (10) 和反三角不等式，
\[
 \left|
 \frac{\|z_{n+1}\|_2}{\|z_n\|_2}-\frac1{\sqrt2}
 \right|
 =\left|
 \frac{\|M_nz_n\|_2-\|Bz_n\|_2}{\|z_n\|_2}
 \right|
 \le\|M_n-B\|\longrightarrow0.
\tag{21}
\]
故 \(\|z_{n+1}\|_2/\|z_n\|_2\to1/\sqrt2\)。再由 (2)、(20)，
\[
 \|Px^{(n)}\|_2
 =\sqrt2\,\|z_n\|_2
 \sqrt{1+2\frac{q_n^2}{\|z_n\|_2^2}}
 =\sqrt2\,\|z_n\|_2(1+o(1)).
\]
因此
\[
 \boxed{
 \frac{\|Px^{(n+1)}\|_2}{\|Px^{(n)}\|_2}
 \longrightarrow\frac1{\sqrt2}
 }
 \qquad(x^{(0)}\notin E).
\tag{22}
\]
式 (21) 也精确解释了复杂特征值：方向可持续旋转，但由于极限块 \(B\) 的共形性，欧氏范数倍率与方向无关；趋零的矩阵扰动不可能制造比值振荡。

### 10. \(E\setminus\Delta\) 内的 AGM 约化与零比值（PO-AGMRING-D-012）

若 \(x=(X,Y,X,Y)\in E\)，则
\[
 F(x)=\left(\frac{X+Y}{2},\sqrt{XY},
              \frac{X+Y}{2},\sqrt{XY}\right).
\]
所以 \(E\) 上的递推精确约化为经典二变量算术—几何迭代
\[
 X_{n+1}=A_n:=\frac{X_n+Y_n}{2},\qquad
 Y_{n+1}=G_n:=\sqrt{X_nY_n}.
\tag{23}
\]
若初值属于 \(E\setminus\Delta\)，由 (4) 每个有限步都有 
\(X_n\ne Y_n\)，故由 (2)
\[
 \|Px^{(n)}\|_2=|X_n-Y_n|>0.
\tag{24}
\]
由 (6)，\(X_n,Y_n\to\kappa>0\)。同时存在精确二次误差恒等式
\[
 A_n-G_n
 =\frac{(\sqrt{X_n}-\sqrt{Y_n})^2}{2}
 =\frac{(X_n-Y_n)^2}{2(\sqrt{X_n}+\sqrt{Y_n})^2}.
\tag{25}
\]
于是由 (23)–(25)
\[
 \frac{\|Px^{(n+1)}\|_2}{\|Px^{(n)}\|_2}
 =\frac{|X_n-Y_n|}{2(\sqrt{X_n}+\sqrt{Y_n})^2}
 \longrightarrow0.
\tag{26}
\]
这给出了 \(E\setminus\Delta\) 内每个非恒定初值的所求比值，并排除了任何有限步 \(0/0\)。

### 11. 精确反例推翻普遍 \(1/\sqrt2\) 猜想（PO-AGMRING-D-005）

取
\[
 x^{(0)}=(1,4,1,4).
\]
它属于正锥且位于 \(E\setminus\Delta\)。由 (4) 其轨道不在有限时间到达对角线，故所有有限步比值均有定义；由 (26)，这些比值趋于 \(0\)，而非 \(1/\sqrt2\)。所以原始的普遍 \(1/\sqrt2\) 猜想被严格反驳。

### 12. 常值数据及最终汇总（PO-AGMRING-D-013、PO-AGMRING-D-001）

若 \(x^{(0)}\in\Delta\)，则它是不动点，因而 \(Px^{(n)}=0\) 对每个 \(n\) 成立，所问比值始终为未定义的 \(0/0\)，不能赋值为 \(0\) 或 \(1/\sqrt2\)。

结合穷尽划分 (5)、\(E\setminus\Delta\) 的 (26) 和 \(E\) 外的 (22)，三类初值的行为全部确定：常值类为未定义 \(0/0\)，非恒定 \(E\) 内类极限为 \(0\)，\(E\) 外类极限为 \(1/\sqrt2\)。所以每个非恒定初值的分母在所有有限步非零且比值极限存在，完整闭合根义务。

## 逐义务 ProofResult 与状态

下列每个结果均绑定同一批准摘要 `sha256:b00fac6d0b17d904d763f3c47bb1a500bfc1cc46bc1ed086f1282480c63e430f`、同一批准计划 `PT-AGMRING-D-001@1#sha256:e0f52fa3041653c18edf26664abe58114dbc4937c3ee5dc1014fbe64fbd0489d`，父级工件为冻结 ProblemSpec 与该 ProofPlan，下游角色为 `independent_verifier`。全部 `unresolved=[]`，且均未使用外部未批准来源。

### PR-AGMRING-D-002

- `obligation_id`: `PO-AGMRING-D-002`
- `proposition_id`: `P-AGMRING-001:D`
- `statement`（逐字）: “In the approved coordinates s=(a+b+c+d)/4, q=(a-b+c-d)/4, u=(a-c)/2, v=(b-d)/2, derive exactly u'=(u+v)/2, v'=((s+q)v-(s-q)u)/H, q'=(2s-H)/4 with H=sqrt(bc)+sqrt(da)>0, write z' = M(s,q,u,v)z for z=(u,v), and verify ||Px||_2^2=4q^2+2u^2+2v^2.”
- `status`: `proved`
- `steps`: `S-D-002-1`（坐标代换与有理化，依据冻结映射），`S-D-002-2`（欧氏投影平方展开）；详见正文第 1 节。
- `conclusion`: `matches_statement_verbatim=true`; `closing_step_id=S-D-002-2`
- `unresolved`: `[]`

### PR-AGMRING-D-003

- `obligation_id`: `PO-AGMRING-D-003`
- `proposition_id`: `P-AGMRING-001:D`
- `statement`（逐字）: “For E={a=c,b=d}={u=v=0} and the positive diagonal Delta, establish the exact preimage identities F^{-1}(E)=E and F^{-1}(Delta)=Delta; consequently an orbit starting outside E never enters E, and a nonconstant orbit never reaches Delta in finite time.”
- `status`: `proved`
- `steps`: `S-D-003-1`（由精确递推证明 (F^{-1}(E)=E)），`S-D-003-2`（正性及等号分析证明 (F^{-1}(\Delta)=\Delta)），`S-D-003-3`（反复取原像）；详见正文第 2 节。
- `conclusion`: `matches_statement_verbatim=true`; `closing_step_id=S-D-003-3`
- `unresolved`: `[]`

### PR-AGMRING-D-004

- `obligation_id`: `PO-AGMRING-D-004`
- `proposition_id`: `P-AGMRING-001:D`
- `statement`（逐字）: “Partition all x^(0) in (0,infinity)^4 into exactly three disjoint cases: x^(0) in Delta, x^(0) in E\\Delta, and x^(0) outside E, preserving the frozen constant-data and finite-hitting boundary rules.”
- `status`: `proved`
- `steps`: `S-D-004-1`（集合差的穷尽互斥划分），`S-D-004-2`（引用 `S-D-003-3` 保持边界规则）；详见正文第 3 节。
- `conclusion`: `matches_statement_verbatim=true`; `closing_step_id=S-D-004-2`
- `unresolved`: `[]`

### PR-AGMRING-D-006

- `obligation_id`: `PO-AGMRING-D-006`
- `proposition_id`: `P-AGMRING-001:D`
- `statement`（逐字）: “Using the confirmed global convergence and invariant positive limit mean, show that every orbit converges to K(x^(0))·(1,1,1,1) with K(x^(0))>0 and therefore eventually enters any prescribed sufficiently small positive diagonal neighborhood in which the approved local coordinates and uniform Taylor bounds apply.”
- `status`: `proved`
- `steps`: `S-D-006-1`（应用 KU-AGMRING-B-GLOBAL-CONVERGENCE），`S-D-006-2`（应用 KU-AGMRING-C-LIMIT-MEAN 确认正不变极限），`S-D-006-3`（收敛的邻域刻画）；详见正文第 4 节。
- `conclusion`: `matches_statement_verbatim=true`; `closing_step_id=S-D-006-3`
- `unresolved`: `[]`

### PR-AGMRING-D-007

- `obligation_id`: `PO-AGMRING-D-007`
- `proposition_id`: `P-AGMRING-001:D`
- `statement`（逐字）: “At each positive diagonal point compute the full transverse linearization: the q eigenvalue is 0 and the z=(u,v) block is B=(1/2)[[1,1],[-1,1]] with eigenvalues (1±i)/2; verify B^T B=(1/2)I, so B is rotation by -pi/4 followed by scaling by 1/sqrt(2).”
- `status`: `proved`
- `steps`: `S-D-007-1`（对精确递推求横向导数），`S-D-007-2`（特征多项式计算），`S-D-007-3`（直接矩阵乘法与旋转分解）；详见正文第 5 节。
- `conclusion`: `matches_statement_verbatim=true`; `closing_step_id=S-D-007-3`
- `unresolved`: `[]`

### PR-AGMRING-D-008

- `obligation_id`: `PO-AGMRING-D-008`
- `proposition_id`: `P-AGMRING-001:D`
- `statement`（逐字）: “With rho_n=(q_n^2+u_n^2+v_n^2)^(1/2), establish on the eventual local neighborhood: for every fixed c in (1/sqrt(2),1), rho_(n+1)<=c rho_n eventually; q_(n+1)=O(rho_n^2); and for the exact z recurrence z_(n+1)=M_n z_n, ||M_n-B||=O(rho_n), with constants uniform along the orbit tail.”
- `status`: `proved`
- `steps`: `S-D-008-1`（选取闭包位于正锥的单一紧邻域），`S-D-008-2`（一致二阶 Taylor 余项），`S-D-008-3`（导出 (14)–(16)）；详见正文第 6 节。
- `conclusion`: `matches_statement_verbatim=true`; `closing_step_id=S-D-008-3`
- `unresolved`: `[]`

### PR-AGMRING-D-009

- `obligation_id`: `PO-AGMRING-D-009`
- `proposition_id`: `P-AGMRING-001:D`
- `statement`（逐字）: “For an orbit outside E, use M_n->B and the least singular value of B to show z_n is nonzero for every n and, for every fixed d<1/sqrt(2), ||z_(n+1)||_2>=d||z_n||_2 eventually.”
- `status`: `proved`
- `steps`: `S-D-009-1`（引用原像恒等式排除 (z_n=0)），`S-D-009-2`（最小奇异值与反三角不等式）；详见正文第 7 节。
- `conclusion`: `matches_statement_verbatim=true`; `closing_step_id=S-D-009-2`
- `unresolved`: `[]`

### PR-AGMRING-D-010

- `obligation_id`: `PO-AGMRING-D-010`
- `proposition_id`: `P-AGMRING-001:D`
- `statement`（逐字）: “For every orbit outside E, choose c<sqrt(1/sqrt(2)) and d<1/sqrt(2) with c^2<d, and combine the quadratic q estimate, upper rho contraction, and lower z growth bound to establish q_n=o(||z_n||_2).”
- `status`: `proved`
- `steps`: `S-D-010-1`（选择 (1/\sqrt2<c<\sqrt{1/\sqrt2}) 与 (c^2<d<1/\sqrt2)），`S-D-010-2`（上下几何估计），`S-D-010-3`（比值由 ((c^2/d)^n\to0) 消失）；详见正文第 8 节。
- `conclusion`: `matches_statement_verbatim=true`; `closing_step_id=S-D-010-3`
- `unresolved`: `[]`

### PR-AGMRING-D-011

- `obligation_id`: `PO-AGMRING-D-011`
- `proposition_id`: `P-AGMRING-001:D`
- `statement`（逐字）: “For every orbit outside E, derive ||z_(n+1)||_2/||z_n||_2 -> 1/sqrt(2) from M_n->B and B^T B=(1/2)I, then use q_n=o(||z_n||_2) and ||Px_n||_2^2=4q_n^2+2||z_n||_2^2 to obtain ||Px^(n+1)||_2/||Px^n||_2 -> 1/sqrt(2).”
- `status`: `proved`
- `steps`: `S-D-011-1`（共形极限块的算子范数扰动），`S-D-011-2`（代入 (q_n=o(\|z_n\|)) 的投影恒等式），`S-D-011-3`（说明复杂相位只旋转方向）；详见正文第 9 节。
- `conclusion`: `matches_statement_verbatim=true`; `closing_step_id=S-D-011-3`
- `unresolved`: `[]`

### PR-AGMRING-D-012

- `obligation_id`: `PO-AGMRING-D-012`
- `proposition_id`: `P-AGMRING-001:D`
- `statement`（逐字）: “For x^(0) in E\\Delta, identify the exact two-variable AGM reduction, prove every finite denominator ||Px^n||_2 is nonzero, and use its local quadratic error law to establish ||Px^(n+1)||_2/||Px^n||_2 -> 0.”
- `status`: `proved`
- `steps`: `S-D-012-1`（在 (E) 上直接限制冻结映射），`S-D-012-2`（原像分类排除有限命中），`S-D-012-3`（精确 AGM 二次误差恒等式）；详见正文第 10 节。
- `conclusion`: `matches_statement_verbatim=true`; `closing_step_id=S-D-012-3`
- `unresolved`: `[]`

### PR-AGMRING-D-005

- `obligation_id`: `PO-AGMRING-D-005`
- `proposition_id`: `P-AGMRING-001:D`
- `statement`（逐字）: “Use the exact nonconstant initial datum x^(0)=(1,4,1,4) in E\\Delta to refute the original universal 1/sqrt(2) ratio conjecture by placing it in the nonconstant AGM-reduction class whose requested Euclidean P-norm ratio tends to 0.”
- `status`: `proved`
- `steps`: `S-D-005-1`（精确检查正性及 (E\setminus\Delta) 归属），`S-D-005-2`（引用 `S-D-012-2` 与 `S-D-012-3` 得到有限可定义及极限 0）；详见正文第 11 节。
- `conclusion`: `matches_statement_verbatim=true`; `closing_step_id=S-D-005-2`
- `unresolved`: `[]`

### PR-AGMRING-D-013

- `obligation_id`: `PO-AGMRING-D-013`
- `proposition_id`: `P-AGMRING-001:D`
- `statement`（逐字）: “For x^(0) in Delta, record Px^n=0 for all n and hence the requested ratio is 0/0 and undefined; together with the two nonconstant terminal cases, conclude that there is no nonconstant initial-data class for which the requested Euclidean ratio fails to converge.”
- `status`: `proved`
- `steps`: `S-D-013-1`（对角点不动性与 (0/0) 规则），`S-D-013-2`（引用三分法、`S-D-011-2` 与 `S-D-012-3` 穷尽汇总）；详见正文第 12 节。
- `conclusion`: `matches_statement_verbatim=true`; `closing_step_id=S-D-013-2`
- `unresolved`: `[]`

### PR-AGMRING-D-001

- `obligation_id`: `PO-AGMRING-D-001`
- `proposition_id`: `P-AGMRING-001:D`
- `statement`（逐字）: “For every x^(0) in (0,infinity)^4, with x^(n+1)=F(x^(n)) and P the Euclidean orthogonal projection onto the complement of the diagonal: constant data have the undefined ratio 0/0; nonconstant data in E={a=c,b=d} have ||Px^(n+1)||_2/||Px^(n)||_2 -> 0; data outside E have this ratio -> 1/sqrt(2); these cases are exhaustive, so no nonconstant class has a nonexistent ratio limit.”
- `status`: `proved`
- `steps`: `S-D-001-1`（引用 `S-D-004-1` 的穷尽三分法），`S-D-001-2`（引用 `S-D-013-1`、`S-D-012-3`、`S-D-011-2` 逐类代入），`S-D-001-3`（确认所有非恒定类均有极限）；详见正文第 12 节。
- `conclusion`: `matches_statement_verbatim=true`; `closing_step_id=S-D-001-3`
- `unresolved`: `[]`

## 义务汇总

| 义务 | 状态 | 闭合位置 |
|---|---|---|
| PO-AGMRING-D-001 | proved | 第 12 节 |
| PO-AGMRING-D-002 | proved | 第 1 节 |
| PO-AGMRING-D-003 | proved | 第 2 节 |
| PO-AGMRING-D-004 | proved | 第 3 节 |
| PO-AGMRING-D-005 | proved | 第 11 节 |
| PO-AGMRING-D-006 | proved | 第 4 节 |
| PO-AGMRING-D-007 | proved | 第 5 节 |
| PO-AGMRING-D-008 | proved | 第 6 节 |
| PO-AGMRING-D-009 | proved | 第 7 节 |
| PO-AGMRING-D-010 | proved | 第 8 节 |
| PO-AGMRING-D-011 | proved | 第 9 节 |
| PO-AGMRING-D-012 | proved | 第 10 节 |
| PO-AGMRING-D-013 | proved | 第 12 节 |

`PT-AGMRING-D-001` 的十三项义务全部闭合，无未解决数学项。
