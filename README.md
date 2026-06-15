# doc-factory

可扩展的**文档工厂**：把"写某一类文档"沉淀成一个可复用的**文档类型**，由该类型自带的多个 subagent 按编排协作，产出**结论先行、可视化、格式统一**的高质量文档。

- 新写文档时：选一个已注册类型 → 指定输出目录 → 插件编排 subagent 产出。
- 需求变化时：按向导新增类型，插件零改动支持。

## 两个入口

- `/doc-new` — **生成文档**：选类型 → 指定输出目录 → 按该类型 workflow 编排 subagent（串行步骤逐步确认）→ 落盘 →（按类型职责）联动索引。
- `/doc-type-new` — **新建类型**：向导式一步步定义 类型元信息 + subagent + 编排 + 模板 + 约束，并生成可被 `/doc-new` 直接使用的完整类型包。

## 核心概念

| 概念 | 位置 | 说明 |
|---|---|---|
| 文档类型 | `types/<name>/` | 一类文档的标准做法：`type.json` / `workflow.md`（编排）/ `template.md` / `constraints.md` / `checklist.md` |
| subagent | `agents/` | 每个类型自带一组**独立** subagent，按 workflow **串行**（输出→输入）或**并行**执行 |
| 通用约束 | `common/constraints.md` | 所有类型继承的**薄**底线（语言 / 首屏摘要 / 结论先行 / 可信 / 落盘）；类型约束在其上**只能加严、不能放宽** |

## 目录结构

```
.claude-plugin/plugin.json
common/constraints.md
commands/{doc-new,doc-type-new}.md
agents/<type>-*.md
types/<type>/{type.json,workflow.md,template.md,constraints.md,checklist.md}
types/_scaffold/                 # 新建类型的参考脚手架
```

## 内置类型

- **research-retrofit（调研+改造）** — 某系统在新约束（引擎升级 / 架构迁移等）下的适配记录。
  流程：调研 → 分析与方案 → 成稿 → 自检（串行，逐步确认）。维护 `README` / `PROGRESS` 索引。

## 安装

- **本地开发**：放在用户级 `~/.claude/plugins/doc-factory/`（跨项目可用，不随单个项目走）。
- **marketplace 安装**（开源后）：本仓库自带 `.claude-plugin/marketplace.json`，可直接作为 marketplace 添加：
  ```
  /plugin marketplace add <github-user>/doc-factory
  /plugin install doc-factory@doc-factory-marketplace
  ```

## License

MIT
