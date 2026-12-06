# Agent 群体

本目录保存 Math Research Agent System 的持久化角色定义。角色不是普通提示词集合，而是带有信息边界、输入输出契约与停止条件的研究岗位。

## 角色簇

- `exploration/`：原始灵感、结构拓展、检索、攻击与反例
- `mentor/`：研究方向选择与调度
- `proof/`：证明规划、证明构造
- `audit/`：命题形式化、独立验证、科学审稿
- `reflection/`：证明与整次运行的联动复盘

所有跨组交接遵循 [PROTOCOL.md](PROTOCOL.md)，工件与联动字段遵循 [ARTIFACTS.md](ARTIFACTS.md)，角色清单以 [registry.yaml](registry.yaml) 为准，当前四席运行编制见 [runtime-team.yaml](runtime-team.yaml)。

从系统版本 `0.3.0` 起，每个探索角色除主工件外还必须提交 `ResearchTrailEntry`；检索角色额外提交 `RetrievalUseMatrix`，导师维护 `CandidateLedger`。这些工件保存可审计的候选、依据、测试、证据、处置理由和替代路线，不保存私有 chain-of-thought。

从版本 `0.4.0` 起，formalizer 在 `ProblemSpec` 前生成 `ProblemGenesis`，把用户原始问题、运行前提案、用户接受/拒绝和最终冻结输入分开，防止把研究议程的来源误归给运行内 Agent。

## 当前运行编制

由于并发席位有限，运行时可由一个 Agent 承担一个角色簇的管理工作，但每次实际执行只能激活其中一个角色身份，并按该角色的可见性规则获取最小上下文。不得在同一执行上下文中混用互相隔离的角色。席位不足时必须排队并在启动时创建新上下文，不得临时复用已被其他隔离角色污染的上下文。
