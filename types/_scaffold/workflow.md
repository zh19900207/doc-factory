# <类型> 编排

`mode: serial-with-gates`  # 全串行 + 逐步确认；含并行层时用 mixed

```yaml
steps:
  - id: step1
    agent: <slug缩写>-<职责1>
    needs: []
    input:  用户输入
    output: <产出>
    gate:   true

  - id: step2
    agent: <slug缩写>-<职责2>
    needs: [step1]        # needs 相同的多个 step = 同层并行
    input:  step1 产出
    output: <产出>
    gate:   true
```

## 编排语义

- **串行**：`B.needs = [A]` → A 完成且（若 `gate: true`）用户确认后再跑 B。
- **并行**：多个 step 的 `needs` 相同 → 同层并行执行，整层完成后确认一次。
- **gate**：`true` 表示该步产出先给用户确认（确认 / 修改 / 重做）再往下。
