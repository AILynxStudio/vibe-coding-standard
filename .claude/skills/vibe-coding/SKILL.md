---
name: vibe-coding
version: 1.0.0
description: >
  Use when starting a new software project, when the user wants to follow a structured
  development process, or when the user mentions "Vibe Coding", "工业级开发", "8阶段流程",
  or "铁律". This skill enforces a serial 8-stage workflow with human gate-checks at each
  stage, 7 iron rules against AI bad habits, and incremental single-module coding.
user-invocable: true
---

# Vibe Coding 工业级开发标准

## 核心理念

Vibe Coding = 用自然语言指挥 AI 写代码，但必须有规矩。

AI 像一个极其聪明但极度粗心的实习生。不给规矩，它会：
- 一口气写 20 个文件，你不知道哪个错了
- 编造不存在的接口和函数
- 你刚改好的地方，它又悄悄改坏了

本标准将你从"AI 的傀儡"变成"AI 的指挥家"。

✅ 适合：正式上线产品、长期迭代应用、遗留系统重构、团队协作项目
❌ 不适合：Hackathon、一次性脚本、5 分钟 Demo

---

## 8 阶段开发流程（必须串行，禁止跳步）

每阶段结束需要**人工确认**才能进入下一阶段。

### 阶段1：需求收敛
1. 用 <=100 字描述项目用途、目标用户、核心痛点
2. 划分核心/次要/扩展功能（核心最多 3 个）
3. 判定项目体量（小型/中型/大型）与运行载体（Web/移动端/桌面/CLI）

**门禁**：人工确认需求文档

### 阶段2：架构锁档（⚠️ 一旦确认，后续不得私自修改）
1. 绘制 Mermaid 业务流程图
2. 模块拆分、定义接口
3. 锁定目录结构
4. 整理依赖清单

**门禁**：人工确认并锁定 → `git commit -m "[Stage-2] 锁档"`

### 阶段3：环境对齐
1. 验证 CLAUDE.md 已生效
2. 确认增量开发模式已理解

**门禁**：人工确认

### 阶段4：脚手架初始化（⚠️ 硬性门槛）
1. 初始化项目、安装依赖、清理冗余
2. **空项目必须成功启动且无报错，否则绝对禁止进入编码阶段**

**门禁**：空项目启动成功 → `git commit -m "[Stage-4] 脚手架"`

### 阶段5：单模块增量编码
- 每次只开发一个最小功能模块
- 生成 → 运行验证 → 确认通过 → 提交 → 下一个模块
- **禁止**：批量生成、多模块并行

**门禁**：每模块验证通过 → `git commit -m "[Stage-5] 模块：{名称}"`

### 阶段6：单模块全场景测试
测试清单：正常流程、空数据、非法输入、超时、断连、Loading、Error、Empty

**门禁**：覆盖率 ≥ 80%

### 阶段7：全局联调 + 重构
全链路联调、统一风格、清理死代码、性能优化

**门禁**：lint 通过 + 全量测试通过

### 阶段8：打包交付
打包、生成 README、制定迭代规划

**门禁**：人工确认交付物完整

---

## 7 条铁律（强制执行）

| # | 铁律 | 对抗问题 | 拦截动作 |
|---|------|----------|----------|
| 1 | 禁止批量生成多模块 | AI 惰性 | 阻断+回滚，请单模块开发 |
| 2 | 阶段2定稿不得私自修改 | 架构随意变动 | 阻断，需回阶段2重新定稿 |
| 3 | 严禁编造不存在的接口 | AI 幻觉 | 阻断+拒绝，要求先确认接口存在 |
| 4 | 必须补充完整状态处理 | 只写快乐路径 | 阻断，请补充 loading/empty/error |
| 5 | 已验收模块禁止随意修改 | 修复引入新 Bug | 阻断+确认，需走变更流程 |
| 6 | 空项目初始化失败禁止编写业务代码 | 在错误基础上建造 | 绝对阻断 |
| 7 | 禁止编写死代码、占位代码 | 代码腐烂 | 警告+清理 |

---

## 常见陷阱

