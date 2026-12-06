# 运行工件与联动契约

本文件定义跨 Agent 共享的过程工件。角色自己的输出 schema 可以增加字段，但不得删除这里规定的追踪字段。

## 1. ArtifactRef

任何被其他角色消费的工件都必须拥有稳定引用：

```yaml
artifact_id: IDEA-0001
artifact_type: idea
artifact_version: 1
content_hash: "sha256:..."
producer_role: raw_idea_generator
run_id: RUN-0001
status: proposed
```

工件内容改变时必须增加版本并产生新摘要。旧引用保持不可变。

## 2. RunManifest

`RunManifest` 是一次研究运行的过程账本，由调度器维护，其他 Agent 只读。它记录可审计事件，不保存私有思维过程。

```yaml
run_id: RUN-0001
problem_ref:
  artifact_id: P-0001
  version: 1
  content_hash: "sha256:..."
profile: research
status: running
started_at: "ISO-8601"
completed_at: null
events:
  - event_id: EV-0001
    timestamp: "ISO-8601"
    stage: formalization
    role_id: problem_formalizer
    action: artifact_created
    input_refs: [USER-INPUT-0001]
    output_refs: [P-0001]
    parent_event_ids: []
    decision_ref: null
    status: COMPLETED
queue_events: []
terminal_artifacts: []
```

每个事件必须说明：谁在何阶段消费了什么、产生了什么、由哪个上游事件触发，以及执行状态。禁止写入 chain-of-thought、私有草稿、密钥或无关原始工具日志。

## 3. HandoffEdge

每次跨角色交接都在 `RunManifest` 中形成一条联动边：

```yaml
edge_id: EDGE-0001
from_role: structural_expander
to_role: research_mentor
artifact_ref: STRUCT-0001
purpose: candidate_selection
parent_artifact_refs: [P-0001]
downstream_decision_ref: D-0001
status: consumed
```

`purpose` 必须表达交接的业务作用，而不是只写“供参考”。

## 4. ResearchDecision

导师决策除评分外，必须保留候选与证据之间的映射：

```yaml
decision_id: D-0001
selected_branch_ids: [B-0003]
input_artifact_refs: [IDEA-0001, STRUCT-0003, ATK-0002, RET-0001]
selection_links:
  - artifact_ref: ATK-0002
    effect: "排除无补偿地删除完备性"
  - artifact_ref: RET-0001
    effect: "提高候选 B-0003 的已知性置信度"
paused_or_rejected:
  - branch_id: B-0002
    status: paused
    reason: "证明成本超出本轮预算"
downstream_action:
  role_id: proof_planner
  objective: "把 B-0003 转化为证明义务"
```

决策说明只能引用已提交工件中可公开的理由，不能暴露 Agent 私有思考。

## 5. AdmissionBundle

科学审稿每次只审查一个可独立入库的知识单元。不同定理、证明、严格性关系或例子必须拆包：

```yaml
bundle_id: AB-0001
knowledge_unit_id: KU-0001
problem_spec_ref: "P-0001@1#sha256:..."
proof_ref: "FPA-0001@1#sha256:..."
verification_report_ref: "VR-0001@1#sha256:..."
verification_binding:
  decision: PASSED
  verified_problem_hash: "sha256:..."
  verified_proof_hash: "sha256:..."
  isolation_attestation: true
provenance_refs: []
library_view_version: empty
scope_claims: []
```

下列情况必须拆分为多个 `AdmissionBundle`：

- 原始定理与推广定理；
- 定理与证明其“严格推广”的见证；
- 一个包中存在多个独立验证报告；
- 任一组成部分拥有不同的版本或撤回生命周期。

缺少摘要、验证绑定或隔离声明时，审稿者必须返回 `REVISE` 或 `QUARANTINE`。

## 6. QueueEntry

并发席位不足时，调度器创建队列项，不得让已有 Agent 临时切换到隔离角色：

```yaml
queue_id: Q-0001
run_id: RUN-0001
role_id: adversarial_attacker
stage: adversarial_test
priority: critical_path
required_input_refs: [P-0001]
context_policy: fresh
status: queued
blocked_by: concurrency_limit
created_at: "ISO-8601"
started_at: null
completed_at: null
```

队列状态只能按 `queued -> running -> completed|failed|cancelled` 转换。

## 7. RetrospectiveReport

复盘报告属于 `ProcessState`，不是数学知识证明，也不改变审稿结论：

