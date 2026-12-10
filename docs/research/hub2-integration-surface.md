# `hub2` 应用接入面只读调研报告（供 Radar Issue #5 / #9 / #10 决策）

> 调研对象：`/Users/binqiuyu/Develop/bqyweb/hub2`（严格只读审查源码、配置模板与文档）  
> 关联工单：`fefefefei/radar#11`（父议题 `#2`）  
> 术语约定：沿用 `hub2/GLOSSARY.md`（认证网关、管家、Hermes、侧车、受控发布、送达、Find 偏好 / 偏好摘要 / 定时发现）。

## 一句话核心结论

`hub2` 已具备「独立前端页签 + `hub_butler` 独立后端/MCP/私有资产路由 + 网关 `/_internal/butler-verify` 委托鉴权」的成熟应用接入范式（即 `Find` 模式），但存在**三项硬性架构/配置边界冲突**：
1. **全局禁止嵌套框架**：Nginx 与本地网关默认对全部 HTML/静态路由下发 `X-Frame-Options: DENY` 与 CSP `frame-ancestors 'none'`，直接阻断同源 `<iframe src>`，且父页 CSP 无 `'unsafe-inline'`，阻断 `srcdoc` 内联脚本（`deploy/templates/nginx-hub.conf.example:153-155,165-167`；`apps/hub_auth/app.py:726-734`；`devtools/gateway.py:90-94`）。
2. **悬浮管家按钮无上下文通路**：右下角 `#fab` 只是指向 `#butler` 的纯锚点链接，无页面/期刊上下文注入机制（`apps/site/index.html:165-168`；`apps/site/js/app.js:110,158`）；`HermesClient.start_run` 也无专用系统上下文参数，Find 仅靠在用户消息末尾拼装服务端标记行并由投影层正则剥离来实现运行时注入（`apps/hub_butler/hermes_client.py:206-222`；`apps/hub_butler/api.py:89-97,813-818`）。
3. **每日动态 HTML 不得落入 `/var/www` 受控前端目录，且侧车不采集外部脚本用量/费用**：`/var/www/hub.binqiuyu.com` 受 `git HEAD` 白名单受控发布与 `ProtectSystem=strict` 保护（`deploy/release-sets.sh:17,42-44`；`deploy/release-deploy.sh:82-85`）；每日动态生成的期刊 HTML 必须作为运行时数据落入服务私有数据目录，经由后端受保护路由动态送达并单独覆写响应头；同时 `sidecar` 仅从 Hermes 本机 `state.db` 的 `session_model_usage` 表读取 token 数量，**不统计货币费用，也不自动采集外部脚本 API 调用**（`apps/sidecar/server.py:547-558,618`；`apps/sidecar/usage_ledger.py:123-155`）。

---

## 第一部分：`apps/site` 前端外壳与静态画布嵌套限制

### 1. 顶栏导航注册、Hash 路由与切页动画

| 机制 | 源码依据 | 关键事实与接入改点 |
| --- | --- | --- |
| 顶栏导航 DOM | `apps/site/index.html:16-25` | `<nav class="tabs" id="tabs">` 内包含 1 个滑动红块 `<span class="nav-indicator">` 和 6 个 `<a href="#<view>" data-view="<view>">`（`usage` 首页、`vault` 保险、`digest` 情报、`approvals` 审批、`find` Find、`butler` 管家）。 |
| 顶栏网格与 Tab 宽度 | `apps/site/css/views.css:22,28-35,687` | `.header` 为三列 grid `1fr auto 1fr`（`<=980px` 为 `auto 1fr auto`）；`.tabs` 为横向可滚动 flex（`overflow-x:auto`），每项 `flex: 0 0 90px`（`6×90=540px`，新增第 7 项后变为 `630px`）。 |
| 合法视图白名单 | `apps/site/js/app.js:35,113` | `TITLES = {usage:'首页',vault:'保险',digest:'情报',approvals:'审批',find:'Find',butler:'管家'}`；未命中 `TITLES[name]` 时回退 `'usage'`。新增 `radar` 必须在 `TITLES` 注册。 |
| 切页收缩/回弹动画 | `apps/site/js/app.js:40-48,130-150` | `VIEW_PANELS` 声明各视图在切页时参与 WAAPI 缩放的主面板选择器（旧页 120ms 缩至 `scale(.988)`，新页 160ms 弹回 `scale(1)`；红块 `.nav-indicator` 240ms 滑动跟随）。 |
| Hash 路由与视图显隐 | `apps/site/js/app.js:102-111,152-158,175`<br>`apps/site/css/views.css:43-47` | 完全依赖 URL `#hash`：点击 `#tabs a[data-view]` 调用 `showView` 并写 `location.hash`，监听 `hashchange`；`paintView` 切换 `<section class="view" id="v-<name>">` 的 `.active` 类并更新 `document.title`（`BQY · HUB · <标题>`）。`apps/site/css/views.css:43-44` 用 `.view { display:none }` / `.view.active { display:flex; flex-direction:column }` 切换。 |
| 前端结构门禁 | `tests/frontend/test-structure.mjs:10-30` | 自动校验 `index.html` 与其引用的 CSS/JS 模块中所有本地资源路径存在、无 `http(s)://` 外部资源依赖（`test-structure.mjs:21`）、无内联 JPEG base64，并断言各 `id="v-<name>"` 与 `js/features/*.js` 导入无 DOM 副作用。 |