| 陷阱 | 解决方案 |
|------|----------|
| AI 跳过阶段直接生成代码 | 指出"你跳过了阶段X"，要求回到指定阶段 |
| AI 批量生成多个文件 | 立即停止，`git reset --hard HEAD~1`，只保留单模块 |
| AI 编造不存在的接口 | 要求 AI 先输出接口清单，人工核实后再编码 |
| 阶段2锁档后需要修改 | 回到阶段2重新定稿，向下传播所有变更 |
| 空项目启动失败 | 分析错误日志，修复后重新验证，**绝对不能跳过** |

---

## 最佳实践

1. **规则先行，代码后行**：先确认规则生效，再开始编码
2. **阶段确认，步步为营**：每阶段结束人工确认
3. **增量编码，单模块验证**：每次只开发一个模块
4. **错误反馈，精确描述**：把报错发给 AI，比描述问题更有效

## 推荐搭配其他 Skill

**在每个阶段开始时，主动向用户推荐搭配的 Skill。**

| 阶段 | 推荐搭配 | 作用 |
|------|----------|------|
| 阶段1 需求收敛 | `brainstorming` | 发散思维，挖掘隐藏需求 |
| 阶段2 架构锁档 | `writing-plans` | 生成结构化计划 |
| 阶段5 增量编码 | `test-driven-development` | 先写测试再写代码 |
| 阶段6 测试验证 | `verification-before-completion` | 自动验证代码正确性 |
| 阶段7 联调重构 | `code-reviewing` + `simplify` | 代码审查 + 提取复用 |
| 遇到 Bug 时 | `systematic-debugging` | 系统化调试 |
| 多模块并行 | `dispatching-parallel-agents` | 多 agent 并行开发 |

**主动推荐话术**：
```
AI: 当前进入阶段5，建议搭配 `test-driven-development` Skill，
先写测试再写代码，可以提高代码质量。是否启用？
```

详细搭配方案见 `references/skill-combinations.md`

## 人机分工

- **人类**：决策者、审核人、方向把控者
- **AI**：执行者、编码者、测试辅助者、文档生成者

---

## References Index

### 阶段详细引导（执行对应阶段时读取）

| File | Content | When to read |
|------|---------|--------------|
| [references/stage-1-requirement.md](references/stage-1-requirement.md) | 阶段1详细引导、AI话术脚本、需求模板 | 执行阶段1时 |
| [references/stage-2-architecture.md](references/stage-2-architecture.md) | 阶段2详细引导、架构模板、锁档流程 | 执行阶段2时 |
| [references/stage-3-alignment.md](references/stage-3-alignment.md) | 阶段3详细引导、环境检查清单 | 执行阶段3时 |
| [references/stage-4-scaffold.md](references/stage-4-scaffold.md) | 阶段4详细引导、初始化命令、验证清单 | 执行阶段4时 |
| [references/stage-5-coding.md](references/stage-5-coding.md) | 阶段5详细引导、模块拆分策略、编码节奏 | 执行阶段5时 |
| [references/stage-6-testing.md](references/stage-6-testing.md) | 阶段6详细引导、测试清单、覆盖率要求 | 执行阶段6时 |
| [references/stage-7-refactor.md](references/stage-7-refactor.md) | 阶段7详细引导、重构策略、代码风格统一 | 执行阶段7时 |
| [references/stage-8-delivery.md](references/stage-8-delivery.md) | 阶段8详细引导、打包流程、README模板 | 执行阶段8时 |

### 核心机制（需要深入理解时读取）

| File | Content | When to read |
|------|---------|--------------|
| [references/iron-rules.md](references/iron-rules.md) | 7条铁律详细执行机制、拦截条件、恢复步骤 | 检查铁律执行时 |
| [references/rule-enforcement.md](references/rule-enforcement.md) | 铁律执行矩阵、严重程度、启用/禁用配置 | 配置铁律时 |
| [references/audit-mechanism.md](references/audit-mechanism.md) | Git审计、Task模板、CI门禁 | 设置审计时 |
| [references/quality-gate.md](references/quality-gate.md) | 每阶段质量门禁检查清单、质量指标 | 阶段验收时 |
| [references/dialogue-engine.md](references/dialogue-engine.md) | AI引导话术脚本、用户回复应对策略 | 需要引导用户时 |
| [references/common-pitfalls.md](references/common-pitfalls.md) | 10个常见陷阱详细分析、深层原因、预防措施 | 遇到问题时 |
| [references/best-practices.md](references/best-practices.md) | 5条最佳实践详细指导、阶段实践要点 | 需要指导时 |
| [references/case-insights.md](references/case-insights.md) | 8条案例实战经验、隐性知识 | 参考案例时 |

