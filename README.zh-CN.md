# 隔離決策板 / 隔离决策板（Isolated Decision Board）

一个面向多 Agent 的**决策质量**技能：用**真正的隔离子会话**（而不是一个模型在同一个上下文里
扮演 3–7 个角色）独立发散 → 收敛质证 → 换人验收，并带可证伪预测与校准台账，用来判断
决策质量是否真的提高了。

为 OpenClaw（`sessions_spawn` / `agents_wait`）而写；提供无隔离能力时的降级方案。

## 和常见「决策板 prompt」的区别

- **隔离是平台级的**：每个视角是独立会话、无共享历史；大多数技能只是让一个模型
  演多个角色——那是辩论表演，不是独立性。
- **输出可证伪**：每个 verdict 必须带 2–4 条预测（事件 + 阈值 + 复核日期）与 confidence，
  登记进 LEDGER，到期打分。
- **有门槛，不是习惯**：三条触发条件（钱 / 不可逆 / 真分歧）+ 假分歧识别，
  避免把开会变成仪式。

## 快速开始（OpenClaw）

1. 把 `SKILL.md`（英文主版；中文原版见 `SKILL.zh-CN.md`）放进 skills 目录，例如
   `~/.openclaw/workspace/skills/isolated-decision-board/SKILL.md`；
2. 说「对 <问题> 开个决策板」；
3. 产物写在 `decisions/<date>-<slug>/`：brief、a/b/c、convergence、verdict，
   预测登记进 `decisions/LEDGER.md`。

## 其他工具

见 [docs/ADAPTING.md](docs/ADAPTING.md)。一句话：没有隔离子会话能力，就用 **Quick Board**
（同样的输出字段、一页、单线程），并在输出里写明「隔离不可用」。

## 证据（截至 v1.0）

一次内部盲评：同 brief，单线程答案 vs 决策板答案，随机 X/Y，独立裁判盲评；结果 42 : 33。
这只是单个数据点，不能当证明——单线程侧是初稿、投入不对等。协议与公平性保留见
`examples/02-blind-eval.md`。

## 许可

MIT