**新增 `Radar` 页签的最小前端改动面**：
1. `apps/site/index.html`：`#tabs` 增加 `<a href="#radar" data-view="radar">...</a>`，body 增加 `<section class="view" id="v-radar">...</section>`；
2. `apps/site/js/app.js`：`TITLES` 与 `VIEW_PANELS` 增加 `radar` 映射，引入并调用 `initRadar(...)`；
3. `apps/site/js/features/radar.js`：独立模块导出 `initRadar()`（需保证 `import` 时无顶层 DOM 副作用以通过 `tests/frontend/test-structure.mjs:30`）；
4. `apps/site/css/views.css`：为 `#v-radar` 添加布局规则；
5. 若修改 `tests/frontend/test-structure.mjs:27`，补入 `'radar'` 检查。

---

### 2. 羊皮纸外壳与「」取景框角标画框的样式复用

- **色彩与字体 Token**：`apps/site/css/tokens.css:11-64` 定义全站字体（`Fraunces`、`Bevan`、`Pozhen Dazi Youinti`）及核心色板：`--paper: rgb(230,213,180)`、`--card-solid: rgb(247,238,218)`、`--ivory: rgb(250,246,236)`、`--ink: rgb(36,26,16)`、`--accent: rgb(142,36,55)`、`--olive: rgb(104,120,74)`、边框 `--border-strong: 2.5px solid var(--ink)`、阴影 `--shadow-panel`。
- **全局桌面纹与纸纹卡身**：
  - 全站背景亚麻纹 `.weave` 在 `apps/site/css/views.css:15-17`（`z-index:1`，`assets/linen.jpg` + `mix-blend-mode:multiply`）；视图 `.view` 必须保持 `z-index:2`（`apps/site/css/views.css:38-43`）才不会被布纹压暗。
  - 面板 `.panel` 在 `apps/site/css/components.css:2-4,12-19` 定义：象牙白底色 `var(--ivory)`、`2.5px` 实线边框、硬阴影，以及 `.panel::before` 叠加 `assets/paper.jpg` 纸纹（`z-index:-1; mix-blend-mode:multiply; opacity:.4`）。`.view > .panel` 自动占满高度（`flex:1 1 0; min-height:0`，`components.css:4`）。
- **四角「」取景框角标标题栏**：
  - `apps/site/css/components.css:22-40` 定义 `.panel-head`（`min-height:58px; padding:10px 20px; border-bottom:1.5px solid var(--ink); background:var(--card-solid)`），通过 `.panel-head::before`（`inset:4px` + 8 个 12px×2px / 2px×12px 的 `linear-gradient`）绘制四角取景角标。
  - **复用方式**：`<section class="view" id="v-radar">` 内部直接使用 `<article class="panel"><header class="panel-head"><h2>Radar</h2><span class="en panel-tools">...</span></header><div class="panel-body">...</div></article>`，即可零额外 CSS 完整复刻羊皮纸边框、纸纹质感与四角取景角标；若需内部满铺画布（去除 `.panel-body` 默认内边距 `16px 20px 20px` 与纵向滚动），可参照 `#v-find .panel-body`（`apps/site/css/views.css:232`）和 `#v-digest .panel-body`（`apps/site/css/views.css:193`）覆写为 `display:flex; overflow:hidden; padding:0`。