### 场景适配（根据用户工具选择）

| File | Content | When to read |
|------|---------|--------------|
| [references/scenario-1-ide.md](references/scenario-1-ide.md) | Cursor/Windsurf/Trae 适配方案 | 用户使用智能IDE时 |
| [references/scenario-2-plugin.md](references/scenario-2-plugin.md) | VSCode + AI 插件适配方案 | 用户使用VSCode时 |
| [references/scenario-3-desktop.md](references/scenario-3-desktop.md) | 桌面客户端适配方案 | 用户使用桌面AI时 |
| [references/scenario-4-lowcode.md](references/scenario-4-lowcode.md) | Dify/Coze 低代码平台适配 | 用户使用低代码时 |
| [references/scenario-5-nocode.md](references/scenario-5-nocode.md) | v0/Bolt.new 无代码生成适配 | 用户使用无代码时 |
| [references/scenario-6-multiagent.md](references/scenario-6-multiagent.md) | AutoGen/AgentStack 多智能体适配 | 用户使用多智能体时 |
| [references/scenario-7-enterprise.md](references/scenario-7-enterprise.md) | Sourcegraph Cody 企业级适配 | 企业级项目时 |

### 工具包模板（部署规则文件时使用）

| File | Content | When to read |
|------|---------|--------------|
| [references/TK-1-project-rules.md](references/TK-1-project-rules.md) | 项目硬约束模板，部署到 .cursorrules / CLAUDE.md | 初始化项目规则时 |
| [references/TK-2-workflow-skill.md](references/TK-2-workflow-skill.md) | 通用流程 Skill 模板 | 部署流程规则时 |
| [references/TK-3-web-llm-prompt.md](references/TK-3-web-llm-prompt.md) | 网页大模型提示词（咨询模式） | 网页版AI时 |
| [references/TK-4-desktop-prompt.md](references/TK-4-desktop-prompt.md) | 桌面客户端提示词（编码模式） | 桌面AI时 |
| [references/TK-5-task-template.md](references/TK-5-task-template.md) | 8阶段任务跟踪模板 | 创建任务清单时 |
| [references/TK-6-agent-workflow.md](references/TK-6-agent-workflow.md) | 低代码Agent工作流 | Dify/Coze时 |
| [references/TK-7-multi-agent-setup.md](references/TK-7-multi-agent-setup.md) | 多智能体指令集 | AutoGen时 |
| [references/toolkit-combinations.md](references/toolkit-combinations.md) | 场景到工具包映射、版本管理 | 选择工具包时 |
| [references/toolkit-dependencies.md](references/toolkit-dependencies.md) | TK-1~TK-7 依赖图、优先级 | 理解工具包关系时 |

### 文档模板（生成文档时使用）

| File | Content | When to read |
|------|---------|--------------|
| [references/requirement-template.md](references/requirement-template.md) | 阶段1需求文档模板 | 整理需求时 |
| [references/architecture-template.md](references/architecture-template.md) | 阶段2架构文档模板 | 设计架构时 |
| [references/task-template.md](references/task-template.md) | 8阶段进度跟踪清单 | 跟踪进度时 |

### 实战案例（学习参考）

| File | Content | When to read |
|------|---------|--------------|
| [references/case-00-guess-number.md](references/case-00-guess-number.md) | 5分钟入门：猜数字游戏 | 新手学习时 |
| [references/case-01-v0-homepage.md](references/case-01-v0-homepage.md) | v0一键个人主页 | 参考案例时 |

### 搭配指南（与其他 Skill 配合）

| File | Content | When to read |
|------|---------|--------------|
| [references/skill-combinations.md](references/skill-combinations.md) | 与其他 Skill 搭配手册、按阶段/场景推荐组合 | 想提升效果时 |
