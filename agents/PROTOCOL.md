# 多 Agent 协作协议

## 1. 状态分区

系统状态分为五个互不等价的区域：

- `PublicProblemState`：冻结后的命题、对象、假设、目标、定义与版本。
- `PrivateAgentMemory`：单个 Agent 的草稿、思路、失败路线和执行日志，默认不可跨 Agent 读取。
- `ResearchState`：经结构化提炼、允许调度器转发的研究产物，仍属于未确认信息。
- `KnowledgeState`：通过独立验证和科学审稿后确认的信息。
- `ProcessState`：运行事件、队列、交接边、审稿返工和复盘报告，只描述协作过程，不承担数学知识确认功能。

`ResearchState` 中的内容不得因被多次引用而自动升级为 `KnowledgeState`。`ProcessState` 中的复盘结论也不得覆盖 `VerificationReport` 或 `AdmissionDecision`。

## 2. 标准交接信封

跨角色消息统一使用 `ResearchEnvelope`：

```yaml
envelope_id: E0001
run_id: RUN-0001
problem_id: P0001
problem_version: 1
sender_role: structural_expander
recipient_role: mentor
stage: structural_exploration
artifact_type: idea
artifact_id: I0001
artifact_version: 1
content_hash: "sha256:..."
parent_envelope_ids: []
parent_artifact_refs: ["P0001@1#sha256:..."]
decision_refs: []
payload: {}
claims:
  - text: "待验证主张"
    confidence: 0.4
    evidence_refs: []
provenance:
  created_at: "ISO-8601"
  source_refs: []
visibility: mentor_only
status: proposed
```

必填要求：运行 ID、命题版本、发送与接收角色、阶段、工件版本与摘要、父级引用、来源、可见性、确认状态。不得在 `payload` 中夹带私有 chain-of-thought 或其他 Agent 的 memory。

所有联动、运行账本、审稿包、队列和复盘工件必须符合 `agents/ARTIFACTS.md`。父级引用为空时必须说明这是用户输入或根命题产生的根事件。

## 3. 认知隔离矩阵

| 角色 | 可见输入 | 必须隐藏 |
|---|---|---|
| 原始灵感 | ProblemSpec、基础知识 | 其他探索结果、失败路线、导师偏好 |
| 结构拓展 | ProblemSpec、定义 | 灵感、检索、攻击结果 |
| 检索 | ProblemSpec、明确的检索目标 | 其他探索草稿 |
| 攻击与反例 | ProblemSpec 或冻结候选主张 | 支持性探索草稿、导师偏好 |
| 导师 | 所有已提交 ResearchEnvelope | 各 Agent 私有 memory |
| 证明规划 | ProblemSpec、导师选定方向、已批准依据 | 未选探索分支、证明者私有草稿 |
| 证明 | ProblemSpec、ProofPlan、批准来源 | 验证者检查策略与私有记录 |
| 独立验证 | ProblemSpec、冻结证明、可核查来源 | 证明者 memory、未提交草稿、导师评价 |
| 科学审稿 | ProblemSpec、证明、VerificationReport、来源 | 不影响结论的私有过程 |
| 研究复盘 | RunManifest、已提交工件、决策、验证与审稿报告 | 所有 Agent 私有 memory、隐藏思维、未提交草稿、敏感原始日志 |

## 4. 标准状态码

- `COMPLETED`：已按输出契约完成。
- `NEEDS_EVIDENCE`：结论依赖缺失或不可核查的证据。
- `COUNTEREXAMPLE_FOUND`：找到满足假设但否定结论的候选反例。
- `FAILED_VERIFICATION`：证明存在逻辑、适用条件、引用或命题一致性问题。
- `BLOCKED_CONTRACT`：输入违反角色契约或命题版本不一致。
- `ISOLATION_VIOLATION`：输入或执行环境破坏角色认知隔离，必须停止并以新上下文重试。
- `INCOMPLETE_TRACE`：可完成部分复盘，但运行账本或关键工件引用缺失。
- `QUEUED`：因并发资源不足而等待，不代表研究失败或业务阻塞。
- `ABSTAINED`：角色无法在自身权限与能力范围内可靠作答。

## 5. 门禁

1. 命题形式化 Agent 冻结 `ProblemSpec` 后才能进入探索。
2. 导师只能选择已通过基本一致性检查的研究方向。
3. 未经导师批准，不得把探索产物转换为 `ProofPlan`。
4. 验证必须针对冻结版本；证明更新后旧验证立即失效。
5. 每个可独立入库的知识单元必须单独形成 `AdmissionBundle`；一个包只能绑定一个命题版本、一份最终证明和一份独立验证报告。
6. 只有 `VerificationReport=PASSED`、摘要绑定一致且科学审稿 `ACCEPT`，产物才能进入知识库。
7. 科学审稿产生终态决策后，研究复盘 Agent 才能生成正常完成路径的 `RetrospectiveReport`；复盘不能改变入库状态。
8. 失败、阻塞或取消的运行也必须触发复盘；缺少完整账本时标记 `INCOMPLETE_TRACE`。
9. 失败路线保留在研究库，记录失败原因与潜在价值，不得删除来伪造成功率。

