# FPA-AGMRING-C-001

- `artifact_id`: FPA-AGMRING-C-001
- `artifact_type`: FinalProofArtifact
- `version`: 1
- `run_id`: RUN-AGMRING-20260803-001
- `proposition_id`: P-AGMRING-001:C
- `problem_spec_ref`: P-AGMRING-001@1#sha256:97b9340d05b129922b4529aef6b9b7130807795ebe1ad61f03a5a6cf53dad30a
- `proof_plan_ref`: PT-AGMRING-C-002（获准的 `proof-plan-C.yaml`）
- `upstream_knowledge_ref`: KU-AGMRING-B-GLOBAL-CONVERGENCE
- `approved_evidence_ref`: AE-AGMRING-C-001
- `producer_role`: proof_constructor
- `downstream_role`: independent_verifier
- `status`: COMPLETED

## 0. 记号、输入与范围

在冻结定义域 (D=(0,\infty)^4) 上，写
\[
F(a,b,c,d)=\left(\frac{a+b}{2},\sqrt{bc},\frac{c+d}{2},\sqrt{da}\right),\qquad
A(y)=\frac{y_1+y_2+y_3+y_4}{4},\quad
G(y)=(y_1y_2y_3y_4)^{1/4}.
\]
由已确认知识单元 KU-AGMRING-B-GLOBAL-CONVERGENCE，对每个 (x\in D) 有唯一的 (K(x)>0)，使
\[
F^n(x)\longrightarrow K(x){\bf1}.
\]
以下只使用该已确认收敛结论、冻结映射、获准的初等方法，以及必要时可核查来源 Pasteczka, *Invariance Property for Extended Means*, Results in Mathematics 78, 146 (2023), DOI `10.1007/s00025-023-01922-6`。连续性在本文中由内部的一致夹逼证明，故不借用该文中未经逐项映射的定理。

## 1. 不变性（PO-AGMRING-C-001）

(K) 在整个 (D) 上由上述唯一正公共极限良定义。对任意 (x\in D)，
\[
F^n(Fx)=F^{n+1}x\longrightarrow K(x){\bf1}.
\]
另一方面，按 (K(Fx)) 的定义，左端趋于 (K(Fx){\bf1})。公共极限唯一，故
\[
K(Fx)=K(x).
\]
反复应用得到 (K(F^n x)=K(x))（所有 (n\ge0)）。义务闭合。

## 2. 两个一步耗散恒等式及零集（PO-AGMRING-C-002）

令 (y=(a,b,c,d)\in D)。直接整理得
\[
\begin{aligned}
A(y)-A(Fy)
&=\frac18\left[(\sqrt b-\sqrt c)^2+(\sqrt d-\sqrt a)^2\right]\ge0. \tag{2.1}
\end{aligned}
\]
因此 (2.1) 等号当且仅当 (b=c) 且 (d=a)。又
\[
G(Fy)^4=\frac{(a+b)(c+d)}4\sqrt{abcd},
\]
从而
\[
\log G(Fy)-\log G(y)
=\frac14\left[
\log\frac{a+b}{2\sqrt{ab}}+
\log\frac{c+d}{2\sqrt{cd}}
\right]\ge0. \tag{2.2}
\]
非负性来自二元算术—几何均值不等式；(2.2) 等号当且仅当 (a=b) 且 (c=d)。两个恒等式及各自零集均已精确确定。义务闭合。

## 3. 初始界及端点等号（PO-AGMRING-C-003）

记 (A_n=A(F^n x))、(G_n=G(F^n x))。由 (2.1)、(2.2)，(A_n) 不增、(G_n) 不减。由已确认的公共收敛与 (A,G) 的连续性，
\[
A_n\to K(x),\qquad G_n\to K(x).
\]
故
\[
G(x)\le K(x)\le A(x). \tag{3.1}
\]

若 (K(x)=A(x)=A_0)，则非增序列 (A_n\to A_0) 强制 (A_0=A_1=A_2)。第一次等号给 (x=(a,b,b,a))；此时
\[
Fx=\left(\frac{a+b}{2},b,\frac{a+b}{2},a\right).
\]
第二次等号要求 (b=(a+b)/2) 且 (a=(a+b)/2)，故 (a=b)，即 (x) 常值。

若 (K(x)=G(x)=G_0)，则 (G_0=G_1=G_2)。第一次等号给 (x=(a,a,c,c))，于是
\[
Fx=(a,\sqrt{ac},c,\sqrt{ac}).
\]
第二次等号要求 (a=\sqrt{ac}=c)，故 (a=c)，即 (x) 常值。反之，正的常值向量是 (F) 的不动点，两个端点当然都取等。故 (3.1) 的任一端点等号当且仅当 (x=(t,t,t,t))、(t>0)。义务闭合。

