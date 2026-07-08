# Changelog

本文件记录 Vibe Coding 工业级开发标准体系的所有重要变更。
格式基于 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，
版本号遵循 [语义化版本](https://semver.org/lang/zh-CN/)。

## [1.0.0] - 2026-07-09

### Added
- 完整的 8 阶段开发流程标准文档（`standard/` 目录，12 个文档）
- 7 条铁律执行机制（拦截规则、执行矩阵、审计机制）
- 7 个可复用工具包 TK-1 ~ TK-7（`toolkits/` 目录）
- 8 个实战案例（`cases/` 目录）：猜数字、v0 主页、记账本、Todo、Excel 分析、批量表单、多智能体博客、jQuery 迁移 React
- 10 张可视化图表（`charts/` 目录）
- Claude Code Skill 完整实现（`skill/` 目录）：核心引擎、分层架构、阶段引导、铁律执行、场景适配
- 主动推荐搭配 Skill 功能，每阶段自动推荐
- Skill 搭配手册，含 5 种场景推荐组合
- 项目级 `CLAUDE.md` 支持
- 一键安装脚本（`install.sh` / `install.ps1`）
- 双平台推送：Gitee + GitHub

### Changed
- 简化安装方式为一条命令克隆
- 重构 Skill 结构，采用 references 模式

### Fixed
- 移除未实现的 argument-hint，保持简洁

---

## [未发布]

> 正在开发中的变更记录在此处，发布时移入对应版本。
