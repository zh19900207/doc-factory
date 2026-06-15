---
description: 新建一个文档类型（向导式，一步步生成 类型包 + subagent）
---

# /doc-type-new — 新建文档类型

友好引导用户定义一个新的文档类型，并生成可被 `/doc-new` 直接使用的完整类型包。

## 向导步骤（每步用 AskUserQuestion 或明确提问，一次只问一组，问清再进下一步）

### 1. 基本信息

- 类型 slug（kebab-case，作目录名）。
- 标题、一句话用途（**何时**该选这个类型）。
- 文件命名规则（默认 `NNN_标题.md` 或 kebab）。
- 是否维护索引（如 README / PROGRESS）；维护则问索引文件清单。

### 2. subagent 设计

- 这个类型需要几个 subagent，各自职责是什么（例：需求分析 / 领域设计 / 程序设计）。
- 每个 subagent 的名字（建议 `<slug缩写>-<职责>`）、需要的工具、输入与产出。

### 3. 编排

- 各 subagent 的执行关系：串行（A 产出 → B 输入）还是并行；画出依赖。
- 哪些串行步骤需要"完成后让用户确认再继续"（`gate: true`）。

### 4. 模板

- 该类型的章节骨架（顺序、必选 / 可选）。
- 首屏摘要块的字段（继承通用层"必须有摘要"，定义具体字段）。

### 5. 专属约束

- 在通用约束之上，这个类型还要加哪些硬规则（命名、可视化偏好、简洁红线、索引联动等）。

## 生成（确认上述信息后）

参考 `${CLAUDE_PLUGIN_ROOT}/types/_scaffold/`（脚手架）与 `${CLAUDE_PLUGIN_ROOT}/types/research-retrofit/`（完整范例），逐个文件创建：

- `${CLAUDE_PLUGIN_ROOT}/types/<slug>/`：`type.json`、`workflow.md`、`template.md`、`constraints.md`、`checklist.md`
- `${CLAUDE_PLUGIN_ROOT}/agents/<slug缩写>-*.md`：每个 subagent 一个文件（frontmatter 含 `name` / `description` / `tools`）。

创建完成后告诉用户：新类型已可用，运行 `/doc-new` 即可在列表中选到它；并提示开源前可在插件 README 的"内置类型"中登记该类型。
