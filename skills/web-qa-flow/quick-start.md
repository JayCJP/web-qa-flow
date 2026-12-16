# 快速上手（Quick Start）

## 场景 A：仅做前端可测试性评估 + 待确认清单 + 测试方案与用例设计

直接向 Agent 发送：

```text
使用 web-qa-flow，基于以下前端需求文档与 AC 做可测试性评估、整理待确认信息清单、输出前端测试方案与多角色合并后的测试用例及追踪矩阵（本轮仅设计，不执行浏览器）：

[粘贴或引用需求文档 / 原型链接 / 验收 AC / 多角色关注点]
```

**你会得到**：输入清点 → 前端可测试性结论 → `Q-xx` 最少待确认清单 → 前端测试方案 → P0–P3 合并去重用例与追踪矩阵（执行状态统一标 `NOT_RUN`）。

---

## 场景 B：设计完成后，授权使用 `ego-browser` 执行并输出缺陷与测试报告

在确认 `Q-xx` 与用例后，显式授予执行范围：

```text
授权使用 ego-browser 执行上述 P0–P1 用例：
- 目标环境：staging（非生产）
- 入口 URL：https://staging.example.com/checkout
- 视口：Desktop 1440x900
- 登录方式：复用浏览器当前已登录态（如未登录请 handOff 交给我手动登录）
- 允许动作：允许创建以 [AUTO-TEST] 开头的测试草稿并验证提交流程，禁止删除已有正式数据，禁止全 Profile 清理 Cookie
- 产物归档目录：报告文档写入 `<cwd>/.docs/web-qa-flow/<YYYYMMDD-HHMM>-<feature-slug>/`；脚本与证据自动写入 Git 外的 `~/.web-qa-flow/runs/<project-name>/<YYYYMMDD-HHMM>-<feature-slug>/`（不污染 Git 状态）
```

**你会得到**：项目内干净的 `00`–`05` Markdown 报告文档 + Git 之外完整归档的 `scripts/round-*.mjs`、`evidence/screenshots/`、`evidence/snapshots/`、`evidence/raw/`、`evidence/execution-log.json` 以及对话摘要。

---

## 场景 C：复用上一次 run 的资源继续/回归测试

在输入中给出上次 run-id，Agent 会以只读方式加载历史方案、用例、缺陷/报告与脚本/证据作为基线，新 run 只做增量（历史目录不改不覆盖）：

```text
使用 web-qa-flow 继续测试，复用上一次 run：
- reuse_run_id: 20261215-1728-initiate-talk-silent-visitor
- 项目：CustomerServiceSystem
- 本次目标：仅重跑历史 FAIL/BLOCKED 用例 + 新增 1 条边界场景（其余 PASS 用例沿用，标 STALE 风险）
- [需求变更/新的 AC，若有]
```

若沿用场景 B 的执行授权，再附上相同的环境/URL/视口/登录方式/允许动作说明即可。

**你会得到**：新时间戳目录下新 run 的 `00`–`05` 文档，`00` 中登记 `source_run` 与复用基线清单；沿用的用例在追踪矩阵标 `source_run`，历史脚本被复制/参数化到新 run 的 `scripts/`，旧证据不被改写。