## 4. 全部迭代层的嵌套界（PO-AGMRING-C-004）

将 (3.1) 应用于 (F^n x)，再用不变性，得对每个 (x\in D)、每个整数 (n\ge0)，
\[
G(F^n x)\le K(F^n x)=K(x)\le A(F^n x).
\]
由 (2.1)、(2.2)，左界随 (n) 不减，右界随 (n) 不增；由公共收敛及连续性，二者均趋于 (K(x))。义务闭合。

## 5. 正齐次性（PO-AGMRING-C-005）

对 λ>0，冻结公式逐坐标给出 (F(\lambda x)=\lambda F(x))；归纳得
\[
F^n(\lambda x)=\lambda F^n(x).
\]
两边取公共极限，得到
\[
K(\lambda x)=\lambda K(x).
\]
义务闭合。

## 6. 连续性（PO-AGMRING-C-006）

每个 (F^n)、(U_n:=A\circ F^n)、(L_n:=G\circ F^n) 都连续，且由第 4 节
\[
L_n\uparrow K,qquad U_n\downarrow K.
\]
任取 (x^0\in D)，取含 (x^0) 的紧长方体 (C\Subset D)。在 (C) 上令 (h_n=U_n-L_n)。则 (h_n) 连续、非负、逐点单调降至 (0)。现直接证明其一致收敛：给定 ε>0，开集
\[
V_n=\{z\in C:h_n(z)<\varepsilon\}
\]
随 (n) 递增且覆盖 (C)；紧性给出有限子覆盖，而递增性使其中最大指标 (N) 已满足 (V_N=C)。故 \(\sup_C h_N<\varepsilon\)，并对一切 (n\ge N) 同样成立。

由于 (0\le U_n-K\le U_n-L_n=h_n)，(U_n\to K) 在 (C) 上一致；连续函数的一致极限连续，故 (K|_C) 连续。每点都有这样的 (C)，所以 (K) 在 (D) 上连续。此证明是获准的局部一致夹逼，不以点态收敛冒充连续性。义务闭合。

## 7. 坐标单调性（PO-AGMRING-C-007）

算术平均与正数上的几何平均都分别对每个变量不减。因此 (x\le y)（逐坐标）蕴含 (F(x)\le F(y))，归纳得 (F^n(x)\le F^n(y))。逐坐标取极限，得到
\[
K(x){\bf1}\le K(y){\bf1},
\]
即 (K(x)\le K(y))。义务闭合。

## 8. 严格坐标单调性（PO-AGMRING-C-008）

设 (x\le y) 且至少一个坐标严格。对有序对 (p\le q)，记严格坐标集
\[
S(p,q)=\{j:p_j<q_j\}.
\]
(F) 的四个输出分别严格依赖输入集合
\[
\{1,2\},\quad\{2,3\},\quad\{3,4\},\quad\{4,1\}; \tag{8.1}
\]
这里“严格依赖”由和函数及 √(uv) 在正象限对每个自变量严格递增得到。因此，若某输出的依赖集合与 (S(p,q)) 相交，该输出严格增大。

从任一单个严格输入坐标出发，按四环上的 (8.1) 传播：一次后至少覆盖该点相邻的两个输出，二次后至少覆盖三个坐标，三次后覆盖全部四坐标。若初始严格集更大，结论只会增强。故
\[
F^3(x)<F^3(y)\qquad\text{逐坐标严格}. \tag{8.2}
\]
令
\[
\lambda=\min_{1\le i\le4}\frac{(F^3y)_i}{(F^3x)_i}>1.
\]
于是 (F^3y\ge\lambda F^3x)。依次使用不变性、第 7 节单调性及第 5 节正齐次性，
\[
K(y)=K(F^3y)\ge K(\lambda F^3x)
=\lambda K(F^3x)=\lambda K(x)>K(x),
\]
最后一步用 (K(x)>0)。这里严格性只在单次 (F^3) 上建立，没有误称 (F) 立即严格保序。义务闭合。

## 9. 半周旋转不变性（PO-AGMRING-C-009）

令 (R_2(a,b,c,d)=(c,d,a,b))。直接代入冻结公式：
\[
F(R_2x)=\left(\frac{c+d}{2},\sqrt{da},\frac{a+b}{2},\sqrt{bc}\right)=R_2(Fx).
\]
归纳得 (F^nR_2=R_2F^n)。若 (F^n x\to K(x){\bf1})，则
\[
F^n(R_2x)=R_2F^n(x)\to K(x){\bf1}.
\]
由公共极限唯一，(K(R_2x)=K(x))。义务闭合。

