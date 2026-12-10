# Radar 现有信号源可抓取性与 `last30days` 云端无头可行性调研

> 调研日期：2026-12-10  
> 调研对象：`README.md` 收录的全部 20 个条目（34 个入口 URL）、[`mvanhorn/last30days-skill`](https://github.com/mvanhorn/last30days-skill)（`v4.10.0`）及 [`zarazhangrui/follow-builders`](https://github.com/zarazhangrui/follow-builders)  
> 方法：对全部入口执行 `curl` 实测（含 HTTP 状态码、响应头、`User-Agent` 敏感性、`<link rel="alternate">`、常见 `/feed`/`/rss.xml`/`/atom.xml`/`/sitemap.xml` 及正文结构检查），并直接核查两个开源仓库的源码与官方文档。

---

## 一、核心结论

1. **现有 20 个收录条目中，仅部分入口适合作为云端每日增量动态源**：
   - **可直接稳定抓取的原生 Feed / API 入口**：OpenAI 工程团队 RSS、Andrej Karpathy BearBlog Atom/RSS（需带非空浏览器 `User-Agent`，否则 Cloudflare 返回 `404`）、Marina Mogilko 播客 RSS、Siteinspire RSS（其网页端返回 `429 Vercel Security Checkpoint`，但 `/websites/feed` 直接返回 `200` RSS XML）、3 个 YouTube 频道的原生 Atom feed（及播客/公开活动可用的 GitHub `.atom` / REST API），加上实测发现的 Andrew Ng `/writing` 上游 Ghost RSS（`charonhub.deeplearning.ai/tag/letters/rss/`）。
   - **需 SSR HTML 解析且无官方 RSS**：`anthropic.com/engineering`、`andrewng.org/writing`（可无 JS 抓取，但存在页面改版导致解析器失效的风险——实测 `anthropic.com/engineering` 当前文章链接已指向 `/research/<slug>`，而 `follow-builders` 旧解析器仍匹配 `/engineering/<slug>`）。
   - **云端无头直连受阻的动态平台**：X / Twitter（匿名 HTML 仅返回 5–8 条 SSR 预览且带登录引导、无分页和检索能力，生产抓取必须走官方 API 或付费/Cookie 通道）、LinkedIn（`Sign in to view ... full profile` 登录墙）、Instagram（JS 壳，正文仅 9 字符）、Awwwards（`403 Forbidden`）、Recent（`200` 但为纯客户端渲染 SPA 壳，`txt_len=426`，`sitemap.xml` 超时无响应）。
   - **本质为静态设计参考库 / 动效工具库 / 素材库 / 样板站（10 个条目）**：`60fps`、`Subframe Motion`、`useAnimations`、`定稿`、`Texture Labs`、`Public Domain Pictures` 及 4 个样板站（`Little Plains`、`incredibles`、`Topology`、`FIELD`）。其中 `Public Domain Pictures` 返回 Cloudflare `403 Just a moment...`，`Texture Labs` 在无头 `curl` 下触发 `HTTP/2 PROTOCOL_ERROR` / 空响应，`Topology` 为纯 CSR SPA（HTML 正文仅 8 字符）。这 10 个条目**不应纳入每日增量动态抓取流水线**，应沉淀为编辑系统或前端设计的**静态母题与参考索引**。
2. **`last30days-skill` 可以运行在云端无头定时环境（GitHub Actions / VPS），但绝不能用它替代「固定信号源的每日增量采集」**：
   - 在云端无头环境可零成本稳定运行的仅限 Hacker News（Algolia API）、Polymarket（Gamma API）、GitHub REST API、arXiv/Techmeme/Digg/News RSS CLI 及可选的 V2EX/掘金/dev.to；**Reddit 匿名 `.json` 已自 2026-05-28 起全量返回 `403`**（仓库注释与 `reddit_canary.py` 实证），其无密钥替代链（Brave/DDG/Startpage HTML + Shreddit + Arctic Shift）明确说明**GitHub Actions 等数据中心 IP 会高频触发 202/429 质询**；**X 免费路径依赖本地浏览器 Cookie（Bird），云端无 Cookie 环境必须付费使用 `XQUIK_API_KEY`、`XAI_API_KEY` 或 `X_BEARER_TOKEN`**；**YouTube `yt-dlp` 在云端数据中心 IP 易触发 bot 检查**。
   - **职责边界**：`follow-builders` 范式（固定清单 + 原生 RSS / 官方 API + `state` 去重）负责**「已知源的每日低成本增量采集」**；`last30days`（`--discover`、`--store`、`watchlist.py`）适合作为**「未知领域探索引擎 / 话题热度验证器」**（围绕主题跨社区聚合最近 30 天讨论与真实互动权重），配合付费 X/Web API Key 或带出口代理的 VPS 使用。

---

## 二、`README.md` 现有 20 个条目可抓取性实测矩阵

> 实测方法：使用 `curl -sS -L` 模拟桌面浏览器 `User-Agent`（`Chrome/131`）与无 UA 对比探测，记录最终 HTTP 状态码、响应头、`Server`/`cf-ray`、`<link rel="alternate">`、常见 Feed 路径及 `/sitemap.xml`。

### 2.1 AI 与软件工程 — 个人（5 人，17 个入口）

| 条目 | 入口类型与 URL | 实测 HTTP 状态 | 原生 RSS / Atom / API | JS 渲染需求 | 反爬 / 登录墙 / 实测现象 | 定位判定 |
|---|---|---|---|---|---|---|
| **Matt Pocock** | 个人网站 `https://www.mattpocock.com/` | `200`（Vercel） | **无**（无 `alternate` 链接，`/sitemap.xml` `404`） | 否（静态 HTML，4.2 KB） | 无拦截；页面仅含自我介绍与外链（`/twitter`、`/youtube`、`aihero.dev`），无文章列表 | 非动态文章源（仅名片页） |
| **Matt Pocock** | YouTube `https://www.youtube.com/c/mattpocockuk` | `200`（`esf`） | **有**：`https://www.youtube.com/feeds/videos.xml?channel_id=UCswG6FSbgZjbWtdf_hMLaow`（`200`） | 列表无需 JS（Atom XML 直接返回，最新条 `2026-11-18`） | 频道页 HTML 带 `<link rel="alternate">`；若需字幕，云端 `yt-dlp` 有数据中心 IP 风控 | **每日/近期增量动态源（高可行）** |
| **Matt Pocock** | X / Twitter `https://twitter.com/mattpocockuk` | `200`（重定向 `x.com`，`cloudflare envoy`） | **无免费公开 RSS** | 完整时间线/分页/检索需 JS 或 API | 匿名 SSR 仅附带少量（实测 6 条）`<article>` 与登录引导；无分页、无稳定完整拉取，须走 X API v2 或第三方服务 | **增量动态源（有认证门槛）** |
| **Lauren Tan (`poteto`)** | GitHub `https://github.com/poteto` | `200`（`github.com`） | **有**：`https://github.com/poteto.atom`（`200`，最新 `2026-12-04`）及 REST API `/users/poteto/events/public` | 否 | 公开 Atom 与 API 均可用；API 匿名限流 60 次/小时，配 `GITHUB_TOKEN` 升至 5,000 次/小时 | **增量动态源（高可行，低信号密度）** |
| **Lauren Tan (`poteto`)** | X / Twitter `https://x.com/poteto` | `200`（`cloudflare envoy`） | **无免费公开 RSS** | 同上 | 同上（实测匿名 SSR 仅返回 5 条 `<article>` 预览及登录提示） | **增量动态源（有认证门槛）** |
| **Andrej Karpathy** | 个人网站 `https://karpathy.ai/` | `200` | **无** | 否（纯静态 HTML，34 KB） | 无拦截；偏简历与代表作导航，更新极低频 | 静态个人主页（非每日动态源） |
| **Andrej Karpathy** | 博客 `https://karpathy.bearblog.dev/` | **带浏览器 UA `200`；无 UA `404`**（Cloudflare） | **有**：`https://karpathy.bearblog.dev/feed/`（Atom，`200`）与 `https://karpathy.bearblog.dev/feed/?type=rss`（RSS，`200`） | 否 | **注意 UA 门槛**：无 UA 或默认空 UA 请求被 Cloudflare 直接返回 `404 Not found`，必须伪装标准浏览器 `User-Agent` | **增量动态源（高可行，需伪装 UA）** |
| **Andrej Karpathy** | YouTube `https://www.youtube.com/@AndrejKarpathy` | `200` | **有**：`https://www.youtube.com/feeds/videos.xml?channel_id=UCXUPKJO5MZQN11PqgIvyuvQ`（`200`，最新 `2025-02-27`） | 列表无需 JS | 注意应从 `<link rel="alternate">` 提取 `channel_id`（直接正则匹配整页 `"channelId"` 会误命中推荐频道 `UCYO_jab_esuFRV4b17AJtAw`） | **增量动态源（高可行，更新低频）** |
| **Andrej Karpathy** | X / Twitter `https://twitter.com/karpathy` | `200`（重定向 `x.com`） | **无免费公开 RSS** | 同上 | 同上（实测匿名 SSR 返回 8 条历史/置顶混排，最近一条为 `2026-11-26`，非实时完整时间线） | **增量动态源（有认证门槛）** |
| **Andrej Karpathy** | GitHub `https://github.com/karpathy` | `200` | **有**：`https://github.com/karpathy.atom`（`200`，仅返回 `2018-04-07` 旧记录）；REST `/users/karpathy/repos?sort=pushed`（`200`，最新 push `2026-09-07`） | 否 | `/events/public` 当前返回空数组 `[]`；追踪代码动态建议改查 `/repos?sort=pushed` 或 releases | **增量动态源（高可行，更新低频）** |
| **Andrew Ng（吴恩达）** | 个人网站 `https://www.andrewng.org/` | `200`（Vercel） | **无** | 否（Next.js SSR） | 无拦截；介绍页 | 静态个人主页 |
| **Andrew Ng（吴恩达）** | 文章与每周来信 `https://www.andrewng.org/writing` | `200`（Vercel） | 网页本身无 `<link rel="alternate">`；**实测其文章链接指向 `charonhub.deeplearning.ai`，该 Ghost 站提供原生 RSS**：`https://charonhub.deeplearning.ai/tag/letters/rss/`（`200`，含全文 `<content:encoded>`，最新 `2026-12-04`） | 否（SSR HTML 直接含外链） | 无拦截；直接订阅 `charonhub.deeplearning.ai/tag/letters/rss/` 即可稳定获取每周来信，无需抓 HTML | **每日/每周增量动态源（高可行）** |
| **Andrew Ng（吴恩达）** | X / Twitter `https://twitter.com/AndrewYNg` | `200`（重定向 `x.com`） | **无免费公开 RSS** | 同上 | 同上（实测 SSR 7 条预览，含登录墙） | **增量动态源（有认证门槛）** |
| **Andrew Ng（吴恩达）** | LinkedIn `https://www.linkedin.com/in/andrewyng/` | `200`（`cloudflare`） | **无** | 强登录墙 | 响应体含 `Sign in to view Andrew’s full profile` / 登录表单，动态帖子不可匿名抓取 | **不可直接匿名抓取（强登录墙）** |
| **Marina Mogilko** | 个人网站与播客 `https://marinamogilko.co/` | `200`（Vercel） | **有**：`<link rel="alternate">` 指向 `https://anchor.fm/s/105af30ec/podcast/rss`（`200`，RSS 2.0 XML） | 否 | 无拦截；播客音频/元数据直采完全可行 | **增量动态源（高可行）** |
| **Marina Mogilko** | YouTube `https://www.youtube.com/@siliconvalleygirl` | `200` | **有**：`https://www.youtube.com/feeds/videos.xml?channel_id=UCiq1FIgtEK7LRAOB1JXTPig`（`200`，最新 `2026-12-08`） | 列表无需 JS | `<link rel="alternate">` 可直接提取准确 `channel_id` | **每日增量动态源（高可行）** |
| **Marina Mogilko** | Instagram `https://www.instagram.com/siliconvalleygirl/` | `200` | **无** | 是（纯客户端壳） | 无正文输出（HTML `txt_len=9`，仅 `Instagram` 标题与混淆 JS），不可无头直采 | **不可直接匿名抓取（强反爬/登录墙）** |

---

### 2.2 AI 与软件工程 — 团队博客（2 组，3 个入口）

| 条目 | 入口与 URL | 实测 HTTP 状态 | 原生 RSS / Atom / API | JS 渲染需求 | 反爬 / 登录墙 / 实测现象 | 定位判定 |
|---|---|---|---|---|---|---|
| **Anthropic 工程团队** | `https://www.anthropic.com/engineering` | `200`（Cloudflare） | **无官方 RSS**（亦无 `<link rel="alternate">`；`sitemap.xml` `200` 但不含 `/engineering/` 索引，文章实际在 `/research/<slug>` 下） | 否（Next.js SSR，HTML 348 KB，含文章标题与链接） | 无 JS 挑战拦截；**重大解析漂移实证**：`follow-builders` 源码按 `/engineering/<slug>` 抓取，但实测当前 `/engineering` 页面上的文章链接已变为 `/research/<slug>`（如 `/research/migrating-api-to-rust`），HTML 抓取需维护规则 | **增量动态源（中可行：可 SSR 抓取，但易受路径/DOM 改版影响）** |
| **OpenAI 工程团队** | `https://openai.com/news/engineering/` 与 `https://openai.com/news/engineering/rss.xml` | 网页 `200`（含 `challenge-platform` 脚本）；**RSS `200`**（无 UA 亦 `200`，16.4 KB XML） | **有官方原生 RSS**：`https://openai.com/news/engineering/rss.xml` | 否（直接消费 RSS XML） | 网页端部署 Cloudflare；**RSS 端点无 UA 即可直连返回** | **增量动态源（高可行，首选官方 RSS）** |

---

### 2.3 网页设计 — 灵感画廊（3 组，4 个入口）

| 条目 | 入口与 URL | 实测 HTTP 状态 | 原生 RSS / Atom / API | JS 渲染需求 | 反爬 / 登录墙 / 实测现象 | 定位判定 |
|---|---|---|---|---|---|---|
| **Awwwards** | `https://www.awwwards.com/#nominees` | **`403 Forbidden`**（`nginx`，9 字节） | **无** | 未知（入口直接 403） | 无头 HTTP 请求直接被 `403` 拒绝（含伪装 `Chrome/131` UA） | **云端不可直抓（反爬 403）** |
| **Siteinspire** | `https://www.siteinspire.com/websites` 与 `https://www.siteinspire.com/websites/feed` | 网页 **`429`**（`Vercel Security Checkpoint`，要求 JS）；**RSS `200`**（无 UA 亦 `200`，75.1 KB XML） | **有官方原生 RSS**：`https://www.siteinspire.com/websites/feed` | 网页端须过 Vercel JS 检查；**RSS 无需 JS** | **典型分裂**：HTML 网页被 Vercel Security Checkpoint 拦截，但官方 RSS 通道完全开放 | **每日增量动态源（高可行，仅限走 RSS）** |
| **Recent** | `https://recent.design/websites` | `200`（Cloudflare） | **无**（`/sitemap.xml` 请求超时/返回空） | **是（纯 SPA）** | HTML 260 KB 但正文仅 426 字符（仅导航栏与分类文字），页面仅加载 `/assets/main-*.js` 客户端渲染卡片；无 SSR 作品链接 | **低可行（需无头浏览器或逆向内部 API）** |

---

### 2.4 网页设计 — 动效、素材库与样板站（10 个条目，静态参考/母题层）

| 分类 | 条目与 URL | 实测 HTTP 状态 | 原生 RSS / Sitemap / JSON | JS 渲染需求 | 反爬 / 登录墙 / 实测现象 | 定位判定 |
|---|---|---|---|---|---|---|
| **动效** | **60fps** `https://60fps.design/` | `200`（Framer） | 无 RSS；`/sitemap.xml` `200`（298 KB） | 否（SSR 静态页面，`txt_len=11,879`） | 无拦截；部分条目带 `#pro` 标记 | **静态参考/动效库**（适合母题研究，非每日动态源） |
| **动效** | **Subframe Motion** `https://www.subframe.com/motion` | `200`（Cloudflare） | 无 RSS；`/sitemap.xml` `200`（sitemapindex） | 否（Next.js SSR，`txt_len=20,075`） | 无拦截；开源 React 动效组件库（支持 MCP） | **静态参考/组件库** |
| **动效** | **useAnimations** `https://useanimations.com/zh` | `200`（Netlify） | 无 RSS；`<link rel="alternate" type="application/json" href="/icons.json">` `200`（391 KB 全量图标索引 JSON） | 否 | 无拦截；300 个固定 MIT 动态图标库 | **静态图标素材库** |
| **动效** | **定稿 (Dinggao)** `https://dinggao.design/` | `200`（Cloudflare） | 无 RSS；`/sitemap.xml` `200`（33.8 KB） | 否（Next.js SSR，`txt_len=7,328`） | 无拦截；首页标示 `+ 42 new this week · 172 finals live`，属组件库级低频更新，可按周轮询 `sitemap.xml` 检查新增 Kit，不宜作每日资讯源 | **静态/低频组件库** |
| **素材库** | **Texture Labs** `https://texturelabs.org/` | **`HTTP 0`**（`curl (92) HTTP/2 PROTOCOL_ERROR`；强制 `--http1.1` 返回 `curl (52) Empty reply from server`） | 不可达 | 未知 | TLS/HTTP 层直接断开无头 `curl` 连接 | **静态素材库（且无头请求被连接层拒绝）** |
| **素材库** | **Public Domain Pictures** `https://www.publicdomainpictures.net/en/` | **`403`**（Cloudflare） | 无 | 是（Cloudflare JS 质询） | 返回 `Just a moment... Enable JavaScript and cookies to continue` | **静态素材库（且有 Cloudflare 强反爬）** |
| **样板站** | **Little Plains** `https://littleplains.com/` | `200`（Vercel） | 无 RSS；`/sitemap.xml` `200`（6.4 KB） | 否（Next.js SSR，`txt_len=2,695`） | 无拦截；设计工作室官网 | **静态设计样板站（母题参考）** |
| **样板站** | **incredibles** `https://incredibles.dev/` | `200`（Cloudflare） | 无 RSS；`/sitemap.xml` `200`（跳转 `/sitemap_index.xml`） | 否（SSR HTML，`txt_len=6,685`） | 无拦截；创意开发团队官网 | **静态设计样板站（母题参考）** |
| **样板站** | **Topology** `https://www.topology.vc/` | `200`（Cloudflare） | 无 RSS；`/sitemap.xml` `404` | **是（纯 CSR SPA）** | HTML 仅 2.6 KB（`txt_len=8`，仅 `<title>Topology</title>` + `/build/index-BnOxIEqG.js`） | **静态设计样板站（须浏览器渲染，母题参考）** |
| **样板站** | **FIELD** `https://mp2omwzlqp2mg.ok.kimi.link/` | `200`（Cloudflare） | 无 | 否（静态 HTML 8.2 KB，WebGPU/TSL/GSAP 依赖客户端 GPU） | 无拦截；托管在临时预览域名 `ok.kimi.link` 的单页 WebGPU 演示 | **静态交互样板站（母题参考，注意临时域名失效风险）** |

---

## 三、`mvanhorn/last30days-skill` 云端无头环境可行性核查

> 依据仓库源码（[`SKILL.md`](https://github.com/mvanhorn/last30days-skill/blob/HEAD/skills/last30days/SKILL.md)、[`CONFIGURATION.md`](https://github.com/mvanhorn/last30days-skill/blob/HEAD/CONFIGURATION.md)、[`pyproject.toml`](https://github.com/mvanhorn/last30days-skill/blob/HEAD/pyproject.toml)、[`scripts/last30days.py`](https://github.com/mvanhorn/last30days-skill/blob/HEAD/skills/last30days/scripts/last30days.py)、[`scripts/watchlist.py`](https://github.com/mvanhorn/last30days-skill/blob/HEAD/skills/last30days/scripts/watchlist.py)、[`scripts/reddit_canary.py`](https://github.com/mvanhorn/last30days-skill/blob/HEAD/skills/last30days/scripts/reddit_canary.py) 及 `.github/workflows/reddit-canary.yml`）。

### 3.1 实际检索通道与依赖矩阵

`last30days`（`v4.10.0`）的 Python 引擎本身零第三方 pip 运行时依赖（[`pyproject.toml`](https://github.com/mvanhorn/last30days-skill/blob/HEAD/pyproject.toml) `dependencies = []`，要求 `Python >= 3.12`），但跨平台能力依赖外部二进制与密钥，全部通道在源码中的真实实现如下：

| 检索通道 | 源码实现通道 | 所需 API Key / 环境变量 / 二进制 | 云端无头（GitHub Actions / VPS）可用性评估 |
|---|---|---|---|
| **Hacker News** | `lib/hackernews.py`：Algolia HN API（`hn.algolia.com/api/v1`）+ Firebase Item API | 无（纯 Python stdlib HTTP） | **极高**：完全免费无密钥，适合云端 |
| **Polymarket** | `lib/polymarket.py`：Gamma API（`gamma-api.polymarket.com`） | 无（并发 2 线程 + 429 重试） | **高**：免费只读 API，但突发并发易 429 |
| **GitHub** | `lib/github.py`：`api.github.com/search/issues` 等 REST API | 可选 `GITHUB_TOKEN`（推荐配置以防 60 req/hr 匿名限流） | **极高** |
| **Reddit** | **重要事实**（`lib/reddit_public.py`）：Reddit 匿名 `.json` 已自 ~2026-05-28 起全量返回 `403`；现无密钥路径（`lib/reddit_keyless.py`）改为多层组合：**Brave Search HTML / DuckDuckGo HTML / Startpage HTML**（`lib/web_search_keyless.py`）+ **Reddit `/svc/shreddit/` 搜索片段** + **Arctic Shift 存档 API**（`arctic-shift.photon-reddit.com`）；付费回填走 ScrapeCreators | 无密钥默认启用（`LAST30DAYS_REDDIT_KEYLESS_RATE=1` req/s 限速）；付费可用 `SCRAPECREATORS_API_KEY`（10,000 次免费调用后按量计费）或历史 `OPENAI_API_KEY` | **中低（易受数据中心 IP 挑战）**：[`reddit_canary.py`](https://github.com/mvanhorn/last30days-skill/blob/HEAD/skills/last30days/scripts/reddit_canary.py) 注释明确记载：*“GitHub runners are datacenter IPs and get challenged more often than users do”*（Brave/DDG/Startpage 返回 202/429 验证码，Arctic Shift 返回 422）。云端稳定建议配 `SCRAPECREATORS_API_KEY` |
| **X / Twitter** | 优先级链（`lib/backends.py`、`CONFIGURATION.md`）：`bird`（内置 Node.js GraphQL 客户端 `vendor/bird-search`）→ `xai`（`api.x.ai/v1/responses` `x_search`）→ `xurl` → `xquik`（`xquik.com/api/v1`）；另有可选 `xapi`（`api.x.com` 官方 v2 API，需 `LAST30DAYS_X_BACKEND=xapi`）及 `grok` CLI | 免费通道依赖 Node.js + 浏览器 Cookie（`FROM_BROWSER`）或环境变量 `AUTH_TOKEN` + `CT0`；付费通道需 `XAI_API_KEY`、`XQUIK_API_KEY` 或 `X_BEARER_TOKEN`（官方 API 默认仅近 ~7 天，除非项目有 Full-Archive 权限） | **无密钥不可用**：`CONFIGURATION.md` 明确指出云端/CI/无头环境无法提供浏览器 Cookie 且抓取有封号风险，**必须使用 `XQUIK_API_KEY`、`XAI_API_KEY` 或 `X_BEARER_TOKEN`** |
| **YouTube & Podcasts** | `lib/youtube_yt.py`：`yt-dlp` CLI 搜索与 `.vtt` 字幕下载（默认 `player_client=android`）；低于 3 条或超时回退 ScrapeCreators | 系统安装 `yt-dlp`（可选 `curl_cffi`）；代理 `YOUTUBE_PROXY` 或 `LAST30DAYS_YOUTUBE_SSH_HOST`；可选 `SCRAPECREATORS_API_KEY` | **中（易受 IP 风控）**：数据中心 IP 跑 `yt-dlp` 易触发 YouTube bot 检查与 429；源码专门提供了 `LAST30DAYS_YOUTUBE_SSH_HOST`（转发到家用 Mac mini）或代理与 ScrapeCreators 兜底 |
| **TikTok / Instagram / Threads / Pinterest / LinkedIn / Meta Ads / Telegram** | TikTok/IG 优先 ScrapeCreators，无 key 时退化为 Web 搜索 + `yt-dlp`（IG 召回极低且无评论）；Threads/Pinterest/LinkedIn/Meta Ads/Telegram 均依赖第三方付费 API | `SCRAPECREATORS_API_KEY`（或 LinkedIn/Amazon 可用 `DEEPLINE_API_KEY`、`TREG_API_KEY`、`BRIGHTDATA_API_KEY`） | **强依赖付费 Key**；仅靠无密钥方案召回薄弱 |
| **Digg / arXiv / Techmeme / News RSS / Yahoo Finance** | 外部 CLI：`digg-pp-cli`、`arxiv-pp-cli`、`techmeme-pp-cli`、`news-rss-pp-cli`、`yahoo-finance-pp-cli` | 需运行 `npx -y @mvanhorn/printing-press-library@0.1.27 install <tool> --cli-only` 安装到 `$HOME/.local/bin`（需 Node.js） | **中高**：只要镜像/Action 安装了 Node 与对应 CLI 且未在数据中心被 Yahoo 限流即可无密钥运行 |
| **Juejin / V2EX / dev.to / DripStack / StockTwits / Patents / Jobs** | 公开 Web API / ATS 招聘页 / USPTO `ppubs.uspto.gov` | 无密钥，需通过 `INCLUDE_SOURCES` 或 `--search` 开启（dev.to/V2EX/Juejin/DripStack 默认关闭） | **高**（仅 V2EX `120 req/hr`、StockTwits `~200 req/hr` 有 IP 限流） |
| **Web Search & 规划/重排模型** | 规划/重排优先 `GOOGLE_API_KEY`/`GEMINI_API_KEY` → `OPENAI_API_KEY` → `XAI_API_KEY` → `OPENROUTER_API_KEY` → 本地确定性打分；Web 搜索优先 `BRAVE_API_KEY` → `EXA_API_KEY` → `SERPER_API_KEY` → `PARALLEL_API_KEY` → 无密钥 HTML 搜索（DDG/Startpage/SearXNG） | 无头定时脚本需配置 `LAST30DAYS_ALLOW_ENGINE_PLAN=1`（防止在 Agent 环境变量下因缺少 `--plan` 直接 exit 2）及 `LAST30DAYS_SCHEDULED_RUN=1` | **高（建议至少配 `BRAVE_API_KEY` + 一个 LLM Key）**：无密钥 Web Floor 在 GitHub Actions 上易遭 DDG/Startpage 质询 |
| **小红书 (XHS) / Trustpilot** | 依赖本地已登录浏览器服务（`localhost:18060`）或 Chrome 会话 | 无头云端需设置 `LAST30DAYS_TRUSTPILOT_NO_BROWSER=1` 并跳过 XHS | **云端不可用** |

### 3.2 云端无头定时运行实测机制与风险边界

1. **原生面向无头/定时任务的能力已内建**：
   - `scripts/last30days.py --discover "<domain>" --emit=json`：支持单次非交互发现趋势主题（不依赖 Claude/Codex 宿主模型的三步交互协议）。
   - `scripts/watchlist.py` + `--store`：基于本地 SQLite（`research.db`，含 `source_url` 唯一索引去重），提供 `budget` 每日美元上限保护及公网 HTTPS Webhook 推送（如 Slack）。
   - `LAST30DAYS_STRICT_EXIT=1`：当任何数据源发生 `rate-limited`、`auth-failed`、`payment-required`、`timeout` 时以退出码 `3` 告警，适合 CI/Cron 监控。
   - 原生可选 Rust 计算核心 `last30days-core`（无 Rust 时可 `LAST30DAYS_ENGINE=python` 降级纯 Python）。
2. **在 GitHub Actions vs. VPS 上运行的关键约束**：
   - **GitHub Actions（无状态公共 Runner）**：
     - **优势**：零运维成本、定时调度简单。
     - **三大缺陷**：(1) **数据中心 IP 封锁严重**（Brave/DDG/Startpage、Reddit Shreddit、YouTube `yt-dlp` 均高频触发验证码或 403/429，见 [`reddit-canary.yml`](https://github.com/mvanhorn/last30days-skill/blob/HEAD/.github/workflows/reddit-canary.yml)）；(2) **无持久化磁盘**，SQLite `research.db` 与健康状态缓存（`reddit_health` 的 6 小时 403 熔断）必须通过 Actions Cache 或 Git 提交持久化；(3) **无 X/Reddit 浏览器 Cookie**，必须额外付费配置 `XAI_API_KEY` / `XQUIK_API_KEY` / `X_BEARER_TOKEN`、`SCRAPECREATORS_API_KEY` 与 `BRAVE_API_KEY`。
   - **独立 VPS（或带住宅出口代理的容器）**：
     - 持久化 SQLite（`research.db` / `library.db`）和 `*-pp-cli`、Node.js、`yt-dlp` 开箱即用；配合住宅/非数据中心代理（`YOUTUBE_PROXY`、`HTTP_PROXY`）可显著降低免费通道的 202/429 率。
3. **`last30days` 适合与不适合的任务边界**：
   - **适合**：围绕**未知/新兴主题**做「社区热度发现（`--discover`）」与「跨平台多信号验证」（把 Reddit 评论数、X 互动、YouTube 转录、HN 点赞、Polymarket 赔率融合排序）；适合每周/每日跑少量高价值探索主题或发现新信号源候选。
   - **不适合**：
     1. **不适合追踪固定人物/团队博客的「每篇必达」增量更新**：它是按关键词做相关性搜索与互动度加权截断，**不会保证采集某个博主的每一篇新博文或每一个新视频**；
     2. **不适合直接采集网页设计/视觉实验站**：无截图、无视觉渲染、无 DOM 动效提取，也无法绕过 Awwwards / Public Domain Pictures / Texture Labs 的反爬；
     3. **不适合零密钥高并发定时扫描**：无密钥下依赖搜索引擎 HTML 与匿名端口，在云端数据中心 IP 上稳定性不足。

---

## 四、对照 `zarazhangrui/follow-builders` 的一手动态抓取模式

核查 [`zarazhangrui/follow-builders`](https://github.com/zarazhangrui/follow-builders) 源码（[`.github/workflows/generate-feed.yml`](https://github.com/zarazhangrui/follow-builders/blob/HEAD/.github/workflows/generate-feed.yml)、[`scripts/generate-feed.js`](https://github.com/zarazhangrui/follow-builders/blob/HEAD/scripts/generate-feed.js)、[`config/default-sources.json`](https://github.com/zarazhangrui/follow-builders/blob/HEAD/config/default-sources.json)、[`scripts/prepare-digest.js`](https://github.com/zarazhangrui/follow-builders/blob/HEAD/scripts/prepare-digest.js)）：

1. **架构核心：「中心化 CI 定时预采集 + JSON 状态去重 + 消费端零密钥读取」**：
   - 每日 UTC `06:17` 由 GitHub Actions（`ubuntu-latest`）运行 `node generate-feed.js`，生成 `feed-x.json`、`feed-podcasts.json`、`feed-blogs.json` 并连同 `state-feed.json`（保留 7 天内已见 `tweet.id`、`episode.guid`、`article.url`）提交回仓库。
2. **对不同信源类型的真实采集策略**：
   - **X / Twitter（26 人）**：放弃网页爬取，直接调用 **X Official API v2**（`/2/users/by` 批量 5 人查 ID + `/2/users/:id/tweets?exclude=retweets,replies` 拉取 24 小时内最多 3 条，`X_BEARER_TOKEN` 鉴权，遇到 `429` 熔断跳过剩余账号）。
   - **播客与 YouTube（6 档）**：优先拉取 **Podcast RSS XML**（带 Chrome `User-Agent` 绕过 Substack 等云端 IP 403），用 `POD2TXT_API_KEY` 异步轮询转写全文，再通过 YouTube Atom（`/feeds/videos.xml`）或 `/videos` 页内嵌 `ytInitialData` 正则回配精确视频链接。
   - **官方博客（2 个）**：对无 RSS 站点（`anthropic.com/engineering`、`claude.com/blog`）手写轻量 HTML 解析器（优先 `__NEXT_DATA__` / JSON-LD，回退正则抽链接与正文），回看 72 小时最多 3 篇。
3. **可复用经验与直接风险**：
   - **可直接复用**：「确定性抓取与去重（GitHub Actions / Cron）与大模型总结解耦」「RSS 加 Chrome UA 绕过云端 403」「YouTube Atom 优先 + 页面 `ytInitialData` 兜底」「轻量 `state` 键值去重」。
   - **暴露的脆弱点**：`generate-feed.js`（第 700 行）假设 Anthropic 文章 URL 形如 `/engineering/<slug>`，但本次实测发现 `anthropic.com/engineering` 现已全面改为 `/research/<slug>`——这直接证明**无 RSS 的 HTML 正则解析器会随目标站改版静默失效**，且 X Official API v2 需持续付费密钥（`X_BEARER_TOKEN`）。

---

## 五、事实边界划分：三类数据源的工程定位

为下游采集规则（Issue #6）与运行环境/成本预算（Issue #10）划定不可混淆的三条边界：

| 维度 | 1. 每日增量动态源（`follow-builders` 范式） | 2. 静态设计参考 / 素材库（母题层） | 3. `last30days` 探索引擎 |
|---|---|---|---|
| **核心目的** | **不遗漏**：追踪已选定人物/团队/画廊的每日新增发布 | **沉淀母题与视觉标准**：提供排版、动效、材质、WebGPU 交互参照 | **发现未知与热度排序**：跨社区挖掘近 30 天讨论升温的新话题、工具与候选信源 |
| **适用本库条目** | • **原生 RSS/Atom（低成本稳态）**：OpenAI 工程 RSS、Siteinspire RSS、Karpathy BearBlog Feed（带 UA）、Andrew Ng Letters RSS（`charonhub.deeplearning.ai/tag/letters/rss/`）、Marina 播客 RSS、3 个 YouTube Atom、2 个 GitHub Atom/API<br>• **SSR HTML（易碎，需守护）**：Anthropic Engineering<br>• **需 API/代理才可稳定采集**：4 个 X/Twitter 账号 | • **灵感画廊（高反爬/SPA）**：Awwwards（403）、Recent（纯 CSR SPA）<br>• **动效库（4 个）**：60fps、Subframe Motion、useAnimations、定稿（可按周/月通过 `sitemap.xml`/`icons.json` 巡检）<br>• **素材库（2 个）**：Texture Labs、Public Domain Pictures<br>• **样板站（4 个）**：Little Plains、incredibles、Topology、FIELD<br>• **低频/非动态主页（4 个）**：Matt Pocock 个人站、Karpathy 个人站、Andrew Ng 主页、Andrew Ng LinkedIn（登录墙）、Marina IG（JS 壳） | 不绑定固定 URL 清单；面向 `AI engineering`、`WebGPU`、`shader / motion` 等开放领域做主题/发现式检索（输出可用于补充新的 Radar 候选入口） |
| **抓取频率** | 每日 1 次（或每 6–12 小时），仅拉增量并去重 | 录入时或按季度/人工触发视觉评审（其中 `定稿` 等组件库最多周级检查 `sitemap.xml`） | 按需触发，或每周 1–2 次定时 `--discover` 探索槽扫描 |
| **云端无头成本与瓶颈** | **极低（接近 $0）**：RSS/Atom/GitHub 无需付费 Key；仅 X 账号全量拉取需要 `X_BEARER_TOKEN`（或 XAI/Xquik）及 YouTube 字幕需要转写接口 | 仅需支持 Playwright/Chromium 截图预览（Awwwards/Public Domain/Texture Labs 存在强 WAF，不建议自动化硬撞） | 无密钥仅 HN/Polymarket/GitHub/arXiv/Techmeme 稳定；**若要在云端获得可用的 Reddit + X + Web 覆盖，需配置 `BRAVE_API_KEY` + `SCRAPECREATORS_API_KEY` + `XAI_API_KEY`/`XQUIK_API_KEY`** |
| **绝对不可混用之处** | 不可用 `last30days` 替代 RSS/Atom 追踪固定作者，否则会漏文章 | 不可把动效/素材/样板站塞入每日资讯去重池，否则每日无新条目或产出噪音 | 不可期望 `last30days` 在 GitHub Actions 无任何 API Key 下稳定抓取 Reddit/X/YouTube |