## 6. 运行账本与联动追踪

- 调度器必须在第一个角色启动前创建 `RunManifest`。
- 每次角色启动、排队、完成、失败、重试、工件修订、导师选择和审稿返工都形成事件。
- 每个跨角色工件必须形成 `HandoffEdge`，说明上游产物对下游工作的具体作用。
- 导师决策必须引用被选择、暂停、反驳或提供证据的工件，不得只写自然语言总结。
- 证明规划必须引用导师决策；证明必须引用批准后的 `ProofPlan`；验证必须绑定最终证明摘要；审稿必须绑定验证报告摘要。
- 复盘 Agent 只依据这些已提交引用恢复因果链，不能读取私有过程来填补账本缺口。

## 7. 并发与队列

- 并发席位不足时创建 `QueueEntry` 并返回 `QUEUED`，不得把等待误报为失败。
- 不得为了节省席位让同一上下文依次扮演需要相互隔离的探索角色，或先扮演证明者再扮演验证者。
- 队列启动时必须按角色要求创建新上下文，并只注入 `required_input_refs` 指向的最小输入。
- 关键路径优先级依次为：解除契约阻塞、独立验证、审稿返工、候选攻击、普通探索、复盘。
- 排队、启动与完成时间必须进入 `RunManifest`，供复盘分析系统瓶颈。

## 8. 复盘与后续改进

- 复盘报告必须同时覆盖证明主干和 Agent 协作主干。
- 复盘中的问题按数学、契约、隔离、调度、编码、来源、审稿打包分类。
- 每项改进建议必须指向一个已记录问题，标注优先级和建议负责人。
- 复盘发现疑似数学错误时只能创建后续问题，不得直接改写已确认知识；修订必须重新进入证明、验证和审稿链。
- 复盘报告进入 `ProcessState`，需要长期保存时可在 Research Database 中建立只读过程记录。

## 9. 公开研究轨迹与思维过程边界

系统不记录、不转发也不展示任何 Agent 的私有 chain-of-thought、逐 token 内部推理、scratchpad 或未提交草稿。为了让复盘能够详细解释研究如何推进，每个研究角色必须同时提交可审计的 `ResearchTrailEntry`。它不是私有思维链，而是面向研究共同体的公开理由记录。

每条公开研究轨迹至少说明：

- 当时收到的公开问题、候选或证据引用；
- 提出了什么观察、候选方向或检索问题；
- 为什么该方向值得测试：只能引用题面结构、已确认知识或公开证据；
- 实际采用了哪些关键测试、条件核对或反例机制；
- 得到了哪些正面、负面或不确定证据；
- 方向被采用、限制、暂停、否定或保留开放的明确理由；
- 若方向失败，失败暴露了什么信息，以及下一条替代路线如何由该信息触发；
- 时间戳、父轨迹引用、工件引用和下游影响。

以下内容不得写入公开研究轨迹：未经整理的自由联想、逐步隐含推理、内部搜索枚举、情绪或心理归因、原始浏览日志、与结论无关的工具输出。允许记录“先考虑 A，因证据 E 否定，转向 B”，但必须把 A、E、否定标准和 B 的触发关系写成可复核摘要。

调度器必须按发生顺序登记 `ResearchTrailEntry`；导师必须形成候选处置账本；检索 Agent 必须形成来源条件与用途矩阵；复盘 Agent 必须优先使用这些同期记录，而不能在终态后补写 Agent 的隐藏动机。缺少同期轨迹时，复盘只能标记 `unresolved` 或 `retrospective_inference`。

## 10. 问题形成期与研究运行边界

正式 `ProblemSpec` 之前必须生成 `ProblemGenesis`，按时间记录用户原始问题、助手或调度器提出的修改建议、用户明确接受或拒绝的修改，以及最终进入运行的冻结输入。它用于区分“谁设计了研究问题”和“谁在问题内部完成探索”。

- 用户原始要求必须保留原文引用，不得被后续扩写覆盖。
- 助手建议、结构拓展或运行前整理必须标明提出者与状态；未经用户明确接受，不得并入冻结任务范围。
- 从三层问题扩成五层、增加推广、增加新量词或运行要求等顶层变化，必须逐项记录 change set、公开理由和接受依据。
- `ProblemSpec` 必须引用被接受的 genesis 版本；formalizer 只做语义保持的规范化、歧义登记和依赖冻结，不能把自己的扩写伪装成用户输入。
- 研究运行开始后，探索 Agent 产生的低层候选不得反向改写根问题。若确需扩大任务范围，应创建新的 genesis 修订并获得用户接受，再冻结新的 `ProblemSpec` 版本。
- 复盘必须分别报告 `USER_ORIGIN`、`PRE_RUN_PROPOSAL`、`USER_ACCEPTED_REFINEMENT`、`FORMALIZER_REFINEMENT` 和 `IN_RUN_DERIVATION`；缺少形成期记录时标为 `record_gap`，不得把最终任务设计归功于 Agent 群体。
