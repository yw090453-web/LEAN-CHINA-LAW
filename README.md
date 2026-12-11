# LEAN-CHINA-LAW Agent Skill

[![Skill Spec: Universal Agent Skill](https://img.shields.io/badge/Skill-Universal_Agent_Skill-2563eb.svg)](SKILL.md)
[![Upstream: lean-cn-law](https://img.shields.io/badge/Upstream-lean--cn--law-1854C0.svg)](https://github.com/lean-cn-law/lean-cn-law)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-16a34a.svg)](LICENSE)

面向 **LEAN-CHINA-LAW**（中国法律体系 Lean 4 开源形式化验证项目 [`lean-cn-law`](https://github.com/lean-cn-law/lean-cn-law)）的通用 AI Agent Skill。

本 Skill 将 `lean-cn-law` 的最高准则（`AGENTS.md`）、五步法条形式化精雕流程、第三阶段（`M3.1–M3.5`）批量流水线规范与全量核验门禁（`verify.py` / `AxiomAudit.lean`）封装为标准化的 Agent 技能包，兼容 **Antigravity、Claude Code、Cursor、Codex** 等主流 AI 编程助手。

## 目录结构

```text
LEAN-CHINA-LAW/
├── SKILL.md                             # 通用 Skill 主指令（YAML frontmatter + 6 步工作流）
├── README.md                            # 项目说明与安装方式
├── LICENSE                              # Apache License 2.0
├── .gitattributes                       # 强制 UTF-8 / LF 换行
└── references/
    ├── constitution.md                  # AGENTS.md 最高宪法与三类规范定性红线
    ├── formalization-recipe.md          # 新增法规 5 步 Recipe 与第三阶段流水线约束
    ├── verification-checklist.md        # 8 步 verify.py 全量核验与 PR 准入清单
    ├── roadmap-tracks.md                # 第三阶段 M3.1–M3.5 与 15 条法域深度精证赛道
    └── criminal-electronic-evidence.md  # 刑法、刑事诉讼法、电子数据取证规则及配套法规与标准参考
```

## 安装与使用

### 1. Antigravity
将本仓库克隆到全局或工作区 `skills/` 目录：

```bash
git clone https://github.com/yw090453-web/LEAN-CHINA-LAW.git ~/.gemini/config/skills/lean-china-law
```

### 2. Claude Code / Cursor / Codex
将本仓库放入对应工具的 Skills 目录（例如 `.claude/skills/lean-china-law` 或 `.cursor/skills/lean-china-law`），然后直接对 AI 助手说：

> 请使用 `lean-china-law` Skill，帮我参与开源项目 `lean-cn-law` 的共建：先拉取仓库并阅读 `AGENTS.md`、`docs/STATUS.md` 和 `docs/ROADMAP.md`，结合路线图挑一个高价值、可落地的增量贡献方向，向我确认后完成形式化修改、跑通全部核验并准备 PR。

## 核心能力

- **零幻觉法条核验**：强制对照权威官方语料与 SHA-256 指纹，严格区分 `legislativeDefect`、`interpretiveGap` 与 `constructiveLeave`。
- **纯 Lean 4 内核约束**：强制零 Mathlib、零 `sorry` / `admit` / `native_decide` / 自定义 `axiom`，全量定理通过 `#print axioms` 审计。
- **全量自动化门禁**：内置 `build_skeleton.py --check`、`build_site.py --check`、`sync_contributors.py --check` 与 `verify.py` 8 步核验检查表。
- **刑事与电子数据取证专题库**：内置经核验的《刑法》《刑事诉讼法》《关于办理刑事案件收集提取和审查判断电子数据若干问题的规定》（法发〔2016〕22号）、《公安机关办理刑事案件电子数据取证规则》（公通字〔2018〕41号）、《刑诉法解释》（法释〔2021〕1号第 110–114 条）、《信息网络犯罪刑事诉讼程序意见》（法发〔2022〕23号）及 `GB/T 29360–29362-2023`、`GA/T 756-2021` 等技术标准与 Lean 4 建模指引。
- **安全版本控制**：禁止 `git add -A` / `git add .`，保护历史归档与自动生成文件，严格按 PR 模板交付。

## 致谢与协议

- 上游项目：[lean-cn-law/lean-cn-law](https://github.com/lean-cn-law/lean-cn-law)（镜像/源仓库：[YinkaiYu/lean-cn-law](https://github.com/YinkaiYu/lean-cn-law)）
- 开源协议：[Apache License 2.0](LICENSE)
