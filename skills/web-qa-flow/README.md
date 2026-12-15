# web-qa-flow（前端浏览器自动化测试独立 Skill）

一个**完全独立、开箱即用**的前端 Web 浏览器自动化测试工作流 Skill，把需求文档、原型链接和验收 AC 串联成可审计、可追溯的端到端测试闭环。

## 工作流程（8 阶段闭环）

```text
[设计准备] 0.输入清点 → 1.可测试性评估 → 2.待补信息(Q-xx) → 3.测试方案 → 4.用例设计(多角色合并)
                                                                              │
                                                                 (用户明确授权后进入执行)
                                                                              ▼
[执行收口] 5.ego-browser执行(采集证据/JS异常) → 6.失败四分法/缺陷&观察项报告 → 7.测试汇总报告
```

| 阶段 | 核心动作 | 产出文件（项目内 `.docs/web-qa-flow/<run-id>/`） |
| --- | --- | --- |
| **0–1 输入与可测试性** | 清点 PRD/原型/AC，不可读标 `NO_ACCESS`，评估前端可自动化性与风险优先级 | `00-intake-and-testability.md` |
| **2 信息缺口** | 只问决定方案与判定的最少关键问题（环境 URL、视口、账号、写权限、阈值） | `01-open-questions.md` |
| **3 前端测试方案** | 明确测试范围、自动化分层（`AUTO`/`SEMI_AUTO_HANDOFF`/`MANUAL_ONLY`）、定位/等待策略与 Chromium 边界 | `02-test-plan.md` |
| **4 用例设计** | 覆盖正常/异常/边界与前端 5 类必测场景，多角色等价候选合并去重并建需求追踪矩阵 | `03-test-cases.md` |
| **5 浏览器执行** | 经授权用 `ego-browser` 执行，登录/验证码 `handOff()`，写操作测前录基线测后恢复，无侵入采集 JS 异常 | Git 外 `~/.web-qa-flow/runs/<项目>/<run-id>/`（`scripts/`、`evidence/`） |
| **6 分流与缺陷** | 失败四分法区分产品 `FAIL`、工具伪影、环境 `BLOCKED` 与人工阻塞；输出 BUG 报告与 `OBS-xx` 观察项 | `04-defects.md` |
| **7 测试报告** | 汇总指标、通过率、缺陷分布、基线恢复核验、残余风险与发布建议（缺证据不报通过） | `05-test-report.md` |

## 特点

- **完全独立**：零外部仓库依赖，复制整个 `web-qa-flow/` 目录即可在 Claude Code、Codex、Cursor、Antigravity 等支持 Agent Skills 的工具中使用。
- **前端工程就绪**：内置前端可测试性评估、定位器/等待策略、5 类前端必测场景（表单校验、页面状态、导航与状态保持、前端交互防呆、可访问性与布局底线）及 Chromium 单核边界声明。
- **`ego-browser` 原生契约**：严格对齐 `ego-browser skill` 实际 API，内置授权门禁、登录/验证码 `handOff()` 交接、单域状态清理红线与 Flaky 四分法分流。
- **证据可审计**：严格分离事实、推断、计划与执行证据；无执行证据绝不伪造 `PASS` 或零缺陷。

## 安装方式

将整个 `web-qa-flow/` 文件夹复制到你的 AI 工具技能目录即可：

- **项目级**：`<your-repo>/.agents/skills/web-qa-flow/`（或 `.claude/skills/`、`.cursor/skills/`）
- **全局级**：`~/.codex/skills/web-qa-flow/` 或 `~/.claude/skills/web-qa-flow/`

> 若需要执行第 5 阶段（真实浏览器操作），请确保宿主已安装并配置好 `ego-browser` Skill / CLI；仅做阶段 0–4（需求分析、可测试性、方案与用例设计）无需安装浏览器运行时。

## 目录结构

```text
web-qa-flow/
├── SKILL.md                                   # 轻量入口与核心约束
├── INTRO.md                                   # 一页式简明介绍
├── prompts/
│   └── web-qa-flow.md                         # 完整 8 阶段执行规范
├── agents/openai.yaml                         # OpenAI / Codex 元数据
├── references/
│   ├── frontend-test-checklist.md             # 前端可测试性与 5 类必测场景
│   ├── ego-browser-execution-guide.md         # ego-browser 契约与 Flaky 四分法
│   └── report-and-defect-templates.md         # Bug 分级、缺陷报告与测试报告模板
├── examples/sample-run.md                     # 脱敏端到端示例
├── quick-start.md                             # 最短上手路径
├── output-formats.md                          # 多格式导出规范
└── evals/                                     # 10 个行为回归评测用例
```

## 输出产物目录规范（轻重分离，不污染 Git）

- **轻量文档（项目启动目录下）**：`<cwd>/.docs/web-qa-flow/<YYYYMMDD-HHMM>-<feature-slug>/`（只放 `00`–`05` Markdown 文档及可选 `exports/`，不放二进制截图与运行脚本；如希望本机 Git 也忽略，可写入 `.git/info/exclude`）。
- **重型脚本与证据（Git 仓库之外）**：`~/.web-qa-flow/runs/<project-name>/<YYYYMMDD-HHMM>-<feature-slug>/`：
  ```text
  ~/.web-qa-flow/runs/<project-name>/<YYYYMMDD-HHMM>-<feature-slug>/
  ├── scripts/                       # 阶段 5：ego-browser 每轮执行脚本
  └── evidence/                      # 阶段 5：screenshots/、snapshots/、raw/、downloads/（按需）、execution-log.json
  ```

## 常见问题（FAQ）

1. **只给需求文档和 AC，暂时不跑浏览器可以吗？**
   可以。明确说明“仅做设计与用例”或未提供执行授权时，Skill 会完成阶段 0–4 并把执行状态标为 `NOT_RUN`，不会擅自启动浏览器。
2. **原型链接（Figma/蓝湖）需要登录、Agent 打不开怎么办？**
   Skill 会将该链接标为 `NO_ACCESS` 并在 `Q-xx` 中提醒你导出截图、标注或补充交互说明，不会脑补原型细节。
3. **测试站点需要登录、2FA 或人机验证码怎么办？**
   在 `ego-browser` 阶段会自动通过 `task.handOff()` 交接给你在浏览器中完成登录/验证，完成后再继续自动化执行；绝不硬编码密码，也绝不绕过验证码。
4. **为什么后端 502 或登录过期不会报成产品 Bug？**
   阶段 6 内置“失败四分法”：产品缺陷标 `FAIL` 出具缺陷报告；环境/接口/数据阻塞标 `BLOCKED` 单独记录；脚本/定位器问题先核对快照修正再重测。
