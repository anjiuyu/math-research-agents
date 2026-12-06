---
artifact_id: PUB-AGMRING-B-001
artifact_type: PublicationView
version: 1
run_id: RUN-AGMRING-20260803-001
producer_role: proof_constructor
proposition_id: P-AGMRING-001:B
problem_ref: P-AGMRING-001@1#sha256:97b9340d05b129922b4529aef6b9b7130807795ebe1ad61f03a5a6cf53dad30a
proof_plan_ref: PT-AGMRING-B-002
source_refs: [RET-AGMRING-002]
source_artifact_ref: "FPA-AGMRING-B-001@1#sha256:f29f9384c7173a3f5328bcdd4abf66385eb463d319c8d3ae8213a4dec7a25c45"
editorial_scope: "LaTeX and readability corrections only; no mathematical claim or proof step changed."
admission_status: "NON_CANONICAL_VIEW; confirmed knowledge remains bound to the source artifact."
status: READY_FOR_PUBLICATION
---

# B. 全局收敛

记 \(S(a,b,c,d)=a+b+c+d\)，\(Q(a,b,c,d)=abcd\)。若初值为正，四个输出仍为正；又因算术平均和正数几何平均都位于两个输入之间，轨道始终留在

\[
[m_0,M_0]^4,\qquad m_0=\min_i x_i^{(0)}>0,
\quad M_0=\max_i x_i^{(0)}.
\]

这是正域内的紧致前向不变集合。

直接计算得

\[
S(x)-S(Fx)
=\frac{(\sqrt b-\sqrt c)^2+(\sqrt d-\sqrt a)^2}{2}\ge0,
\]

等号当且仅当 \(b=c,\ d=a\)。另一方面，正域内

\[
\frac{Q(Fx)}{Q(x)}
=\frac{a+b}{2\sqrt{ab}}\frac{c+d}{2\sqrt{cd}}\ge1,
\]

等号当且仅当 \(a=b,\ c=d\)。故沿轨道 \(S_n\downarrow S_\infty\)，而 \(Q_n\uparrow Q_\infty>0\)。

任取一个 \(\omega\)-极限点 \(y\)，取子列 \(x^{(n_j)}\to y\)。由连续性，

\[
S(y)=S(Fy)=S_\infty,\qquad Q(y)=Q(Fy)=Q_\infty.
\]

于是 \(y\) 同时满足两组等号条件，即

\[
b=c,\quad d=a,\quad a=b,\quad c=d,
\]

所以 \(y=(t,t,t,t)\)。而 \(4t=S_\infty\)，故所有聚点都只能是

\[
(K,K,K,K),\qquad K=S_\infty/4\in[m_0,M_0].
\]

紧集内的序列若只有一个聚点，便收敛到该点。因此

\[
F^n(a,b,c,d)\longrightarrow(K,K,K,K),\qquad K>0.
\]

这也排除了非对角有限周期轨道：若周期为 \(p\)，则一个周期上的单调链
\(S_0\ge\cdots\ge S_p=S_0\) 与 \(Q_0\le\cdots\le Q_p=Q_0\) 迫使每一步同时取等号，故每一点都在对角线上，而正对角点都是不动点。

正对角初值给出常值轨道。含零坐标的初值不在冻结命题的定义域内；此时正紧致陷阱与 \(Q(Fx)/Q(x)\) 的论证均可能失效，且例如 \(F(t,0,0,0)=(t/2,0,0,0)\to0\)，所以正性对“正的共同极限”是必要的。

## 一般 mean-type mapping 定理核对

Pasteczka（2023）的 extended-means 定理可独立应用：

- 定义域 \((0,\infty)\) 是区间；
- \(A(u,v)=(u+v)/2\) 与 \(G(u,v)=\sqrt{uv}\) 都是连续严格二元均值；
- 均值向量为 ((A,G,A,G))，索引族为
  \(\alpha=((1,2),(2,3),(3,4),(4,1))\)；
- 依赖图含有向四环，故强连通；每个输出的活动输入包含自身，故每个顶点都有自环，图因而非周期。

所以该定理也推出全局对角收敛（以及任务 C 将使用的唯一连续严格不变均值和紧集上一致收敛）。它不提供本题所问的闭式极限或精确收敛率。

来源：https://doi.org/10.1007/s00025-023-01922-6