---

### 3. 右下角悬浮管家按钮（`#fab`）机制与上下文传递现状

- **实际形态与位置**：`apps/site/index.html:165-168` 为 `<a class="fab" href="#butler" id="fab">...<span class="tip">找管家聊聊 →</span></a>`（内部是一个 SVG 对话气泡图标，非 `💬` 字符）；`apps/site/css/views.css:634-641,689` 固定定位在右下角（桌面 `right:34px; bottom:34px; z-index:30`，移动端 `18px`）。
- **显隐控制**：`apps/site/js/app.js:110` 在 `paintView(name)` 中仅切换显隐：`document.getElementById('fab').style.display=name==='butler'?'none':'flex';`。
- **上下文传递缺失**：全仓范围内（`apps/site/js/app.js`、`apps/site/js/features/butler.js`）**没有任何点击事件拦截或上下文传参逻辑**。点击 `#fab` 的唯一效果是触发浏览器默认锚点跳转 `#butler` → `hashchange` → `showView('butler')`（`apps/site/js/app.js:158`）。`butler.js` 启动时拉取 `/api/butler/state` 并自动选中第一条未归档会话（`apps/site/js/features/butler.js:1282-1290`），不感知用户来自哪个页签、查看哪一期期刊或哪一个探索条目。
- **对 Radar（Issue #9）的直接影响**：若要实现「在 Radar 页内点击管家按钮/条目就地发起对话或自动带上当日期刊上下文」，必须在前端（自定义 `#fab` 或页内入口 + `butler.js` 接口/浮窗）与后端新建上下文传递协议。

---

### 4. 在壳内嵌套独立静态 HTML 画布（`iframe sandbox` / `srcdoc` / 同源 HTML）的技术约束

| 约束维度 | 源码/配置依据 | 具体限制与影响 |
| --- | --- | --- |
| **`X-Frame-Options: DENY` 与 `frame-ancestors 'none'`**（硬性冲突） | `deploy/templates/nginx-hub.conf.example:50,153,155,165,167`<br>`apps/hub_auth/app.py:726,731-734`<br>`devtools/gateway.py:90-94` | 生产 Nginx 的 `location /` 与 `location = /`，以及本地网关对所有 `text/html` 响应，均同时下发 `X-Frame-Options: DENY` 和 CSP `frame-ancestors 'none'`。**任何同源 HTML 若走默认静态路由，被 `<iframe src="...">` 嵌套时会被浏览器直接拒绝加载。** |
| **父页严格 CSP（无 `'unsafe-inline'` script）** | `deploy/templates/nginx-hub.conf.example:155,167`<br>`apps/hub_auth/app.py:731-734`<br>`devtools/gateway.py:90-94` | 壳页面 CSP 为：`default-src 'self'; script-src 'self' https://webapi.amap.com https://a.amap.com; style-src 'self' 'unsafe-inline'; img-src 'self' data: https://*.amap.com https://*.autonavi.com; connect-src 'self' https://*.amap.com wss://*.amap.com; worker-src 'self' blob:; frame-ancestors 'none'; base-uri 'none'; form-action 'self'`（网关自身 HTML CSP 甚至无 amap 域）。<br>1. **若用 `<iframe srcdoc="...">`**：规范上 `srcdoc` 继承父页 CSP，`script-src` 不允许 `'unsafe-inline'`，画布内任何 `<script>` 内联代码及 `onclick` 属性会被拦截；且 `base-uri 'none'` 禁止 `<base>` 标签，相对路径会按 `about:srcdoc` 解析失败。<br>2. **若用同源独立 URL `<iframe src="/api/radar/...">`**：拥有独立的响应 CSP 边界，不受父页 `script-src 'self'` 限制（前提是为该路径单独设置响应头，覆盖掉 `DENY` 和 `frame-ancestors 'none'`）。 |
| **`sandbox` 属性与 Cookie/API 隔离** | `apps/hub_auth/app.py:234-236`<br>`apps/hub_butler/api.py:240-241`<br>`apps/hub_butler/find_api.py:102-103` | 会话 Cookie `__Host-hub_session` 带 `Secure; HttpOnly; SameSite=Strict`；所有写端点校验 `Origin == settings.origin`。若 `<iframe sandbox="allow-scripts">` **省略 `allow-same-origin`**：画布运行在 opaque origin（`Origin: null`），其内部 `fetch` 将无法带上 `SameSite=Strict` Cookie 鉴权或通过精确 `Origin` 校验，也无法直接调用同源私有图片/API。但**加上 `allow-same-origin` + `allow-scripts` 后**，若同源嵌套不设额外防护，iframe 内 JS 可访问 `window.parent`（同源策略下可读取父页 Cookie 以外的 DOM 与 `getCsrf()` 所在内存闭包之外的全局状态）。因此对不完全可信的 AI 生成画布 HTML，**不建议同时授予 `allow-same-origin` 与 `allow-scripts` 访问父壳能力**——安全做法是：画布独立路由使用 `sandbox="allow-scripts"`（无 `allow-same-origin`，所有资源内联或带签名/自包含、交互通过 `postMessage` 经壳页白名单转发给 `/api/radar/*`），**或**若画布仅做纯展示+可控交互脚本且须拉取受保护同源图片，则需明确评估脚本信任边界与子域/CSP 隔离。 |
| **样式隔离与滚轮/高度链** | `apps/site/css/views.css:4-6,43-44`<br>`apps/site/css/components.css:7-8,41` | 桌面端 `body { height:100vh; overflow:hidden; }`，`.view` 固定 `calc(100vh - 64px)`。`<iframe>` 内文档样式天然与宿主 CSS（及 `*{scrollbar-width:none}`）双向隔离；宿主只需把 `#v-radar .panel-body` 设为 `display:flex; padding:0; overflow:hidden` 并让 `iframe` 占满 `flex:1; border:0`，即可与全屏视觉期刊画布无缝衔接。 |

