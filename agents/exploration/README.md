# 探索类 Agent 角色簇

本目录定义 Math Research Agent System 的探索阶段角色。它们以认知隔离换取探索多样性：每个 Agent 在独立上下文和独立 memory 中工作，不读取其他 Agent 的 memory、执行日志、草稿或中间推理；跨角色信息只能由调度器写入结构化 `ResearchState` 后，以最小权限视图交付。

## 角色

| 角色 | 注册 ID | 配置文件 | 核心产物 |
| --- | --- | --- | --- |
| 原始灵感 Agent | `raw_idea_generator` | `raw-idea-agent.md` | 高新颖度的独立猜想与观察 |
| 结构拓展 Agent | `structural_expander` | `structural-expansion-agent.md` | 等价、推广、归约、对偶等结构变换 |
| 检索 Agent | `knowledge_retriever` | `retrieval-agent.md` | 命题与已确认数学知识之间的可追溯连接 |
| 攻击与反例 Agent | `adversarial_attacker` | `attack-counterexample-agent.md` | 反例、边界缺陷、隐含假设与攻击报告 |

## 强制认知隔离协议

1. **上下文隔离**：每次运行只注入对应配置文件“允许输入”中列出的字段。禁止把完整 `ResearchState`、共享会话记录或其他角色的原始输出直接放入上下文。
2. **memory 隔离**：memory 按 `research_id / agent_role / run_id` 分区。Agent 只能读写自己的分区。
3. **过程隔离**：思维链、草稿、工具调用原文和 execution log 均为私有运行数据，不进入 `ResearchState`，也不得转发给其他 Agent。
4. **结构化交接**：Agent 不直接调用其他 Agent，也不直接修改全局状态；它只返回由标准 `ResearchEnvelope` 承载的结构化研究产物。调度器负责校验、合并进 `ResearchState`、脱敏并为下游角色生成只读视图。
5. **联动可追踪**：每个信封必须遵循 `agents/ARTIFACTS.md`，包含运行 ID、内容摘要、父级命题/工件引用和预期下游用途。探索者不知道其他探索结果，但调度器可以在它们完成后建立交接边。
6. **最小披露**：下游只能看到完成任务所需的规范化对象。例如攻击角色可接收 `candidate_claims`，但不能接收这些命题的生成过程、作者身份或私有置信分析。
7. **已确认知识与研究假设分离**：`confirmed_knowledge` 仅存放有来源且已核验的结果；未经验证的想法只能进入 `exploration_artifacts`，不得伪装成知识。
8. **同期公开理由记录**：每个主工件必须附带 `ResearchTrailEntry`；它记录候选为什么值得测试、哪些关键测试影响了处置、为何采用/否决以及失败如何触发替代路线，但不记录私有逐步思维链。

任何包含未授权字段的输入必须拒绝执行，并返回 `BLOCKED_CONTRACT`，错误详情标记 `ISOLATION_VIOLATION`，不得“忽略后继续”。

## ResearchState 交接契约

调度器持有完整状态；Agent 只接收按角色裁剪后的 `ResearchStateView`。Agent 输出标准 `ResearchEnvelope`，由调度器验证后追加到 `ResearchState`。以下为逻辑输入契约，具体实现语言可后续确定。

```json
{
  "schema_version": "1.0",
  "research_id": "R-001",
  "problem_spec": {
    "problem_id": "P-001",
    "statement": "规范化命题",
    "objects": [],
    "assumptions": [],
    "goal": "目标结论",
    "definitions": [],
    "scope": [],
    "status": "researching"
  },
  "confirmed_knowledge": [],
  "candidate_claims": [],
  "search_targets": [],
  "constraints": {
    "locale": "zh-CN",
    "time_budget_seconds": 300,
    "max_artifacts": 8
  }
}
```

所有角色的运行输出外壳一致；`envelopes` 中每一项均严格遵守上层 `agents/PROTOCOL.md`：

```yaml
run_id: RUN-001
run_status: COMPLETED
stop_reason: "已达到产物预算"
envelopes:
  - envelope_id: E0001
    run_id: RUN-001
    problem_id: P0001
    problem_version: 1
    sender_role: raw_idea_generator
    recipient_role: research_mentor
    stage: independent_exploration
    artifact_type: idea
    artifact_id: IDEA-001
    artifact_version: 1
    content_hash: "sha256:..."
    parent_envelope_ids: []
    parent_artifact_refs: ["P0001@1#sha256:..."]
    downstream_purpose: candidate_selection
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
open_questions: []
errors: []
```

`run_status` 只能取 `agents/PROTOCOL.md` 的标准状态码。产物未验证时信封 `status` 固定为 `proposed`；`recipient_role` 默认是 `research_mentor`，如调度器发出不同的显式路由指令，则以该指令为准。

### 输出校验规则

- 必填：`run_id`、`run_status`、`stop_reason`、`envelopes`、`errors`。
- 每个信封还必须包含 `stage`、`artifact_version`、`content_hash`、`parent_artifact_refs` 和 `downstream_purpose`，以支持 `RunManifest` 与复盘联动图。
- 每个信封的 `sender_role` 必须与被调度角色及 `agents/registry.yaml` 一致，命题 ID 和版本必须与输入一致。
- 每个探索主工件必须能回指同批次的 `ResearchTrailEntry`；检索工件还必须能回指 `RetrievalUseMatrix`。
- 产物使用稳定 ID；事实、猜想、反例、引文不得混为同一种 artifact。
- 每个外部事实必须带来源与置信度；无法核验时标为 `unverified`。
- Agent 只创建信封，不能要求覆盖已有状态对象或将研究产物提升为 `KnowledgeState`。
- 禁止字段：`chain_of_thought`、`hidden_reasoning`、`scratchpad`、`other_agent_memory`、`execution_log`。

## 调度建议

原始灵感与结构拓展应从同一版本的 `ProblemSpec` 并行启动，互不可见。检索 Agent 独立从命题和明确的检索目标出发。攻击与反例 Agent 可在两个时点运行：首次只攻击原命题；后续接收调度器脱敏后的 `candidate_claims` 再做定向攻击。调度器在每次运行前都应重新构建视图，而不是复用其他角色的上下文。

## 完成定义

一个探索运行只有在以下条件全部满足时才可交给导师/研究管理器：输出通过 schema 校验；无认知隔离违规；每项产物均标注类型、置信度和来源状态；停止原因明确；所有未核实内容仍处于研究命名空间。
