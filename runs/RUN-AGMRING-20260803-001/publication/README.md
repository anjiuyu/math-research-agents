# 发布视图

本目录保存适合 GitHub 或论文草稿阅读的排版修订版。它们不是新的数学证明版本，也不替代知识库所绑定的冻结工件。

## 文件

- `proof-B.md`：B 全局收敛证明的发布视图。
- `proof-D.md`：D 精确速率分类证明的发布视图。
- `EDITORIAL-CHECK.md`：本次修订范围、源文件绑定和静态检查结果。

## 治理说明

知识库仍绑定：

- `final-proof-B.md`，SHA-256 `f29f9384c7173a3f5328bcdd4abf66385eb463d319c8d3ae8213a4dec7a25c45`；
- `final-proof-D.md`，SHA-256 `96176c9a96938f051a2ddf2d0175e8cd4ae92d58ed7bbd8bd9ca538b47ac031c`。

发布视图只修改 LaTeX 分隔符、缺失命令和异常标点，没有改变公式、估计、量词、分类或结论。若将来要把发布视图升级为新的 `FinalProofArtifact`，仍需按协议形成新版本并重新独立验证、科学审稿。