## 10. 一格旋转的精确反例（PO-AGMRING-C-010）

令 (R(a,b,c,d)=(b,c,d,a))、(x=(1,1,2,2))、(z=Rx=(1,2,2,1))。精确计算
\[
F^2x=\left(\frac{1+\sqrt2}{2},2^{3/4},\frac{2+\sqrt2}{2},2^{1/4}\right),
\]
故
\[
A(F^2x)=\frac{3+2\sqrt2}{8}+\frac{2^{1/4}+2^{3/4}}4.
\]
下列全是整数幂比较：
\[
\sqrt2<\frac{99}{70}\ (9800<9801),\quad
2^{1/4}<\frac{119}{100}\ (200000000<200533921),
\]
\[
2^{3/4}<\frac{169}{100}\ (800000000<815730721).
\]
因此
\[
A(F^2x)<\frac{51}{70}+\frac{18}{25}=\frac{507}{350}<\frac{29}{20}. \tag{10.1}
\]

另一方面
\[
F^2z=\left(\frac74,\sqrt3,\frac54,\sqrt{\frac32}\right),
\qquad G(F^2z)^4=\frac{105}{16\sqrt2}.
\]
仍用 √2<99/70，
\[
G(F^2z)^4>\frac{1225}{264}.
\]
而
\[
\frac{1225}{264}>\left(\frac{73}{50}\right)^4,
\]
因为交叉相乘为
\[
7{,}656{,}250{,}000>7{,}497{,}135{,}624.
\]
均为正数，故 (G(F^2z)>73/50)。结合第 4 节嵌套界，得到完全精确的链
\[
K(x)\le A(F^2x)<\frac{29}{20}<\frac{73}{50}<G(F^2z)\le K(z).
\]
所以 (K(x)<K(Rx))，一格旋转不变性为假，因而完全循环对称性也为假。义务闭合。

## 11. 凹性（PO-AGMRING-C-011）

先证明几何均值坐标的联合凹性。对 (g(u,v)=\sqrt{uv})，(u,v>0)，其 Hessian 二次型为
\[
(r,s)D^2g(u,v)(r,s)^{\mathsf T}
=-\frac{g(u,v)}4\left(\frac r u-\frac s v\right)^2\le0.
\]
故 (g) 联合凹；它也逐变量递增。算术平均坐标是线性的且递增，所以 (F) 的每个坐标函数均凹且坐标不减。

现证明凹的单调复合。若向量映射 (H) 的每个坐标凹，则对 θ∈[0,1]，
\[
H(\theta x+(1-\theta)y)\ge \theta H(x)+(1-\theta)H(y)
\]
逐坐标成立。对 (F) 的任一坐标 (F_i)，先用其坐标单调性、再用其凹性，
\[
F_i(H(\theta x+(1-\theta)y))
\ge F_i(\theta H(x)+(1-\theta)H(y))
\ge\theta F_i(Hx)+(1-\theta)F_i(Hy).
\]
故 (F\circ H) 的每一坐标凹。由 (F^0) 线性，归纳知每个 ((F^n)_i) 都凹。令 (n\to\infty)，用每个坐标的有限点态极限均为 (K)，得
\[
K(\theta x+(1-\theta)y)\ge\theta K(x)+(1-\theta)K(y).
\]
义务闭合。

## 12. 非凸性的精确中点反例（PO-AGMRING-C-012）

取
\[
u=(1,4,1,4),\qquad v=(4,1,4,1).
\]
精确计算
\[
F(u)=F(v)=w=\left(\frac52,2,\frac52,2\right).
\]
由不变性 (K(u)=K(v)=K(w))。(w) 非常值，故第 3 节严格上端点给出
\[
K(u)=K(v)=K(w)<A(w)=\frac94. \tag{12.1}
\]
但
\[
\frac{u+v}{2}=\left(\frac52,\frac52,\frac52,\frac52\right),
\qquad K\left(\frac{u+v}{2}\right)=\frac52.
\]
于是
\[
K\left(\frac{u+v}{2}\right)=\frac52>\frac94>
\frac{K(u)+K(v)}2,
\]
严格违反中点凸性，故 (K) 不凸。义务闭合。

## 13. 算术耗散级数（PO-AGMRING-C-013）

