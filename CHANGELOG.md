# Changelog / 变更日志

本仓库遵循 [Keep a Changelog](https://keepachangelog.com/zh-CN/) 格式，版本号采用 [Semantic Versioning](https://semver.org/lang/zh-CN/)。

This repository follows the Keep a Changelog format and Semantic Versioning.

## [0.1.0] - 2026-12-16 (Asia/Shanghai)

### 新增 / Added
- 建立文学轨道候选课题档案：南非裔英国作家 Deborah Levy 的小说（Swimming Home、Hot Milk、The Man Who Saw Everything、August Blue）与形式实验的「生活自传」三部曲（Things I Don't Want to Know、The Cost of Living、Real Estate）。
- Initial Literature-track archive for South African-born British writer Deborah Levy: her fiction (Swimming Home, Hot Milk, The Man Who Saw Everything, August Blue) and the formally experimental living-autobiography trilogy (Things I Don't Want to Know, The Cost of Living, Real Estate).
- 中文 README.md 与英文 README.en.md 逐条对齐。
- Aligned Chinese README.md and English README.en.md.
- Lean 4 开放命题脚手架（Topic.lean，占位 candidateStatement，sorry 未证；文学轨道无数学形式化命题，仅为仓库一致性保留）。
- Lean 4 open-proposition scaffold (Topic.lean; placeholder candidateStatement; sorry, not proved; Literature has no mathematical formal proposition, scaffold retained for repository consistency only).
- lakefile.toml、lean-toolchain（leanprover/lean4:v4.37.0-rc1）、.gitignore。
- lakefile.toml, lean-toolchain (leanprover/lean4:v4.37.0-rc1), .gitignore.

### 说明 / Notes
- 「有望获奖」是基于公开热度与影响力的选题判断，不构成获奖预测，不代表原创科研成果。
- The likely-laureate label is a public-heat/influence selection judgment, not an award prediction and not original research.
- 云端无 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过；sorry 不代表已完成证明。
- The cloud has no Lean toolchain or Mathlib cache, so lake build is not guaranteed; sorry does not mean a completed proof.
