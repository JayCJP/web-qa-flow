# web-qa-flow Plugin

跨平台前端浏览器自动化测试工作流插件，原生兼容 **Antigravity (`agy`)**、**Claude Code**、**Codex**、**CodeBuddy** 的 `/plugin` 安装规范，同时内置独立的 `skills/web-qa-flow/` 技能包。

## 工作流程（8 阶段闭环）

```text
[设计准备] 0.输入清点 → 1.可测试性评估 → 2.待补信息(Q-xx) → 3.测试方案 → 4.用例设计(多角色合并)
                                                                              │
                                                                 (用户明确授权后进入执行)
                                                                              ▼
[执行收口] 5.ego-browser执行(采集证据/JS异常) → 6.失败四分法/缺陷&观察项报告 → 7.测试汇总报告
```

详细说明见 [skills/web-qa-flow/README.md](skills/web-qa-flow/README.md) 与 [skills/web-qa-flow/INTRO.md](skills/web-qa-flow/INTRO.md)。

---

## 通过 `/plugin` 安装

> 以下 `<repo-or-path>` 可替换为你的远程 Git 地址（如 `https://github.com/<you>/web-qa-flow`）或本机路径（如 `D:/test-blanch/web-qa-flow`）。

### 1. Antigravity (`agy`)

使用根目录 `plugin.json`，自动加载 `skills/web-qa-flow/SKILL.md`：

```bash
agy plugin install <repo-or-path>
```

或在对话中使用 `/plugin` 选择安装该插件仓库。

### 2. Claude Code

使用 `.claude-plugin/marketplace.json` 与 `.claude-plugin/plugin.json`：

```text
/plugin marketplace add <repo-or-path>
/plugin install web-qa-flow@web-qa-flow
```

### 3. Codex

使用 `.codex-plugin/plugin.json`（声明 `"skills": "./skills/"`）：

- 在 Codex 中通过 `/plugin` 添加本仓库路径或远程地址即可安装启用。

### 4. CodeBuddy

使用 `.codebuddy-plugin/plugin.json`（声明 `"skills": ["./skills/web-qa-flow"]`）：

- 在 CodeBuddy 中通过 `/plugin` 添加本仓库路径或远程地址即可安装启用。

### 5. 直接复制 Skill（不走插件系统）

直接复制 `skills/web-qa-flow/` 到目标工具的 `skills/` 目录（如 `~/.claude/skills/`、`~/.codex/skills/`、`~/.codebuddy/skills/`、`~/.gemini/skills/`、`~/.gemini/config/skills/`、`~/.agents/skills/`）。

---

## 插件目录结构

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
├── README.md                          # 插件总览与多端 /plugin 安装指南
└── skills/
    └── web-qa-flow/                   # 独立自洽的 Skill 包（v0.0.2）
        ├── SKILL.md
        ├── INTRO.md
        ├── README.md
        ├── quick-start.md
        ├── output-formats.md
        ├── agents/openai.yaml
        ├── prompts/web-qa-flow.md
        ├── references/
        ├── examples/
        └── evals/
```
