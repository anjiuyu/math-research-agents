# Editorial Check

检查对象：`proof-B.md`、`proof-D.md`。

## 已修订

- B：把 `b=c,quad d=a,quad ...` 修为合法的 `\quad` 命令；统一主要正文中的行内数学分隔符。
- D：把 `c^{,n-1-N}`、`d^{,n-N}`、`c^{,2(n-1-N)}` 等异常指数修为正常指数；统一证明正文中的行内数学分隔符。
- 两份文件均改为 `PublicationView`，显式回指原始、已验证的 `FinalProofArtifact`，避免排版编辑使旧验证绑定失效。
- 综合报告升级为 `v2-editorial`，在总览和 B/C/D/E 各节直接标注 `KNOWN_GENERAL_INSTANCE`、`INSTANCE_SPECIFIC_PROVED`、`POTENTIALLY_NOVEL / NEEDS_EVIDENCE`。

## 静态检查结果

两份发布视图均满足：

- 非法控制字符：`0`；
- 花括号：平衡；
- 行内数学分隔符 `\(...\)`：平衡；
- 展示数学分隔符 `\[...\]`：平衡；
- 可疑指数模式 `^{,`、`_{,`：`0`；
- 实际渲染证明正文中的缺失 LaTeX 命令反斜杠：`0`。

D 的逐义务追踪附录保留获准英文 statement 的逐字 ASCII 形式，其中 `sqrt`、`Delta` 等是契约原文而不是待渲染 LaTeX，故不计为正文错误。

## 当前摘要

- `proof-B.md`：SHA-256 `05b7d6e7cdbccba7680564d644f86e37e6951e7684dc877b460b3947f7feb8a2`。
- `proof-D.md`：SHA-256 `b1d81856927ff50f3e8db9bf9d0a0821101c837f04725079213a78ad35f80ab8`。
- `FINAL-REPORT.md` v2-editorial：SHA-256 `bd274b24a15d9e9b0c83041d11acf6c9634463facf70808f71326fc6c31bb3e8`。
