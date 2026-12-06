# 规范与审计 Agent 角色簇

本目录定义 Math Research Agent System 中负责“规范化、独立验证、入库审稿”的三个持久化角色。它们共同构成研究成果进入知识库前的可信边界，但职责互不替代。

## 角色与数据流

```text
自然语言命题 + 来源信息
          |
          v
  proposition-formalizer
          |
          v
      ProblemSpec -------------------------------+
          |                                      |
          |（交给系统中的证明者，非本角色簇）     |
          v                                      |
   FinalProofArtifact                            |
          |                                      |
          +--------------+-----------------------+
                         |
                         v
              independent-verifier
                         |
                         v
               VerificationReport
                         |
      一个原子 AdmissionBundle
      （ProblemSpec + FinalProofArtifact + Report + Provenance）
                         |
                         v
               scientific-reviewer
                         |
                         v
              AdmissionDecision
                         |
                 ACCEPT 时才可入库
                         |
                         v
        research-retrospector（独立复盘组）
                         |
                         v
              RetrospectiveReport
```

## 强制隔离规则

1. `independent-verifier` 只能接收冻结的 `ProblemSpec` 与证明成品 `FinalProofArtifact`。
2. 调度器不得向验证者挂载证明者的 memory、对话、scratchpad、探索日志、失败路线、导师意见或完整推理草稿。
3. 验证任务必须使用独立会话与独立 memory namespace；验证者不得通过文件、检索、工具日志或共享状态旁路读取被禁止信息。
4. 所有角色之间只传递已声明、可序列化、带版本和内容摘要的工件，不直接共享内部 memory。
5. 缺少必需输入、摘要不匹配或隔离无法证明时，一律停止并按“默认拒绝”处理，不猜测、不补齐。

## 入库门禁

只有 `scientific-reviewer` 可以签发 `ACCEPT`。同时满足以下条件才允许写入 Knowledge Database：

- `ProblemSpec` 已冻结，且无未决歧义；
- `VerificationReport.decision == "PASSED"`；
- 验证报告绑定的 `problem_spec_hash` 与 `proof_hash` 和待审工件完全一致；
- 无严重逻辑、适用条件、命题偷换、来源或可复现性问题；
- 结论、适用范围、证明状态和来源被清晰标注。

任一条件不满足时，审稿者必须给出 `REVISE`、`REJECT` 或 `QUARANTINE`，不得写入已确认知识库。尚在探索、未经独立验证或证据不足的内容只能进入 Research Database，并保留不确定性标签。

## 通用工件约定

- 每个工件至少包含：`schema_version`、稳定 `id`、`created_at`、`producer_role`、`content_hash`。
- 上游工件一旦被下游引用即视为不可变；修改必须产生新版本与新摘要。
- 报告中的问题必须定位到命题字段、证明步骤或来源条目，不能只给笼统评价。
- 决策枚举和值的语义不得由调度器自行扩展；若需要扩展，先升级 schema 版本。

## 文件索引

- `proposition-formalizer.md`：把原始命题转换成无偷换、可验证的 `ProblemSpec`。
- `independent-verifier.md`：在严格信息隔离下验证证明成品。
- `scientific-reviewer.md`：执行科学质量审查并签发最终入库决策。

终态 `AdmissionDecision` 会作为复盘组的只读输入；复盘组不属于入库门禁，也不能修改审稿结论。