---

## 第二部分：`apps/hub_auth` 与 `apps/hub_butler` 鉴权、API 与管家机制

### 1. `apps/hub_auth` 对路由与静态资产的鉴权代理规则

- **静态资产与网关职责分离**：
  - 生产态下 `hub_auth` **不托管应用静态资源**（`apps/hub_auth/app.py:13-14,680-682`），仅读取 `settings.static_dir/login.html` 注入 CSRF meta（`apps/hub_auth/app.py:243-266`；`apps/hub_auth/settings.py:90-92`）。
  - Nginx 静态托管 `location /` 通过 `auth_request /_internal/auth-check` 向网关子请求鉴权（`deploy/templates/nginx-hub.conf.example:120-129,147-169`）；`apps/hub_auth/app.py:618-626` 验证 `__Host-hub_session` Cookie（需同时匹配服务端 `X-Hub-Internal` 密钥），未登录返回 401，Nginx `error_page 401 = @hub_login` 302 重定向到 `/auth/login`（`deploy/templates/nginx-hub.conf.example:171-173`）。
  - 匿名白名单严格限定在登录必需文件（`/auth/login`、`login.css`、`tokens.css`、`login.js`）及正则精确列举的 6 个纹理/Logo/字体文件（`deploy/templates/nginx-hub.conf.example:60-74`；本地模式对应 `LOGIN_ASSETS`，`apps/hub_auth/app.py:53-57,700-701`）。
- **`/api/` 路由的硬性白名单限制**：
  - `apps/hub_auth/app.py:48-49,667-678` 定义 `API_WHITELIST = ("/api/sys", "/api/usage/weeks", "/api/acts", "/api/heartbeat", "/api/page-snapshot")`，且仅注册 `@app.get("/api/<path:rest>")` 代理到侧车。**任何不在该白名单的 `/api/*` 请求若落入 `hub_auth`，直接返回 `404 not_found`（`app.py:670-671`）。**
- **新应用（Find / Butler）的标准接入路由模式**：
  - 在 Nginx 配置中位于通用 `location /api/` **之前**，显式配置前缀反代到 `http://hub_butler`（Unix socket `/run/hub-butler/butler.sock`）：见 `deploy/templates/nginx-hub.conf.example:84-94`（`/api/butler/` 与 `/api/find/`）及本地代理 `devtools/proxy.py:61-63`。
  - 使用 `deploy/templates/hub-butler-proxy.conf.example:11-29` 清空浏览器伪造的 `X-Hub-Token` 与 `X-Hub-Internal`，并注入 `X-Client-IP`、`Cache-Control: no-store`、`X-Frame-Options: DENY` 等头。
  - **关键注意事项**：若未来新增 `/api/radar/...` 给 `<iframe>` 渲染 HTML，不能直接套用带 `X-Frame-Options: DENY` 的 `hub-butler-proxy.conf.example`，需要为 HTML 画布路由专门调整响应头。
