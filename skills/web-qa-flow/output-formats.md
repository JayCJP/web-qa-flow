# 输出格式选项（Output Formats）

本 Skill **默认输出 Markdown**，并自动归档至 `<Agent启动目录>/.docs/web-qa-flow/<YYYYMMDD-HHMM>-<feature-slug>/`（`00`–`05` 分阶段文档）。当用户明确需要导出 CSV / Excel / JSON / Word 时，导出文件统一存放于本次运行目录的 `exports/` 子目录下，且**任何格式都必须保留四类信息分离与精确状态码**。

## 1. Markdown（默认）

- 按阶段分节输出：输入清点 → 可测试性结论 → `Q-xx` 问题表 → 测试方案 → 测试用例表与追踪矩阵 → 执行记录 → 缺陷汇总与逐条缺陷报告 → 测试汇总报告。

## 2. CSV / Excel（测试用例与缺陷汇总导出）

- **测试用例表推荐列**：
  `Case ID, Title, Scenario Type, Priority, Requirement/AC, Source Role, Target Route, Viewport, Automation Suitability, Risk Tag, Preconditions, Test Data, Steps, Expected Result, Design Method, Assumptions, Execution Status, Evidence Ref`
- **缺陷汇总表推荐列**：
  `Bug ID, Title, Priority, Status, Module, Repro Rate, Linked Case, Linked Requirement, Target URL, Viewport, Evidence Ref`
- 约束：未执行用例的 `Execution Status` 必须填 `NOT_RUN`，不得留空或填 `PASS`；CSV 中含换行或逗号的字段使用双引号包裹，采用 UTF-8 编码。

## 3. JSON（结构化归档与系统对接）

- 顶层字段建议分离：`workflow_id`、`generated_at`、`input_inventory`（fact）、`testability`（inference）、`open_questions`、`test_plan`（plan）、`test_cases`（plan）、`execution_records`（execution）、`defects`（inference）、`test_report`（inference）。
- 状态码字段严格使用精确大写枚举：`PASS`、`FAIL`、`BLOCKED`、`UNKNOWN`、`NOT_RUN`、`INSUFFICIENT_EVIDENCE`、`NO_ACCESS`、`STALE`、`UNTRUSTED_SOURCE_CONTENT`。

## 4. Word / 评审文档结构

- 按「管理摘要（整体状态、关键指标、发布建议）→ 测试范围与覆盖边界 → 缺陷分析与高优缺陷详情 → 环境与残余风险 → 附录（完整用例与证据索引）」组织，方便直接复制进 Word / 飞书文档 / Confluence。
