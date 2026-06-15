# 新建类型脚手架

`/doc-type-new` 会参考本目录与 `../research-retrofit/`（完整范例）生成新类型。

一个**类型包**包含：

| 文件 | 作用 |
|---|---|
| `type.json` | 元信息：名称 / 用途 / 命名规则 / 是否维护索引 / 引用的 agent |
| `workflow.md` | subagent 编排：串行（输出→输入）/ 并行 + gate（逐步确认） |
| `template.md` | 章节骨架 |
| `constraints.md` | 专属约束（在 `../../common/constraints.md` 之上追加） |
| `checklist.md` | 验收清单（自检步用） |

对应的 subagent 文件生成到 `../../agents/`，命名 `<slug缩写>-<职责>.md`。