- **委托鉴权（`/_internal/butler-verify`）与写门槛**：
  - `hub_butler` 不保存会话，通过 `AuthGatewayClient`（`apps/hub_butler/auth_gateway.py:71-190`）走本机 `unix:/run/hub-auth/gateway.sock` 或 `127.0.0.1` 调用网关 `POST /_internal/butler-verify`（`apps/hub_auth/app.py:630-663`），传入 `__Host-hub_session` 值、`X-Hub-CSRF`、`write`、`touch`。网关校验有效返回 `{"ok": true, "session_id": <session_id_hash>}`；不可达或协议异常统一 fail-closed 返回 `502 auth_unavailable`（`auth_gateway.py:42-52`）。
  - 所有写接口在委托网关前执行本地 `write_gates()`：精确校验 `Origin == settings.origin`、`Content-Type` 为 JSON（`request.is_json`）且请求体为 JSON 对象（`apps/hub_butler/api.py:231-247`；`apps/hub_butler/find_api.py:99-113`）。
- **私有二进制/静态资产（如图片）受保护送达范式**：
  - 参照 `apps/hub_butler/find_images.py:49-115`：`GET /api/find/images/<file>` 先过 `guarded_read()` 网关鉴权，再用严格正则 `IMAGE_FILE_RE.fullmatch(file)` + `os.path.realpath` 符号链接越界防线读取 `settings.find_images_dir` 下的文件，返回对应 MIME 与 `Cache-Control: private, max-age=315360000, immutable`（或针对每日变动文件使用 `private, no-cache` + ETag）。

---

### 2. `apps/hub_butler` 的应用级能力实现模式（以 Find 为参照）

