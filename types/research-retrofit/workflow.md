# research-retrofit 编排

`mode: serial-with-gates` —— 四步串行，输出作为下一步输入；每个 gate 步完成后必须让用户确认再继续。

```yaml
steps:
  - id: investigate
    agent: rr-investigator
    needs: []
    input:  用户给定的主题 / 目标系统 + 本次新约束
    output: 现状事实清单（带证据）+ 问题界定（现象/现状/期望）+ 未确认项
    gate:   true

  - id: analyze
    agent: rr-analyst
    needs: [investigate]
    input:  investigate 产出
    output: 根因 + 方案（含取舍表）+ 文件级改动清单
    gate:   true

  - id: draft
    agent: rr-author
    needs: [analyze]
    input:  investigate + analyze 产出 + template.md
    output: 符合模板的完整文档草稿
    gate:   true

  - id: review
    agent: rr-reviewer
    needs: [draft]
    input:  draft + constraints.md + checklist.md
    output: PASS / 需修改 + 具体修改点（不过则回 draft 重出）
    gate:   false
```

## 编排语义

- **串行**：`needs` 指向上游 step，上游完成且（若 `gate: true`）用户确认后才执行本步。
- **并行**（本类型未用到，供其他类型参考）：多个 step 的 `needs` 相同 → 同层并行执行，整层完成后确认一次。
- **gate**：`true` 表示该步产出要先给用户确认（确认 / 修改 / 重做）再往下；`review` 步无需 gate，其结论直接驱动是否回修。
