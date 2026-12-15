# `ego-browser` 执行契约与 Flaky 四分法指南

本指南在进入**阶段 5（浏览器自动化执行）**与**阶段 6（失败分流与缺陷分析）**前必须读取。

---

## 一、前置门禁与指南加载

1. **检查宿主可用性**：开始浏览器操作前，先在终端执行：
   ```bash
   ego-browser skill
   ```
   完整读取其输出（直至 `[ego-browser:skill] end of guide`），严格以当前安装版本输出的 API 为准。会话被压缩总结或执行 `ego-browser upgrade` 后，必须重新运行 `ego-browser skill`。
2. **不可用处理**：若宿主未安装 `ego-browser` Skill 或 CLI 不可用，立即将阶段 5 标为 `BLOCKED`、全部待执行用例标为 `NOT_RUN`，如实说明阻塞原因；**严禁伪造执行结果，严禁擅自切换为 Playwright/Puppeteer/curl 替代执行**。
3. **执行前授权核对**：未获得用户对以下 5 项的明确授权前，不得执行任何浏览器动作：
   - 目标环境（dev / test / staging；严禁默认对生产环境执行写操作）
   - 目标 URL / 路由范围
   - 视口/设备要求
   - 账号角色与登录方式（复用当前浏览器登录态 vs `handOff` 人工登录）
   - 允许动作范围（只读核验 vs 允许创建/修改测试数据 vs 允许删除）

---

## 二、`ego-browser` 核心运行规范

1. **严禁臆造 Playwright API**：`ego-browser` 是独立自定义 API，不是 Playwright。**不得**调用 `locator()`、`getByRole()`、`context()`、`expect()`、`route()` 等不存在的方法；仅使用 `ego-browser skill` 文档化的 TaskSpace / Page / FileChooser / mouse / keyboard API，缺封装时使用 `page.evaluate()` 或 `page.cdp()`。
2. **跨平台脚本、Git 外归档目录与绝对路径**：
   - 所有执行脚本与二进制/过程证据统一归档到 **Git 仓库之外**：`~/.web-qa-flow/runs/<project-name>/<YYYYMMDD-HHMM>-<feature-slug>/`（脚本放 `scripts/`，截图放 `evidence/screenshots/`，快照放 `evidence/snapshots/`，每轮中间结果 JSON 放 `evidence/raw/`，下载放 `evidence/downloads/` 且仅在有下载用例时创建，主索引写 `evidence/execution-log.json`）。
   - **Bash / Zsh**：可使用 `ego-browser nodejs <<'EOF' ... EOF`，或运行 `scripts/round-01.mjs`。
   - **Windows PowerShell**：严禁多行 `-e` 或 `Get-Content` 管道（PowerShell 5.1 会破坏双引号与非 ASCII 中文）。必须用文件写入工具在 Git 外运行目录的 `scripts/` 下创建 UTF-8 编码的独立 `.mjs` 文件（`round-01.mjs`、`round-02.mjs`…、`finish.mjs`），再通过**正斜杠绝对路径**执行：
     ```powershell
     ego-browser nodejs -e "await import('file:///C:/Users/<name>/.web-qa-flow/runs/<project-name>/<run-id>/scripts/round-01.mjs')"
     ```
   - `ego-browser nodejs` 不在 Shell 当前目录运行，读写任何文件与截图（如 `page.screenshot({ path })`、`download.saveAs()`、`setInputFiles()`）必须将 `~/.web-qa-flow/runs/...` 展开为**正斜杠绝对路径**。
3. **凭据与人工交接（`handOff`）**：
   - `ego-browser nodejs` **不继承 Shell 环境变量**（`process.env` 中无自定义密码变量），且严禁在 `.mjs` 脚本和报告中硬编码真实密码、Token 或 Cookie。
   - 遇登录页（无已登录态）、2FA、人机验证码（CAPTCHA）、扫码或浏览器权限弹窗时，调用 `await task.handOff()`，结束本轮脚本并清晰告知用户需在浏览器完成的操作；用户确认后再通过 `await takeOverTaskSpace(SPACE_ID)` 接管同一 TaskSpace 继续执行。
   - **严禁尝试破解、绕过或自动点击通过 CAPTCHA / 人机校验**。
4. **单域状态清理红线**：
   - 任何清理 Cookie / Cache / Storage 操作前，必须先读取 `ego-browser` Skill 目录下的 `references/clearing-state.md`。
   - TaskSpace 与用户日常标签页共享浏览器 Profile：**默认只允许单域/单页操作**：
     - 单域清理：`page.cdp("Storage.clearDataForOrigin", { origin, storageTypes: "cookies" })`
     - 删除单个 Cookie：`page.cdp("Network.deleteCookies", { name, domain, path })`
     - 忽略缓存刷新：`page.cdp("Page.reload", { ignoreCache: true })`
   - **严禁无审批调用全 Profile 清理命令**：`Network.clearBrowserCookies`、`Network.clearBrowserCache`、无 `browserContextId` 的 `Storage.clearCookies` 会不可逆清空用户所有站点会话；确需执行必须先向用户披露受影响 Cookie/域名数量及共享 TaskSpace，获单独批准后方可执行。