| 能力维度 | 源码位置 | 现行实现机制 |
| --- | --- | --- |
| **浏览器读写 API** | `apps/hub_butler/find_api.py:44-262`<br>`apps/hub_butler/find_images.py:95-115` | 注册 `/api/find/places`（GET）、`/api/find/places/<id>`（GET）、`/api/find/places/<id>/feedback`（POST，`request_id` 幂等去重）、`/api/find/map-config`（GET）、`/api/find/preferences`（GET 只读）、`/api/find/confirmations`（GET 按 `origin_session_id` 过滤）、`.../resolve`（POST 唯一破坏性执行点）、`/api/find/images/<file>`（GET）。 |
| **内部受限动作通道** | `apps/hub_butler/find_internal.py:119,148-173,707-754` | 暴露 `POST /internal/find/<action>`，由 `X-Hub-Find-Token` 常量时间比对保护（未配置即 fail-closed 401）；Nginx（`deploy/templates/nginx-hub.conf.example:135-137`）与本地代理（`devtools/proxy.py:57-58`）均拦截 `/_internal/` 与 `/internal/` 对外暴露，仅供本机 MCP 进程调用。 |
| **持久层（SQLite）** | `apps/hub_butler/store.py:88-213`<br>`apps/hub_butler/find_store.py:74-196` | `ButlerStore` 混入 `FindStoreMixin`，单连接 + `RLock` + `BEGIN IMMEDIATE` 事务，生产库路径 `/home/hub-butler/data/hub-butler.sqlite3`（`apps/hub_butler/settings.py:15-20,112`），`schema_meta` 存轻量 KV（`find_home`、`find_preferences`）。 |
| **MCP Tools & Prompts** | `apps/hub_butler/find_mcp.py:237-916,1404-1616`<br>`deploy/templates/find-mcp.service.example:25-41` | 独立进程 `find-mcp.service`（`hub-butler` 用户，仅监听 `127.0.0.1:8770`，`--transport streamable-http`，Bearer 令牌鉴权），将 18 个 Tools 与 3 个 Prompts 暴露给 Hermes；写工具刻意省略 `readOnlyHint` 以触发 Hermes `trust: untrusted` 审批门（`find_mcp.py:67-77,177-190`）。MCP 工具 schema 变更上线后需刷新 Hermes MCP 缓存：`systemctl -M butler@.host --user restart hermes-gateway`（`docs/DEPLOY.md:178-185`）。 |
| **Hermes 对话调用与上下文注入** | `apps/hub_butler/hermes_client.py:102-289`<br>`apps/hub_butler/api.py:89-97,695-698,813-818`<br>`apps/hub_butler/monitor.py:55-68` | `HermesClient` 只调 Hermes 本机受限端点（`/api/sessions`、`/v1/runs`、`/v1/runs/<id>/events`、`/stop`、`/steer`、`/api/model/options`）。`start_run` 请求体只有 `{"session_id", "input", ...}`（`hermes_client.py:212-218`），无独立 `system_prompt` 或结构化 context 参数；`hub_butler` 是在 `api.py:814` 给用户消息末尾追加 `\n[System: Find 请求范围 find_scope=...]`（`text_sha256` 仍按原文算），再在历史消息投影（`api.py:697`）和 SSE delta 成行缓冲（`monitor.py:23-25,60-62`）里用正则 `FIND_SCOPE_MARKER_STRIP_RE` 剥离，做到「模型读得到、前端界面看不见」。注意：`sys_events` 只进前端投影，不进模型上下文（`api.py:30-31`）。 |
| **用户显式偏好存取** | `docs/agents/domain.md:51-57`<br>`apps/hub_butler/find_api.py:193-201`<br>`apps/hub_butler/find_store.py:303-365`<br>`apps/hub_butler/find_mcp.py:575-585,908-913` | 双层架构：完整偏好与规则档案由 Hermes 自管（`/home/butler/.hermes/skills/` 与 memories）；`hub_butler` 在 `schema_meta` (`find_preferences`) 保存最多 10 条 × ≤30 字的展示摘要。浏览器端只读（`GET /api/find/preferences`）+ 条目反馈（`POST .../feedback`），显式纠偏在对话中由管家通过 MCP `set_preferences`（带 `idempotency_key`）整份覆盖写回。 |
| **定时任务调度归属** | `apps/hub_butler/settings.py:339-340`<br>`apps/hub_butler/store.py:182-183`<br>`apps/hub_butler/find_mcp.py:689-768,884-915`<br>`docs/DEPLOY.md:353` | Find 内置调度（`find_schedule.py`）已于 issue #46 退役。**定时计划与编排完全归管家（Hermes）侧**。无浏览器会话时，Hermes 定时任务通过 MCP `issue_scope`（`session_id="schedule:<run_id>"`）申请运行级凭据、执行发现写入，结束时调用 `revoke_scope` 撤销。`hub_butler` 内部仅保留 `ReleaseFollowup` 周期补查线程专门用于发布核对（`apps/hub_butler/release_follow.py:1-30`；`apps/hub_butler/app.py:86-110`）。 |

---

## 第三部分：`apps/sidecar` 与部署/资产送达边界

### 1. `apps/sidecar` 的实际用量统计范围与限制

| 观测对象 | 源码依据 | 真实机制与边界限制 |
| --- | --- | --- |
| **服务权限与隔离** | `deploy/templates/hub-sidecar.service:18-34`<br>`apps/sidecar/server.py:58-63,1463-1469,1602` | 以 `butler:butler` 运行，`ProtectSystem=strict`、`ProtectHome=read-only`、仅 `ReadWritePaths=/home/butler/hub-sidecar`；只监听 `127.0.0.1:8765`，凭 `X-Hub-Token` 鉴权。 |
| **Token 用量采集** | `apps/sidecar/server.py:547-558,618,1263-1270,1501-1504,1552-1559`<br>`apps/sidecar/usage_ledger.py:24-155` | `read_usage_entries()` 每 15 秒以 SQLite 只读 URI（`file:<HERMES_HOME>/state.db?mode=ro`）查询 `session_model_usage` 表（`session_id, model, billing_provider, billing_base_url, billing_mode, task, input_tokens, output_tokens, cache_read_tokens, cache_write_tokens, reasoning_tokens`），按前 6 列六元组主键归档进 `usage_snapshots.db` 的 `token_archive`。`totals()` 与 `/api/tokens/by-session` 口径均为 `input + output`（`cache_read`、`cache_write`、`reasoning` 另列不计入 `total`）。 |
| **货币费用（Cost）** | `apps/sidecar/usage_ledger.py:34-44,150-155`<br>`apps/sidecar/server.py:1104` | **完全不采集、不计算任何人民币/美元费用金额**（无单价表、无账单拉取）。网卡流量也只记 `/proc` 字节差值（自注「默认路由网卡口径，含内网流向，非云账单」）。 |
| **外部脚本用量** | `apps/sidecar/server.py:547-558,618` | 源码自注「仅含 Hermes 本机数据库用量」。**任何在 Hermes 之外独立运行的 Python/Node 脚本或远端云管线直接调 LLM API，均不会进入 `state.db` 的 `session_model_usage` 表，因此 `sidecar` 无法自动采集。** |
| **已冻结模块** | `apps/sidecar/server.py:11-13,263-272,1156-1157` | `UsageSnapshots` 周差分统计已于 2026-11-04 停止更新并冻结，`/api/usage/weeks` 仅只读返回冻结历史（`meta.stale = true`）。 |

