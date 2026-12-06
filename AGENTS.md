# Math Research Agent System

本仓库使用多 Agent 协作模拟数学研究共同体。开始任何研究任务前，所有 Agent 必须先读取：

1. `agents/PROTOCOL.md`
2. `agents/ARTIFACTS.md`
3. `agents/registry.yaml`
4. 自己所属角色的定义文件

## 不可违反的边界

- 原始灵感、结构拓展、检索、攻击与反例四类探索 Agent 独立工作，不读取彼此 memory、草稿或失败路线。
- Agent 之间不得直接读取其他 Agent 的私有 memory；跨角色信息只能以 `ResearchEnvelope` 形式经调度器转发。
- 证明 Agent 负责构造；独立验证 Agent 默认怀疑，只接收冻结后的 `ProblemSpec` 与证明成品。
- 确认知识进入 Knowledge Database；未确认想法、失败尝试与研究分支只进入 Research Database。
- 任何角色不得静默改变假设、目标、定义域、量词或结论强度。
- 证据不足时返回 `NEEDS_EVIDENCE`，发现契约冲突时返回 `BLOCKED_CONTRACT`，不得猜测补齐关键事实。
- 每次运行必须维护 `RunManifest`；每次跨角色交接必须记录父级工件、业务目的和下游影响。
- 复盘 Agent 只能读取已提交的结构化工件与脱敏过程事件，不得读取任何 Agent 私有 memory，也不得改变验证或审稿结论。

## 默认协作顺序

命题形式化 → 独立探索 → 攻击测试 → 导师选择 → 证明规划 → 证明构造 → 独立验证 → 科学审稿与入库 → 运行复盘。

## 实现约束

- 当前阶段只建立 Agent 群体、接口和协作约束，不默认接入真实 LLM、外部检索或形式化证明器。
- 新增角色必须登记到 `agents/registry.yaml`，并明确允许输入、禁止输入、输出契约和停止条件。
- 调度器只能向 Agent 提供完成任务所需的最小上下文。
- 并发席位不足时使用 `QueueEntry` 排队，不得用角色混用破坏认知隔离。
- 每个独立知识单元必须形成单独的 `AdmissionBundle`，禁止把多个证明或验证报告混入一个审稿包。
