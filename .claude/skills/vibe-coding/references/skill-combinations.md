# Skill 搭配手册

## 概述

Vibe Coding 管**流程**（做对的事），其他 skill 管**技术**（把事做对）。
搭配使用可以覆盖从需求到交付的完整链路。

---

## 按阶段搭配

### 阶段1：需求收敛

| 搭配 Skill | 作用 | 用法 |
|-----------|------|------|
| `brainstorming` | 发散思维，挖掘隐藏需求 | 先用 brainstorming 探索可能性，再用 vibe-coding 收敛需求 |

**流程**：
```
用户: "我想做一个待办清单"
brainstorming: 探索功能可能性（优先级、分类、协作、同步...）
vibe-coding: 收敛为核心/次要/扩展功能
```

### 阶段2：架构锁档

| 搭配 Skill | 作用 | 用法 |
|-----------|------|------|
| `writing-plans` | 生成结构化计划 | 用 writing-plans 生成架构文档，再用 vibe-coding 锁档 |

**流程**：
```
vibe-coding: 确定技术栈、模块划分
writing-plans: 生成详细的架构计划（目录结构、依赖清单、接口定义）
vibe-coding: 锁档确认
```

### 阶段5：增量编码

| 搭配 Skill | 作用 | 用法 |
|-----------|------|------|
| `test-driven-development` | 先写测试再写代码 | 每个模块先写测试，再实现功能 |

**流程**：
```
vibe-coding: 确定当前模块
test-driven-development: 写测试 → 看测试失败 → 写代码 → 看测试通过
vibe-coding: 验证通过，提交 Git
```

### 阶段6：测试验证

| 搭配 Skill | 作用 | 用法 |
|-----------|------|------|
| `verification-before-completion` | 自动验证代码正确性 | 用它做最终验证，确保代码符合预期 |

**流程**：
```
vibe-coding: 执行测试清单
verification-before-completion: 自动验证代码正确性
vibe-coding: 确认通过
```

### 阶段7：联调重构

| 搭配 Skill | 作用 | 用法 |
|-----------|------|------|
| `code-reviewing` | 多维度代码审查 | 审查代码质量、安全性、性能 |
| `simplify` | 发现重复代码 | 提取公共组件，减少重复 |

**流程**：
```
vibe-coding: 全局联调
code-reviewing: 审查代码（bug、性能、安全、风格）
simplify: 发现重复逻辑，提取复用
vibe-coding: 修复问题，统一风格
```

### 遇到 Bug 时

| 搭配 Skill | 作用 | 用法 |
|-----------|------|------|
| `systematic-debugging` | 系统化调试 | 用它定位问题根因，再修复 |

**流程**：
```
vibe-coding: 发现 Bug
systematic-debugging: 系统化定位（复现 → 缩小范围 → 根因分析 → 修复）
vibe-coding: 验证修复，回归测试
```

### 多模块并行时

| 搭配 Skill | 作用 | 用法 |
|-----------|------|------|
| `dispatching-parallel-agents` | 多 agent 并行开发 | 多个独立模块同时开发 |

**流程**：
```
vibe-coding: 拆分模块（确保模块间无依赖）
dispatching-parallel-agents: 并行开发多个模块
vibe-coding: 逐个验证、合并
```

---

## 按场景搭配

### 场景1：正式产品开发

**目标**：高质量、可维护、长期迭代

**推荐组合**：
```
vibe-coding + test-driven-development + code-reviewing + verification-before-completion
```

**流程**：
1. vibe-coding 阶段1-2：需求收敛 + 架构锁档
2. vibe-coding 阶段3-4：环境对齐 + 脚手架
3. 循环：vibe-coding 阶段5 + test-driven-development（每个模块）
4. vibe-coding 阶段6 + verification-before-completion
5. vibe-coding 阶段7 + code-reviewing + simplify
6. vibe-coding 阶段8：交付

### 场景2：快速原型

**目标**：快速验证想法，质量不是重点

**推荐组合**：
```
brainstorming + writing-plans（不用 vibe-coding，太重）
```

**流程**：
1. brainstorming：探索功能可能性
2. writing-plans：生成简单计划
3. 直接编码，不走 8 阶段流程

### 场景3：遗留系统重构

**目标**：安全地改造老代码

**推荐组合**：
```
vibe-coding + systematic-debugging + code-reviewing + simplify
```

**流程**：
1. vibe-coding 阶段1：理解现有系统
2. vibe-coding 阶段2：规划重构方案
3. vibe-coding 阶段5 + systematic-debugging（逐模块重构）
4. vibe-coding 阶段7 + code-reviewing + simplify（统一风格、清理重复）

### 场景4：团队协作

**目标**：多人并行开发，保持一致性

**推荐组合**：
```
vibe-coding + dispatching-parallel-agents + verification-before-completion
```

**流程**：
1. vibe-coding 阶段1-2：统一需求和架构
2. vibe-coding 阶段5 + dispatching-parallel-agents（并行开发）
3. vibe-coding 阶段6 + verification-before-completion（统一验证）
4. vibe-coding 阶段7：全局联调

### 场景5：Bug 修复

**目标**：快速定位并修复问题

**推荐组合**：
```
systematic-debugging + verification-before-completion
```

**流程**：
1. systematic-debugging：系统化定位问题
2. 修复代码
3. verification-before-completion：验证修复正确性

---

## 搭配工具

### 开发工具

| 工具 | 作用 | 阶段 | 安装 |
|------|------|------|------|
| ESLint | 代码风格检查 | 阶段7 | `npm install eslint` |
| Prettier | 代码格式化 | 阶段7 | `npm install prettier` |
| Husky | Git hooks | 每次提交 | `npm install husky` |
| lint-staged | 提交前检查 | 每次提交 | `npm install lint-staged` |

### 测试工具

| 工具 | 作用 | 阶段 | 安装 |
|------|------|------|------|
| Vitest | 单元测试 | 阶段6 | `npm install vitest` |
| Jest | 单元测试 | 阶段6 | `npm install jest` |
| Playwright | E2E 测试 | 阶段6 | `npm install playwright` |
| Cypress | E2E 测试 | 阶段6 | `npm install cypress` |

### 文档工具

| 工具 | 作用 | 阶段 | 安装 |
|------|------|------|------|
| TypeDoc | API 文档 | 阶段8 | `npm install typedoc` |
| Storybook | 组件文档 | 阶段8 | `npx storybook init` |
| Changeset | 版本管理 | 阶段8 | `npm install @changesets/cli` |

---

## 常见问题

### Q: 每次都要搭配其他 skill 吗？

A: 不需要。vibe-coding 本身是完整的，搭配其他 skill 是"锦上添花"，不是"必须"。

### Q: 小项目需要搭配吗？

A: 不需要。小项目直接用 vibe-coding 就够了。

### Q: 搭配后会不会冲突？

A: 不会。vibe-coding 管流程，其他 skill 管技术，职责不重叠。

### Q: 可以同时用多个 skill 吗？

A: 可以，但建议按阶段切换，不要同时加载太多。