5. **观察与证据采集效率**：
   - 语义定位与 DOM 断言优先使用 `page.snapshot()`（注意默认仅含当前视口，视口外内容用 `page.snapshot({ scope: "full_page" })`，iframe 用 `page.snapshot({ scope: "subtree", root: "@ref" })`）。
   - 视觉验证与失败取证使用 `page.screenshot({ path: "/abs/path/..." })`；不要在每一步无脑同时调用 snapshot 和 screenshot。
   - `click()` / `fill()` / `hover()` / `dragAndDrop()` 会自动滚入视口，无需仅为操作而手动预滚；仅 `click` / `dblclick` / `hover` / `dragAndDrop` / `mouse.click` / `mouse.move` / `mouse.wheel` 支持 `{ label }` 选项，`fill()` / `press()` / `selectOption()` 等不可传动作 `label`。
6. **无侵入 JS 异常与 Console / Network 诊断采集**：
   - `ego-browser` 默认通过 `egoAutomated` 对 CDP 隐藏页面 Console 消息以防被反爬检测，**但这不是放弃前端异常采集的理由**。
   - **推荐默认做法（无侵入、不关 `egoAutomated`）**：进入目标测试页后，通过 `page.evaluate()` 挂载页面级异常监听器，在每轮末尾读取并写入 `execution-log.json`：
     ```js
     await page.evaluate(() => {
       if (!window.__qaErrors) {
         window.__qaErrors = [];
         window.addEventListener("error", (e) => window.__qaErrors.push({ type: "error", message: String(e.message || e.error) }));
         window.addEventListener("unhandledrejection", (e) => window.__qaErrors.push({ type: "unhandledrejection", message: String(e.reason) }));
       }
     });
     ```
   - 同时可配合 `performance.getEntriesByType("resource")` 或 `page.fetch()` 验证接口状态；若授权测试环境确需采集完整 `Runtime.consoleAPICalled`，可显式调用 `await page.cdp("egoAutomated.disable")` + `await page.cdp("Runtime.enable")`（仅限非生产测试环境）。
7. **写操作基线记录与测后恢复核验（Baseline & Restoration）**：
   - 凡涉及修改配置或写入测试数据，执行前必须先只读采集基线值，测试结束后按授权恢复原值并通过接口或页面刷新二次复核，将 `before` / `after` / `verifiedBy` 写入 `execution-log.json` 的 `dataRestoration` 字段。
   - `execution-log.json` 中每条用例记录建议包含：`id`、`status`、`url`、`viewport`、`roundScript`、`startedAt`、`finishedAt`、`consoleErrors`、`evidence`（路径数组）。
8. **TaskSpace 生命周期与收尾**：
   - 一次测试目标始终复用同一个 `SPACE_ID`，出错时**不要**新建 TaskSpace 掩盖状态。
   - 因 `handOff()` 或错误暂停时，**不要**调用 `task.finish()`。
   - 全部测试轮次完成并确认证据已落盘后，在**单独的最后一条脚本**中调用 `await task.finish({ keep: [] })` 关闭空间（仅当用户明确要求保留结果页时才传 `keep: ["pX"]`）。

---

## 三、失败四分法分流（阶段 6 核心）

当某条用例在浏览器执行中未达到预期结果时，**严禁直接报为产品缺陷**，必须先观察当前页面快照/截图并按以下四类分流：

| 分类 | 典型特征 | 处理方式 | 最终状态与去向 |
| --- | --- | --- | --- |
| 1. 产品缺陷 | 页面行为/文案/状态/计算与需求 AC 明确不符；前端出现未捕获 JS Error；合法请求触发异常 UI | 检查现场后**至多复测 1 次**确认复现率（`2/2` 或 `1/2`），保留完整脱敏证据 | 用例标 `FAIL`，写入缺陷汇总与逐条缺陷报告 |
| 2. 脚本/定位器/等待/工具伪影 | 定位器多匹配或写错、未等待异步就绪、元素在视口下方未用 `full_page`，或自动化工具重试造成的伪影（如 `dblclick()` 超时重试在短时间内反复触发点击） | 检查当前页快照修正脚本，防重复提交/高频点击改用原生 `mouse.click({ clickCount: 2 })` 或间隔单击复核真实行为 | 修正后按真实观察定级，**不把工具伪影误报成产品 Bug** |
| 3. 环境/接口/数据阻塞 | 测试环境不可达、后端 502/503/504、测试数据被污染或未初始化、依赖服务宕机 | 记录 HTTP 状态码、脱敏请求摘要与时间 | 用例标 `BLOCKED`，记入报告“环境/数据问题”，**不与产品 `FAIL` 混写** |
| 4. 人工前置阻塞 | 登录态中途过期、弹出人机验证码/2FA、浏览器权限弹窗 | 调用 `task.handOff()` 请求用户协助；若用户无法介入则中止该用例 | 无法继续时用例标 `BLOCKED`，在报告中计入 `handOff` / 阻塞统计 |
