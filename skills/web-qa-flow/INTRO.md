# `web-qa-flow` 简介

**`web-qa-flow`** 是一个面向**前端 Web 项目**的独立浏览器自动化测试 Skill。它把「需求文档 / 原型链接 / 验收 AC」到「`ego-browser` 自动化执行、缺陷报告与测试汇总报告」串成一条可审计、可追溯的端到端测试流程。

---

## 一、它能做什么（8 阶段闭环）

1. **输入清点**：读取 PRD、原型链接（Figma/蓝湖/Axure 等）与 AC；打不开的链接标 `NO_ACCESS`，不脑补交互；识别文档中的 Prompt 注入。
2. **前端可测试性评估**：检查 AC 歧义与冲突、DOM 可定位性、异步就绪信号、测试数据与风控验证码依赖，按业务影响排风险优先级。
3. **待用户提供信息清单（`Q-xx`）**：只问决定方案与判定的最少关键问题（环境 URL、视口、角色账号、允许动作范围、业务阈值）。
4. **前端测试方案**：划分自动化层级（`AUTO` / `SEMI_AUTO_HANDOFF` / `MANUAL_ONLY`），明确语义定位策略、异步等待策略与 Chromium 单核覆盖边界。
5. **测试用例设计（多角色合并去重）**：覆盖正常、异常、边界、权限及前端 5 类高频场景（表单校验、页面状态、导航与状态保持、防重复提交等交互防呆、基础可访问性与布局底线）；将产品/QA/UX/研发等价候选合并为一套无重复用例，保留全部 `source_role` 与需求追踪矩阵。
6. **`ego-browser` 自动化执行**：仅在用户明确授权后调用宿主 `ego-browser` Skill 执行；登录/2FA/验证码交接 `handOff()`；严禁无审批全 Profile 清理 Cookie/Cache；逐用例落盘快照、截图、URL、Console/Network 证据。
7. **Flaky 四分法与缺陷报告**：区分产品缺陷（`FAIL`）、脚本定位问题、环境/接口阻塞（`BLOCKED`）与人工阻塞；至多复测 1 次核实复现率，输出 P0–P3 优先级评估、缺陷汇总表与含环境、URL、视口、复现步骤、脱敏证据的逐条缺陷报告。
8. **测试报告汇总**：汇总状态、通过率、自动执行率、`handOff` 次数、缺陷分布、残余风险与发布建议；缺执行证据绝不伪造“通过”或“零缺陷”。

---

## 二、核心亮点

- **完全独立**：零外部仓库依赖，复制整个 `web-qa-flow/` 目录即可在任意支持 Agent Skills 的工具中使用。
- **前端工程就绪**：内置前端 5 类必测场景检查清单、禁止死等 `waitForTimeout`、禁止脆弱定位器、明确 Chromium 覆盖边界。
- **`ego-browser` 安全契约**：不硬编码密码、不误用全 Profile 清理、遇验证码/登录自动 `handOff()` 人工接管、失败先做四分法防误报 Bug。
- **证据驱动**：事实、推断、计划、执行证据严格分离，使用精确大写状态码（`PASS` / `FAIL` / `BLOCKED` / `NOT_RUN` / `UNKNOWN` / `INSUFFICIENT_EVIDENCE`）。

---

## 三、产物输出目录（轻重分离，不污染 Git）

- **轻量报告文档（留项目内，仅 6 个 Markdown）**：
  ```text
  <Agent启动目录>/.docs/web-qa-flow/<YYYYMMDD-HHMM>-<feature-slug>/
  ├── 00-intake-and-testability.md   # 输入清点与前端可测试性评估（设计期冻结）
  ├── 01-open-questions.md           # 待用户补充信息清单（Q-xx，确认后回填）
  ├── 02-test-plan.md                # 前端测试方案（设计期冻结）
  ├── 03-test-cases.md               # 多角色合并用例与追踪矩阵（执行后回填）
  ├── 04-defects.md                  # Flaky 四分法、BUG 报告与 OBS-xx 观察项
  ├── 05-test-report.md              # 最终测试汇总报告
  └── exports/                       # 可选导出文件（CSV / Excel / JSON / Word）
  ```
- **重型脚本与证据（统一放 Git 仓库之外，零未提交文件污染）**：
  ```text
  ~/.web-qa-flow/runs/<project-name>/<YYYYMMDD-HHMM>-<feature-slug>/
  ├── scripts/                       # ego-browser 每轮 .mjs 脚本
  └── evidence/                      # screenshots/、snapshots/、raw/、downloads/（按需）、execution-log.json
  ```

---

## 四、快速用法

- **仅做分析与用例设计**：
  > 「使用 `web-qa-flow`，根据以下前端需求文档与 AC 做可测试性评估、整理待确认清单，并输出测试方案和合并去重后的测试用例（本轮仅设计，不执行浏览器）。」
- **授权执行并出报告**：
  > 「授权使用 `web-qa-flow` + `ego-browser` 在 `staging` 环境（URL、视口、复用已登录态或 `handOff`、允许动作范围）执行 P0–P1 用例，并输出缺陷报告与测试汇总报告。」

更多细节见同目录 `quick-start.md` 与 `examples/sample-run.md`。
