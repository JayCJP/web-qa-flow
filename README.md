<div align="center">

# web-qa-flow

**跨平台前端浏览器自动化测试工作流插件 & 独立 Agent Skill**

把「需求文档 / 原型链接 / 验收 AC」串联成「可测试性评估 → 信息缺口 → 测试方案 → 多角色合并用例 → `ego-browser` 授权执行 → 四分法分流与缺陷报告 → 测试汇总报告」的端到端可审计闭环。

[![Version](https://img.shields.io/badge/version-0.0.2-blue.svg)](./plugin.json)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](./plugin.json)
[![Hosts](https://img.shields.io/badge/hosts-Antigravity%20%7C%20Claude%20Code%20%7C%20Codex%20%7C%20CodeBuddy-6366f1.svg)](#快速安装)
[![Browser](https://img.shields.io/badge/runtime-ego--browser-orange.svg)](#快速安装)

**简体中文** · [English](./README.en.md)

[核心特性](#核心特性) · [工作流程](#工作流程8-阶段闭环) · [快速安装](#快速安装) · [快速用法](#快速用法) · [产物规范](#产物目录规范轻重分离) · [目录结构](#目录结构) · [FAQ](#常见问题)

</div>

---

## 核心特性

- **多端原生插件，开箱即用**：同时提供根目录 `plugin.json` 与 `.claude-plugin/`、`.codex-plugin/`、`.codebuddy-plugin/` 清单，原生兼容 **Antigravity (`agy`)**、**Claude Code**、**Codex**、**CodeBuddy** 的 `/plugin` 安装规范，并内置完全独立的 `skills/web-qa-flow/` 技能包。
- **前端工程就绪**：内置前端可测试性评估、语义定位器与异步就绪等待策略（禁用脆弱定位与死等）、前端 5 类必测场景检查清单（表单校验、页面状态、导航与状态保持、交互防呆、可访问性与布局底线）及 Chromium 单核边界声明。
- **`ego-browser` 安全契约**：设计期与执行期严格解耦；仅在用户明确授权后启动浏览器；登录 / 2FA / 人机验证码自动 `handOff()` 人工接管；写操作测前录基线、测后恢复；严禁无审批全 Profile 清理。
- **Flaky 四分法防误报**：失败先分流为产品缺陷（`FAIL`）、脚本定位问题、环境/接口阻塞（`BLOCKED`）或人工阻塞，至多复测 1 次核实复现率，避免把后端 502 或登录过期误报成产品 Bug。
- **证据驱动与零 Git 污染**：事实、推断、计划与执行证据严格分离，缺证据绝不伪造 `PASS`；轻量 Markdown 报告留在项目内 `.docs/web-qa-flow/`，重型脚本与截图证据落在 Git 仓库之外的 `~/.web-qa-flow/runs/`。

---

## 工作流程（8 阶段闭环）

```mermaid
flowchart LR
    subgraph Design["设计准备期（无需浏览器运行时）"]
        S0["0. 输入清点"] --> S1["1. 可测试性评估"]
        S1 --> S2["2. 待补信息 Q-xx"]
        S2 --> S3["3. 测试方案"]
        S3 --> S4["4. 用例设计\n(多角色合并)"]
    end

    Gate{{"用户明确授权"}}

    subgraph Exec["执行收口期（ego-browser）"]
        S5["5. 浏览器执行\n(证据 / JS 异常)"] --> S6["6. 失败四分法\n缺陷 & 观察项"]
        S6 --> S7["7. 测试汇总报告"]
    end

    S4 --> Gate --> S5
```

| 阶段 | 核心动作 | 输出产物 |
| --- | --- | --- |
| **0–1 输入与可测试性** | 清点 PRD / 原型 / AC，不可读标 `NO_ACCESS` 不脑补；评估前端可自动化性与风险优先级 | `00-intake-and-testability.md` |
| **2 信息缺口** | 只问决定方案与判定的最少关键问题（环境 URL、视口、角色账号、写权限、业务阈值） | `01-open-questions.md` |
| **3 前端测试方案** | 划分自动化分层（`AUTO` / `SEMI_AUTO_HANDOFF` / `MANUAL_ONLY`），约定定位、等待与 Chromium 边界 | `02-test-plan.md` |
| **4 用例设计** | 覆盖正常/异常/边界与前端 5 类必测场景，合并多角色等价用例并建立需求追踪矩阵 | `03-test-cases.md` |
| **5 浏览器执行** | 经用户授权调用 `ego-browser` 执行；登录/验证码 `handOff()`；采集快照、截图、Console/Network 证据 | `~/.web-qa-flow/runs/<project>/<run-id>/` |
| **6 分流与缺陷** | 失败四分法区分 `FAIL` / 脚本伪影 / `BLOCKED` / 人工阻塞；输出 P0–P3 缺陷报告与 `OBS-xx` 观察项 | `04-defects.md` |
| **7 测试汇总** | 汇总通过率、自动执行率、`handOff` 次数、基线恢复核验、残余风险与发布建议 | `05-test-report.md` |

> 更多细节可查阅 [skills/web-qa-flow/INTRO.md](./skills/web-qa-flow/INTRO.md) 与 [skills/web-qa-flow/README.md](./skills/web-qa-flow/README.md)。

---

## 快速安装

### 多端兼容性一览

| 宿主工具 | 插件清单路径 | 安装方式 |
| --- | --- | --- |
| **Antigravity (`agy`)** | `plugin.json` | `agy plugin install` 或 `/plugin` |
| **Claude Code** | `.claude-plugin/marketplace.json` & `plugin.json` | `/plugin marketplace add` + `/plugin install` |
| **Codex** | `.codex-plugin/plugin.json` | `/plugin` 添加仓库地址或本地路径 |
| **CodeBuddy** | `.codebuddy-plugin/plugin.json` | `/plugin` 添加仓库地址或本地路径 |
| **其他 Agent 工具** | `skills/web-qa-flow/SKILL.md` | 直接复制 Skill 目录 |

> 以下示例中的 `https://github.com/JayCJP/web-qa-flow` 也可替换为你的本地仓库路径（如 `D:/test-blanch/web-qa-flow`）。

### 1. Antigravity (`agy`)

使用根目录 `plugin.json`，自动加载 `skills/web-qa-flow/SKILL.md`：

```bash
agy plugin install https://github.com/JayCJP/web-qa-flow
```

或在对话中使用 `/plugin` 选择安装该插件仓库。

### 2. Claude Code

使用 `.claude-plugin/marketplace.json` 与 `.claude-plugin/plugin.json`：

```text
/plugin marketplace add https://github.com/JayCJP/web-qa-flow
/plugin install web-qa-flow@web-qa-flow
```

### 3. Codex

使用 `.codex-plugin/plugin.json`（声明 `"skills": "./skills/"`）：

- 在 Codex 中通过 `/plugin` 添加本仓库远程地址或本地路径即可安装启用。

### 4. CodeBuddy

使用 `.codebuddy-plugin/plugin.json`（声明 `"skills": ["./skills/web-qa-flow"]`）：

- 在 CodeBuddy 中通过 `/plugin` 添加本仓库远程地址或本地路径即可安装启用。

### 5. 直接复制 Skill（不走插件系统）

直接复制 `skills/web-qa-flow/` 到目标工具的 `skills/` 目录即可：

- **全局级**：`~/.claude/skills/`、`~/.codex/skills/`、`~/.codebuddy/skills/`、`~/.gemini/skills/`、`~/.gemini/config/skills/`、`~/.agents/skills/`
- **项目级**：`<your-repo>/.agents/skills/web-qa-flow/`、`<your-repo>/.claude/skills/web-qa-flow/`、`<your-repo>/.cursor/skills/web-qa-flow/`

> [!NOTE]
> 仅执行 **阶段 0–4**（需求清点、可测试性评估、测试方案与用例设计）**无需**安装浏览器运行时；若要执行 **阶段 5**（真实浏览器操作），请确保宿主已安装并配置 `ego-browser` Skill / CLI。

---

## 快速用法

### 场景 A：仅做需求分析、方案与用例设计（不启动浏览器）

```text
使用 web-qa-flow，根据以下前端需求文档与验收 AC 做可测试性评估、整理待确认清单（Q-xx），并输出测试方案和合并去重后的测试用例（本轮仅设计，不执行浏览器）。
```

### 场景 B：授权执行自动化测试并输出缺陷与汇总报告

```text
授权使用 web-qa-flow + ego-browser，在 staging 环境（URL: https://staging.example.com，视口: 1440x900，复用已登录态或 handOff 人工登录，仅允许读取与测试账号下创建/删除测试数据）执行 P0–P1 用例，并输出缺陷报告与测试汇总报告。
```

---

## 产物目录规范（轻重分离）

为避免二进制截图与临时脚本污染项目 Git 仓库，所有产物按轻重分离存放：

```text
# 1. 轻量报告文档（留在项目内，仅 6 个 Markdown + 可选导出）
<Agent启动目录>/.docs/web-qa-flow/<YYYYMMDD-HHMM>-<feature-slug>/
├── 00-intake-and-testability.md     # 输入清点与前端可测试性评估（设计期冻结）
├── 01-open-questions.md             # 待用户补充信息清单（Q-xx，确认后回填）
├── 02-test-plan.md                  # 前端测试方案（设计期冻结）
├── 03-test-cases.md                 # 多角色合并用例与需求追踪矩阵（执行后回填）
├── 04-defects.md                    # Flaky 四分法、BUG 报告与 OBS-xx 观察项
├── 05-test-report.md                # 最终测试汇总报告
└── exports/                         # 可选导出文件（CSV / Excel / JSON / Word）

# 2. 重型脚本与执行证据（统一落在 Git 仓库之外，零未提交文件污染）
~/.web-qa-flow/runs/<project-name>/<YYYYMMDD-HHMM>-<feature-slug>/
├── scripts/                         # 阶段 5：ego-browser 每轮执行 .mjs 脚本
└── evidence/                        # 阶段 5：screenshots/、snapshots/、raw/、downloads/、execution-log.json
```

---

## 目录结构

```text
web-qa-flow/
├── plugin.json                        # Antigravity (agy) & agent-plugins.org 清单
├── .claude-plugin/
│   ├── plugin.json                    # Claude Code 插件清单
│   └── marketplace.json               # Claude Code Marketplace 清单
├── .codex-plugin/
│   └── plugin.json                    # Codex 插件清单
├── .codebuddy-plugin/
│   └── plugin.json                    # CodeBuddy 插件清单
├── README.md                          # 中文总览与多端安装指南
├── README.en.md                       # English overview & installation guide
└── skills/
    └── web-qa-flow/                   # 独立自洽的 Skill 包（v0.0.2）
        ├── SKILL.md                   # Skill 入口与核心约束
        ├── INTRO.md                   # 一页式简明介绍
        ├── README.md                  # Skill 详细说明
        ├── quick-start.md             # 最短上手路径
        ├── output-formats.md          # 多格式导出规范
        ├── agents/openai.yaml         # OpenAI / Codex 元数据
        ├── prompts/web-qa-flow.md     # 完整 8 阶段执行规范
        ├── references/                # 前端检查清单、ego-browser 契约与报告模板
        ├── examples/                  # 脱敏端到端运行示例
        └── evals/                     # 行为回归评测用例
```

---

## 常见问题

<details>
<summary><strong>1. 只给需求文档和 AC，暂时不跑浏览器可以吗？</strong></summary>

可以。明确说明“仅做设计与用例”或未提供执行授权时，Skill 会完成阶段 0–4 并把执行状态标为 `NOT_RUN`，不会擅自启动浏览器。

</details>

<details>
<summary><strong>2. 原型链接（Figma / 蓝湖）需要登录、Agent 打不开怎么办？</strong></summary>

Skill 会将该链接标为 `NO_ACCESS` 并在 `01-open-questions.md`（`Q-xx`）中提醒你导出截图、标注或补充交互说明，绝不脑补原型细节。

</details>

<details>
<summary><strong>3. 测试站点需要登录、2FA 或人机验证码怎么办？</strong></summary>

在 `ego-browser` 执行阶段会自动通过 `task.handOff()` 交接给你在浏览器中完成登录或验证，完成后再继续自动化执行；绝不硬编码密码，也绝不绕过验证码。

</details>

<details>
<summary><strong>4. 为什么后端 502 或登录过期不会报成产品 Bug？</strong></summary>

阶段 6 内置“失败四分法”：产品缺陷标 `FAIL` 出具缺陷报告；环境/接口/数据阻塞标 `BLOCKED` 单独记录；脚本/定位器问题先核对快照修正再重测。

</details>

---

## 延伸阅读

- [一页式简介（INTRO.md）](./skills/web-qa-flow/INTRO.md)
- [最短上手指南（quick-start.md）](./skills/web-qa-flow/quick-start.md)
- [多格式导出规范（output-formats.md）](./skills/web-qa-flow/output-formats.md)
- [脱敏端到端示例（sample-run.md）](./skills/web-qa-flow/examples/sample-run.md)

## License

MIT © [caijiepeng](https://github.com/JayCJP)
