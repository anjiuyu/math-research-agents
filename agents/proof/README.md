# Proof Agent Cluster

本目录定义 Math Research Agent System 的证明角色簇。角色簇采用“先规划、后批准、再证明”的单向工作流，避免证明者自行改题或规划者提前代写证明。

## 角色

| 角色 | 配置 | 唯一职责 |
|---|---|---|
| Proof Planning Agent | [`proof-planner.md`](proof-planner.md) | 把原命题分解为 `ProofObligation`，并组织成 `ProofTree` |
| Prover Agent | [`prover.md`](prover.md) | 对已经批准的证明义务构造逐步证明，逐步标注依据与来源 |

## 强制工作流

1. 上游提供带稳定标识的原命题、定义、假设、允许使用的知识源和证明约束。
2. Proof Planning Agent 只输出 `ProofObligation[]` 与一个 `ProofTree`，不得输出证明步骤或宣称命题已证。
3. 审批方冻结需要执行的义务，写入 `approval.status = "approved"`、审批者和审批时间。任何义务内容变化都会使原审批失效。
4. Prover Agent 逐个读取已批准义务，输出 `ProofResult`。它可以报告成功、失败或阻塞，但不得修改原命题、假设或义务。
5. 上游验证器检查：命题文本未变化、所有步骤都有依据、外部事实都有可追溯来源、证明树的必要节点均已完成。

```mermaid
flowchart LR
    P["原命题（不可变）"] --> PP["Proof Planning Agent"]
    PP --> O["ProofObligation + ProofTree"]
    O --> A{"审批"}
    A -->|批准| PR["Prover Agent"]
    A -->|退回| PP
    PR --> R["ProofResult"]
    R --> V{"验证"}
    V -->|通过| D["证明完成"]
    V -->|失败或阻塞| H["返回上游，不擅自改题"]
```

## 共享不变量

- `proposition_id` 与 `proposition_text` 在整个流程中不可变。
- 规划者不得弱化、加强、改写或补充原命题；如发现歧义，只能在义务中标记阻塞。
- 证明者不得新增未批准的假设、引理或证明义务，也不得证明一个“更容易但不同”的命题。
- 每个义务都有稳定的 `obligation_id`；父子关系只能由 `ProofTree` 表达。
- 每条证明步骤必须说明依据类型，并引用前序步骤、输入假设、定义或来源。
- 找不到证明、依据不足或出现反例时，必须显式停止并报告，不得伪造完成状态。

## 交接与审批约定

审批对象至少包含：

```yaml
approval:
  status: approved
  approved_by: <actor-id>
  approved_at: <ISO-8601 timestamp>
  obligation_digest: <digest of immutable obligation payload>
```

`obligation_digest` 应覆盖 `obligation_id`、`proposition_id`、`statement`、`assumptions`、`dependencies`、`allowed_methods` 和 `source_scope`。摘要不匹配时，Prover Agent 必须将该义务视为未批准。

## 目录边界

本角色簇只定义证明规划与证明执行，不负责命题生成、文献检索、数值实验、形式验证器实现、审批决策或最终论文写作。