---

### 2. 线上目录映射与「受控发布 vs. 运行时动态产出」的送达边界

#### 2.1 线上受管目录与权限矩阵

| 组件 | 线上目录 / 路径 | 属主与权限 | 写入途径与服务沙箱约束 | 源码依据 |
| --- | --- | --- | --- | --- |
| **静态前端** | `/var/www/hub.binqiuyu.com` (`RL_WWW_ROOT`) | `builder:builder` `755/644` | 仅受控发布写入（`git ls-files -- apps/site`）；所有后端服务 `ProtectSystem=strict` 无写权限。 | `deploy/release-sets.sh:17,42-44`<br>`deploy/release-deploy.sh:82` |
| **认证网关** | `/opt/hub-auth/hub_auth` (`RL_GATEWAY_ROOT`)<br>数据 `/home/userauth/` | 代码 `root:www-data 750/640`<br>数据 `userauth` | 代码走受控发布；配置/库在 `/home/userauth/`。 | `deploy/release-sets.sh:18,46-49`<br>`deploy/release-deploy.sh:83`<br>`deploy/templates/hub-auth.service:56` |
| **管家服务** | `/opt/hub-butler/hub_butler` (`RL_BUTLER_ROOT`)<br>数据 `/home/hub-butler/data/` | 代码 `root:hub-butler 750/640`<br>数据 `hub-butler 700/600` | 代码走受控发布；运行时写 SQLite（`hub-butler.sqlite3`）与 `find_images_dir` 图片目录，单元 `ReadWritePaths=/home/hub-butler /run/hub-butler`。 | `deploy/release-sets.sh:19,51-54`<br>`deploy/release-deploy.sh:84`<br>`apps/hub_butler/settings.py:15-16,181-183`<br>`deploy/templates/hub-butler.service.example:14-16,62` |
| **状态侧车** | `/home/butler/hub-sidecar` (`RL_SIDECAR_DIR`) | `butler:butler 700/600` | 四份代码走受控发布；运行时只写自身目录的 `events.jsonl` 与 `usage_snapshots.db`。 | `deploy/release-sets.sh:20,56-62`<br>`deploy/release-deploy.sh:85`<br>`deploy/templates/hub-sidecar.service:25-30` |
| **Hermes 自管区** | `/home/butler/.hermes/skills/`、memories、`state.db` | `butler` | 受控发布**不覆盖**这些文件；Hermes 对 `/srv/hub-release` 无权访问，对 `/srv/hub-release-records/state.json` 只读。 | `docs/DEPLOY.md:331,351-352`<br>`docs/adr/0001-builder-single-entry-nopasswd.md:14-17`<br>`docs/adr/0003-hermes-readonly-consumer.md:3-11` |

#### 2.2 受控发布刚性规则 vs. 每日新期刊 HTML 的合法落位

1. **受控发布只管代码与随代码定版的静态外壳**：
   - `deploy/release-bundle.sh:43-52,69` 与 `deploy/release-sets.sh:25-44` 强制要求干净工作区、`main` 分支 CI 全绿（`ADR 0006`），文件内容与 SHA-256 哈希一律直接取自 `git cat-file blob HEAD:<path>`；
   - `deploy/release-deploy.sh:274-359` 在服务器端执行 `install`（逐文件比对 `sha256` 原子替换）与 `verify`；`deploy/release-records.py:139-177` 的 `remove_obsolete` 会在升级/回滚时核对受管清单内旧文件的哈希（若受管文件被外部改动则报错中止）。