写 (x^{(n)}=(a_n,b_n,c_n,d_n)=F^n(x))，并令
\[
D_n=(\sqrt{b_n}-\sqrt{c_n})^2+(\sqrt{d_n}-\sqrt{a_n})^2\ge0.
\]
先对任意整数 (N\ge1) 将 (2.1) 作有限望远镜求和：
\[
A(x)-A(F^N x)=\frac18\sum_{n=0}^{N-1}D_n, \tag{13.1}
\]
即
\[
A(x)=A(F^N x)+\frac18\sum_{n=0}^{N-1}D_n.
\]
右侧部分和非减，且由 (13.1) 不超过 (A(x))，故非负级数收敛。最后才令 (N\to\infty)，用 (A(F^Nx)\to K(x))，得到
\[
K(x)=A(x)-\frac18\sum_{n\ge0}
\left[(\sqrt{b_n}-\sqrt{c_n})^2+(\sqrt{d_n}-\sqrt{a_n})^2\right].
\]
义务闭合。

## 14. 对数—几何耗散级数（PO-AGMRING-C-014）

令
\[
E_n=\log\frac{a_n+b_n}{2\sqrt{a_nb_n}}
+\log\frac{c_n+d_n}{2\sqrt{c_nd_n}}\ge0.
\]
先对任意整数 (N\ge1) 将 (2.2) 作有限望远镜求和：
\[
\log G(F^Nx)-\log G(x)=\frac14\sum_{n=0}^{N-1}E_n, \tag{14.1}
\]
即
\[
\log G(F^Nx)=\log G(x)+\frac14\sum_{n=0}^{N-1}E_n.
\]
部分和非减；由 \(\log G(F^Nx)\to\log K(x)<\infty\) 可知该非负级数收敛。最后令 \(N\to\infty\)，连续性给出
\[
\log K(x)=\log G(x)+\frac14\sum_{n\ge0}\left[
\log\frac{a_n+b_n}{2\sqrt{a_nb_n}}+
\log\frac{c_n+d_n}{2\sqrt{c_nd_n}}
\right].
\]
义务闭合。

## 15. C 分支汇总与精确范围审计（PO-AGMRING-C-015）

由第 1–14 节，在整个冻结定义域 ((0,\infty)^4) 上，公共极限 (K) 是 (F)-不变、正齐次、连续、严格坐标递增且凹的四元均值；它满足全部迭代层的嵌套算术/几何界及常值唯一端点等号，具有半周旋转对称但不具有一格旋转（从而不具有完全循环）对称，并具有第 13、14 节两条收敛耗散级数表示；同时 (K) 非凸。各结论的量词、严格性和对称范围均未改变。

本证明**不声称**有限初等 closed form、积分表示或变分刻画；三者均保持 `OPEN/NEEDS_EVIDENCE`。本文献核查也不构成新颖性证明；新颖性保持 `NEEDS_EVIDENCE`。不扩展到任务 D 或 E。义务闭合。

## ProofResult 状态表

| obligation_id | result_id | status | closing section | unresolved |
|---|---|---|---:|---|
| PO-AGMRING-C-001 | PR-AGMRING-C-001 | proved | 1 | [] |
| PO-AGMRING-C-002 | PR-AGMRING-C-002 | proved | 2 | [] |
| PO-AGMRING-C-003 | PR-AGMRING-C-003 | proved | 3 | [] |
| PO-AGMRING-C-004 | PR-AGMRING-C-004 | proved | 4 | [] |
| PO-AGMRING-C-005 | PR-AGMRING-C-005 | proved | 5 | [] |
| PO-AGMRING-C-006 | PR-AGMRING-C-006 | proved | 6 | [] |
| PO-AGMRING-C-007 | PR-AGMRING-C-007 | proved | 7 | [] |
| PO-AGMRING-C-008 | PR-AGMRING-C-008 | proved | 8 | [] |
| PO-AGMRING-C-009 | PR-AGMRING-C-009 | proved | 9 | [] |
| PO-AGMRING-C-010 | PR-AGMRING-C-010 | proved | 10 | [] |
| PO-AGMRING-C-011 | PR-AGMRING-C-011 | proved | 11 | [] |
| PO-AGMRING-C-012 | PR-AGMRING-C-012 | proved | 12 | [] |
| PO-AGMRING-C-013 | PR-AGMRING-C-013 | proved | 13 | [] |
| PO-AGMRING-C-014 | PR-AGMRING-C-014 | proved | 14 | [] |
| PO-AGMRING-C-015 | PR-AGMRING-C-015 | proved | 15 | [] |

所有 `status=proved` 项均逐字对应获准义务的数学内容，闭合步骤见所列章节；共同 `proof_plan_ref=PT-AGMRING-C-002`，共同 `parent_artifact_refs=[P-AGMRING-001, AE-AGMRING-C-001, KU-AGMRING-B-GLOBAL-CONVERGENCE]`，下游为 `independent_verifier`。