```yaml
report_id: RR-0001
run_id: RUN-0001
terminal_status: completed
outcome_summary: ""
proof_narrative:
  theorem_ref: KU-0001
  proof_backbone: []
  critical_dependencies: []
  verification_findings: []
research_chronicle: []
intuition_evolution: []
retrieval_impact_matrix: []
rejection_and_recovery_chains: []
timeline: []
agent_contributions: []
handoff_graph: []
decision_log: []
issue_log: []
alternative_branches: []
system_observations: []
improvement_actions: []
unresolved_items: []
traceability:
  manifest_ref: "RUN-0001#sha256:..."
  covered_event_ids: []
  missing_event_ids: []
  inference_labels_used: true
status: COMPLETED
```

复盘中的每个因果描述必须能追踪到事件、工件或决策引用；无法直接追踪的内容必须标为 `retrospective_inference`，不得伪装成 Agent 的真实动机。

## 8. ResearchTrailEntry

`ResearchTrailEntry` 是同期提交的公开研究理由摘要，用来支持详细复盘，但不保存私有 chain-of-thought：

```yaml
trail_id: TRAIL-0001
run_id: RUN-0001
timestamp: "ISO-8601"
role_id: raw_idea_generator
stage: raw_exploration
input_refs: [P-0001]
parent_trail_ids: []
candidate_ref: IDEA-0001
prompting_question: "从哪个公开问题出发"
proposal: "本条提出的观察、候选或检索问题"
public_rationale:
  summary: "为什么值得测试"
  basis_refs: [P-0001]
material_tests:
  - test: "实际采用的关键检查"
    outcome: supports | weakens | refutes | inconclusive
    evidence_refs: []
evidence_gained: []
disposition: proposed | advanced | selected | limited | paused | rejected | open
disposition_reason: "依据明确标准给出处置理由"
negative_result_value: "失败或未命中提供了什么约束；无则为 null"
next_step:
  proposal: "下一候选或问题；无则为 null"
  trigger_refs: []
downstream_effects: []
visibility: research_state
status: COMPLETED
```

`public_rationale` 必须短于完整证明，但足以让审稿者理解候选为何进入测试。`material_tests` 只记录对决策有影响的测试，不记录所有内部尝试。每个 `rejected` 或 `paused` 条目必须有 `disposition_reason`；失败后产生替代路线时，`next_step.trigger_refs` 必须引用失败证据。

## 9. RetrievalUseMatrix

检索 Agent 除逐条 `RetrievalEvidence` 外，还必须提交来源用途矩阵：

```yaml
matrix_id: RUM-0001
run_id: RUN-0001
search_target_ref: SEARCH-0001
search_scope:
  concepts: []
  synonyms_and_variants: []
  source_classes: []
  date_or_language_limits: []
  uncovered_scope: []
condition_rows:
  - evidence_ref: RET-0001
    source_result: "定理或资料"
    target_condition: "当前任务所需条件"
    source_condition: "来源实际条件"
    match: exact | stronger | weaker | partial | mismatch
    usable_for: []
    not_usable_for: []
    use_decision: applied | limited | rejected | background_only
    decision_reason: "为何有用或为何不能使用"
    downstream_refs: []
no_result_interpretation:
  statement: "只描述本轮检索覆盖内未命中"
  novelty_claim_authorized: false
status: COMPLETED | NEEDS_EVIDENCE
```

用途矩阵必须把“一般理论可应用”“相似但不同”“完全相同映射”“只作背景”和“不能使用”分开。来源的有用性由它关闭、限制或否定了哪个公开子目标来判断，而不是由标题相似度判断。

## 10. ProblemGenesis

`ProblemGenesis` 保存正式研究运行之前的问题演化和来源归因：

```yaml
genesis_id: PG-0001
status: FROZEN_FOR_FORMALIZATION
entries:
  - revision_id: PGR-0001
    timestamp: "ISO-8601"
    actor_type: user | assistant | orchestrator
    action: original_statement | proposed_refinement | accepted | rejected | superseded
    content_ref: "不可变原文或提案引用"
    parent_revision_ids: []
    change_set:
      added: []
      removed: []
      clarified: []
      reordered: []
    public_rationale: "提案为什么值得考虑；原始用户陈述可为 null"
    acceptance:
      status: not_required | pending | accepted_by_user | rejected_by_user
      evidence_ref: null
selected_revision_id: PGR-0004
selected_content_ref: USER-PROBLEM-0002
unresolved_provenance_gaps: []
producer_role: proposition-formalizer
created_at: "ISO-8601"
content_hash: "sha256:..."
```

任何 `assistant` 或 `orchestrator` 的 `proposed_refinement` 都必须保持 `pending`，直到存在用户接受证据。`selected_revision_id` 只能指向用户原始版本或 `accepted_by_user` 的版本。若历史开始于一个已经扩写的粘贴文本，而早期演化不可用，应把早期来源写入 `unresolved_provenance_gaps`，不能推断为 multi-agent 产物。