2. **为什么每日动态生成的期刊 HTML 绝对不能直接写入 `/var/www/hub.binqiuyu.com`**：
   - **权限阻塞**：无论是 `butler`（Hermes）、`hub-butler` 还是 `userauth` 进程均配置了 `ProtectSystem=strict` 且属主不是 `builder`，在生产机上**物理上无权写入** `/var/www/hub.binqiuyu.com`；
   - **架构阻塞**：`ADR 0001` 禁止给 `builder` 增加第二条发布入口（`docs/adr/0001-builder-single-entry-nopasswd.md:3-13`），`ADR 0003` 规定仓库是受控发布物的唯一写方；将每日 AI 自动生成的内容纳入受控发布意味着每天都要 Git 提交、跑 CI、人工 SSH 签名传输并触发 `builder` 发布，这与「每日自动生成并可实时展示」相悖。
3. **合法落位与送达边界（同构 `Find` 运行时资产范式）**：
   - **落位（Storage）**：外壳代码（`apps/site` 中的 Radar 页签入口/JS/CSS、后端代码 `apps/hub_butler`、Nginx 模板）走**受控发布**上线；每日动态产出的期刊 HTML 及配套媒体文件作为**运行时数据资产**，落位在服务私有可写数据目录（如 `hub-butler` 的 `/home/hub-butler/data/radar_issues/` 或数据库表，参照 `settings.find_images_dir` 机制，`apps/hub_butler/settings.py:181-183`）。若由外部脚本或云端流水线生成，须通过带独立服务间令牌的受限内部写入接口（仿 `/internal/find/<action>` + `X-Hub-Find-Token`）或同步机制投递给 `hub_butler` 落盘，不可绕开服务边界直写 `/var/www`。
   - **送达（Delivery）**：新增 Nginx 前缀路由（如 `location /api/radar/`，置于 `location /api/` 之前）反代至 `hub_butler`（或独立后端），走 `/_internal/butler-verify` 同款会话鉴权；对期刊 HTML 响应单独返回 `X-Frame-Options: SAMEORIGIN` 与允许自身嵌入的 `Content-Security-Policy`（`frame-ancestors 'self'` 等），即可安全、实时地在 Radar 页签内嵌套展示，同时保持 `/var/www` 受控发布目录 100% 纯净。

---

## 对下游决策票（#5 / #9 / #10）的架构风险汇总

| 下游议题 | 是否存在硬性冲突 | 必须在设计阶段明确处理的决策点 |
| --- | --- | --- |
| **#5 外壳与画布契约** | **是（两处硬冲突）** | 1. 不能把每日 HTML 放 `/var/www` 直接 `<iframe src>`，会被全站 `X-Frame-Options: DENY` + `frame-ancestors 'none'` 拦截；<br>2. 不能依赖 `<iframe srcdoc>` 跑内联 `<script>`，会被父页 CSP（`script-src` 无 `'unsafe-inline'`）拦截；<br>3. 必须明确专用动态路由的 CSP 与 `sandbox` 组合（若去掉 `allow-same-origin`，画布不可直接带 `SameSite=Strict` Cookie 调 API，交互需经 `postMessage` 由壳页代理）。 |
| **#9 管家就地对话与反馈** | **是（通道与注入空白）** | 1. `#fab` 当前无点击拦截与上下文传递；<br>2. `HermesClient.start_run` 无系统提示词字段，需决定是沿用 Find 的「用户文本尾部拼标记行 + 投影剥离」机制，还是扩展 Hermes 接口；<br>3. 调度归属 Hermes 自管，Radar 后端只提供 MCP 工具与只读/确认/偏好存储（需明确若新增 MCP 工具，上线须重启 `hermes-gateway` 清缓存）。 |
| **#10 生成管线、送达与成本** | **是（落位与计费空白）** | 1. 禁止直写 `/var/www/hub.binqiuyu.com`，运行时期刊 HTML 必须落入 `/home/hub-butler/data/` 等私有目录并经受保护 API 送达；<br>2. 现行 `sidecar` 只读 Hermes `state.db` 且只计 token 数量（`input+output`）、不计人民币/美元成本；云端或独立脚本的 token 与费用预算监控无法靠现行 `sidecar` 自动覆盖，需单独立项扩展上报或由管线自行记录。 |
