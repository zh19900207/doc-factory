---
description: 生成一篇标准化文档（选类型 → 指定输出目录 → 编排 subagent → 落盘）
---

# /doc-new — 生成文档

按已注册的文档类型，编排该类型的 subagent，产出一篇符合标准格式的文档。

## 执行步骤

### 0. 选类型

- 扫描 `${CLAUDE_PLUGIN_ROOT}/types/` 下每个目录（忽略 `_` 开头的），读各自 `type.json` 的 `title` / `description`。
- 用 AskUserQuestion 列出供用户选择；只有一个类型时也要确认。

### 1. 加载约定

读取并遵守以下文件（后者在前者之上**追加、不放宽**）：

- `${CLAUDE_PLUGIN_ROOT}/common/constraints.md`
- `${CLAUDE_PLUGIN_ROOT}/types/<type>/constraints.md`
- 同类型的 `template.md`、`workflow.md`、`checklist.md`

### 2. 问输入

- 文档主题 / 标题、目标系统、本次的新约束 / 背景。
- **输出目录**（绝对或相对路径）；确认目录已存在或需要创建。
- 若类型 `maintainsIndex=true`，确认索引文件位置。

### 3. 按 workflow 编排

解析 `workflow.md` 的 steps（每步：`agent` / `needs` / `input` / `output` / `gate`）：

- 按 `needs` 做拓扑分层：同层无依赖 → **并行**（同一条消息内并行 spawn 多个 Task）；有依赖 → **串行**。
- 每个 step 用 **Task** 调用对应 subagent（`subagent_type` = agent 名），prompt 注入：通用约束 + 类型约束 + 相关模板章节 + **所有上游 step 的产出** + 用户输入。
- **逐步确认（关键）**：每个 `gate: true` 的串行步骤完成后，把该 step 产出的**摘要呈现给用户**，询问「确认 / 修改 / 重做」；用户确认后才进入下一步。并行层整层完成后确认一次。

### 4. 成稿 + 自检

- 成稿步产出完整文档；自检步对照 `checklist.md` 审稿。
- 自检不通过 → 带着具体修改点回成稿步重出，直至通过或用户接受。

### 5. 落盘

- 按类型 `fileNaming` 规则命名，写入用户指定目录。
- 写文件前若目标已存在，先看内容再决定覆盖 / 改名，不盲目覆盖。

### 6. 索引联动

- 若类型 `maintainsIndex=true`，按类型 `constraints.md` 的"索引联动"条款更新索引（如 PROGRESS 行），结论与文档摘要框保持**逐字一致**。

完成后向用户报告：产出文件路径、各 step 概要、索引改动。
