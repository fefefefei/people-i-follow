# 无头浏览器渲染自检与多模态视觉评审在云端管线中的工程边界调研

> **对应 Wayfinder 调研票**：[fefefefei/radar#4](https://github.com/fefefefei/radar/issues/4)  
> **调研方法**：全部结论均核查自 Playwright 源码与官方文档、Chromium / Khronos / W3C / MDN 规范、Deque `axe-core` 源码与覆盖率报告、GitHub Actions 官方文档以及 Anthropic / Google Gemini / OpenAI 官方技术文档与定价页面（截至 2026 年 12 月）。

---

## 核心结论

1. **GitHub Actions 标准 `ubuntu-latest`（公开仓 4 vCPU / 16 GB RAM，私有仓 2 vCPU / 8 GB RAM，无 GPU）完全可跑通 Playwright + Chromium + 软件渲染 WebGL2 + 多视口截图 + DOM/a11y 断言**；轻量 Linux VPS（1–2 vCPU / 2–4 GB RAM）在运行重度 WebGL2 着色器与长页面光栅化时易触发 CPU 满载、渲染超时与 OOM，需显式限制并发（`workers: 1`）并调大 `/dev/shm` 或保留 `--disable-dev-shm-usage`。
2. **闭环必须采用「确定性程序门控前置 + 独立 VLM 评审 + 每轮版本留存」**：DOM 溢出、死链、字体失败、`console`/`pageerror`、纯色对比度等**可计算缺陷**由 Playwright + `@axe-core/playwright` 零幻觉拦截；视觉层级、元素美学遮挡、WebGL2 画面与文字可读性（尤其渐变/Canvas 之上，且 `axe-core` 对此类场景仅报 `incomplete`）交由**与生成器隔离的 Critic VLM** 评审。
3. **成本瓶颈不在截图而在代码修订输出**：采用「固定步脚本渲染断言 + 4 张关键帧/视口截图提交 Critic VLM」模式，单期 2–4 轮总耗时约 **2–6 分钟**，API Token 成本约 **\$0.27–\$1.44/期**（对应月均 30 期约 **\$12–\$33/月**，视生成/评审模型档位而定），其中截图输入仅占单轮成本的 ~5%–20%；若改用 Anthropic 实测的「全自主交互式 Playwright MCP QA 代理」架构，单期 QA 耗时将上升至数十分钟、成本升至数美元至上百美元量级。
4. **对主地图的重大提醒（未颠覆假设，但存在必须规避的坑）**：Playwright 默认 `animations: 'disabled'` **跳过** `ScrollTimeline` 滚动驱动动画且**无法控制** `requestAnimationFrame`（WebGL2/Three.js 主循环）；WebGL2 默认 `preserveDrawingBuffer: false` 会导致异步截图捕获空白画布；多轮修订质量呈**非单调波动**（中间轮可能优于末轮），管线必须保留每轮快照支持回退/择优。

---

## 一、Playwright / Chromium 在 GitHub Actions 与轻量 Linux VPS 下的渲染与自检边界

### 1.1 浏览器形态与 Linux 容器运行时坑点

- **Headless Shell 与 New Headless 的行为差异**：Playwright 默认在无头模式下启动精简构建的 `chromium-headless-shell`，而指定 `channel: 'chromium'`（或 `chrome`/`msedge`）则启用完整版浏览器的 New Headless（`--headless=new`）。Playwright 官方文档指出，New Headless 是完整浏览器内核，渲染与真实用户更一致，适合高精度端到端测试；自 Playwright v1.49 起，官方明确提示切换后 **截图像素输出会发生变化、平均耗时略慢，且 GPU/WebGL 可用性与性能表现存在差异**（来源：[Playwright Browsers 文档](https://playwright.dev/docs/browsers)、[Playwright Issue #33566](https://github.com/microsoft/playwright/issues/33566)）。
- **`/dev/shm` 共享内存不足崩溃**：Linux 容器默认 `/dev/shm` 上限仅为 64 MB，Chromium IPC 重度依赖共享内存，复杂页面或高分辨率截图极易崩溃。源码核查表明，Playwright 默认启动参数已自动注入 `--disable-dev-shm-usage`（将共享内存回退至临时磁盘），若在 GitHub Actions 中使用官方容器 `mcr.microsoft.com/playwright`，也可通过 `--shm-size=1gb` 扩容以减少磁盘 I/O 损耗（来源：[Playwright `chromiumSwitches.ts` L80](https://raw.githubusercontent.com/microsoft/playwright/main/packages/playwright-core/src/server/chromium/chromiumSwitches.ts)、[Playwright CI 文档](https://playwright.dev/docs/ci)）。
- **沙箱与单进程并发限制**：Docker / unprivileged 容器（如 GitHub 单核容器 runner `ubuntu-slim`）禁止内核级用户命名空间或挂载操作时，需处理 Chromium 沙箱报错（`chromiumSandbox: false` 或配置内核权限）；CI 下官方建议设置 `workers: 1` 避免多实例争抢 CPU/内存引发渲染超时（来源：[Playwright `chromium.ts` L200-211](https://raw.githubusercontent.com/microsoft/playwright/main/packages/playwright-core/src/server/chromium/chromium.ts)、[Playwright CI 文档](https://playwright.dev/docs/ci)）。

### 1.2 多视口截图（桌面 + 移动）与 `fullPage` / `animations: 'disabled'` 机制

Playwright 底层通过 Chrome DevTools Protocol (CDP) `Page.captureScreenshot`（并在超出视口时传 `captureBeyondViewport: true`）完成截屏，并非滚动拼接（来源：[Playwright `crPage.ts` L301-328](https://raw.githubusercontent.com/microsoft/playwright/main/packages/playwright-core/src/server/chromium/crPage.ts)）。实测与源码级已知坑点如下：

| 机制 / 参数 | 官方源码真实行为 | 已知坑点与工程对策 | 一手来源 |
| :--- | :--- | :--- | :--- |
| **`animations` 默认值** | `page.screenshot()` 默认 `animations: 'allow'`；仅 `expect(page).toHaveScreenshot()` 默认 `'disabled'`。 | 调试或评审静态版式调用 `page.screenshot()` 时，若不显式传 `animations: 'disabled'`，入场动画/过渡会停在随机中间帧。 | [Playwright `params.md`](https://raw.githubusercontent.com/microsoft/playwright/main/docs/src/api/params.md) |
| **`animations: 'disabled'` 内部实现** | 遍历 `document` 及所有 Shadow DOM 内的 `root.getAnimations()`：有限时长动画调用 `animation.finish()`（跳至结束态）；无限循环动画调用 `animation.cancel()`（重置到初始态并在截图后 `play()` 恢复）。 | 1. **显式跳过 `ScrollTimeline`**：源码 `if (animation.timeline instanceof ScrollTimeline) continue;` 表明 CSS 滚动驱动动画不会被冻结。<br>2. **完全不管 JS 动画**：`requestAnimationFrame`、Three.js、GSAP 驱动的渲染循环不在 `getAnimations()` 内，无法被停帧。 | [Playwright `screenshotter.ts` L111-160](https://raw.githubusercontent.com/microsoft/playwright/main/packages/playwright-core/src/server/screenshotter.ts) |
| **`scale` 与移动端 DPI** | `page.screenshot()` 默认 `scale: 'device'`；而移动端预设（如 `iPhone 13`）带 `deviceScaleFactor: 3`。 | 若不显式指定 `scale: 'css'`，390×844 的移动端截图会输出 1170×2532 像素图，直接让多模态视觉 Token 暴增至 4×–9× 且不提升版式评审收益。 | [Playwright `params.md`](https://raw.githubusercontent.com/microsoft/playwright/main/docs/src/api/params.md)、[Playwright Emulation 文档](https://playwright.dev/docs/emulation) |
| **`fullPage: true` 与粘性/视口单位** | 通过扩大 CDP 虚拟捕获面（`captureBeyondViewport: true`）一次渲染整页高度。 | 1. `position: fixed` / `sticky` 导航条与浮层会停留在捕获瞬间的相对位置，容易挡住正文或出现在长图中间；需通过 `page.screenshot({ style })` 在截图瞬间注入样式降级或隐藏浮层。<br>2. 依赖 `height: 100vh` 的首屏区块不会随整页扩展，可能出现底部大片留白。<br>3. Chromium Bug：`captureBeyondViewport` 会重置触摸模拟（`hasTouch`），Playwright 已在 `crPage.ts` 内自动重设 `Emulation.setTouchEmulationEnabled`，但自定义移动端上下文仍建议桌面与移动分独立 `BrowserContext` 渲染。 | [Playwright `crPage.ts` L322-327](https://raw.githubusercontent.com/microsoft/playwright/main/packages/playwright-core/src/server/chromium/crPage.ts)、[Playwright `params.md`](https://raw.githubusercontent.com/microsoft/playwright/main/docs/src/api/params.md) |

### 1.3 Console / PageError / 死链捕获

Playwright 提供页面级事件监听，但存在**关键的语义分工盲区**（来源：[Playwright Page API (`class-page.md`)](https://raw.githubusercontent.com/microsoft/playwright/main/docs/src/api/class-page.md)）：

- **`page.on('console', msg)`**：捕获 `console.error` / `console.warn` 等调用（注：WebGL 着色器编译告警、SwiftShader 警告、CORS 阻止策略日志常通过浏览器控制台输出，须按 `msg.type() === 'error'` 拦截并做白名单过滤）。
- **`page.on('pageerror', err)`**：捕获未处理的 JS 运行时异常（Uncaught Exception / 未捕获 Promise 拒绝需辅以页面内 `unhandledrejection` 钩子）。
- **`page.on('requestfailed', req)` 与 `page.on('response', res)` 的核心差异**：Playwright 官方文档明确注明，**`requestfailed` 仅在客户端完全无法获取 HTTP 响应时触发（如 DNS 失败、超时、`net::ERR_FAILED` / 被拦截）；服务器返回的 HTTP 404、500、503 仍视为完整 HTTP 响应，会触发 `response` 和 `requestfinished` 而不会触发 `requestfailed`**。因此死链与坏资源检查必须同时监听 `requestfailed` 与 `response.status() >= 400`。

### 1.4 布局溢出、字体加载核验与 WCAG 对比度 / `@axe-core/playwright` 检查

- **水平/垂直溢出检测**：常用 `document.documentElement.scrollWidth > document.documentElement.clientWidth`（或 `window.innerWidth`）判断全局横向滚动条溢出（来源：[MDN `Element.scrollWidth`](https://developer.mozilla.org/en-US/docs/Web/API/Element/scrollWidth)）。已知局限：
  1. 若生成样式中设置了 `body { overflow-x: hidden; }` 或卡片设置了 `overflow: hidden`，`scrollWidth` 的全局检查会被掩盖，内容被静默裁切而无法通过根元素溢出检出；必须遍历关键文本容器与卡片做单元素 `el.scrollWidth > el.clientWidth + 1`（容忍亚像素舍入）及 `getBoundingClientRect()` 越界/兄弟节点重叠检测。
  2. `100vw` 在存在经典滚动条的桌面环境下会超出 `clientWidth` 导致误报溢出。
- **字体加载核验**：
  - 源码核查显示，Playwright 的 `Screenshotter._preparePageForScreenshot` 默认在截图前已自动执行 `document.fonts.ready` 等待（除非设置 `PW_TEST_SCREENSHOT_NO_FONTS_READY`）（来源：[Playwright `screenshotter.ts` L262-266](https://raw.githubusercontent.com/microsoft/playwright/main/packages/playwright-core/src/server/screenshotter.ts)）。
  - **已知陷阱**：依据 CSS Font Loading 规范与 MDN，`document.fonts.ready` 仅在「当前布局已引用的字体加载并排版完成」时 resolve（来源：[MDN `FontFaceSet.ready`](https://developer.mozilla.org/en-US/docs/Web/API/FontFaceSet/ready)、[W3C CSS Font Loading](https://www.w3.org/TR/css-font-loading-3/)）。若字体文件 404/CORS 失败（`FontFace.status === 'error'`）或某字重仅在滚动/交互后才首次被用到（`status === 'unloaded'`），`document.fonts.ready` 依然会正常 resolve 并回退到系统默认字体而不报错！因此**必须额外遍历 `Array.from(document.fonts)` 核验是否存在 `status === 'error'` 或关键排版字体未达到 `'loaded'`**（来源：[MDN `FontFace.status`](https://developer.mozilla.org/en-US/docs/Web/API/FontFace/status)）。
- **WCAG 对比度与 `@axe-core/playwright` 边界**：
  - Playwright 官方推荐使用 `@axe-core/playwright` 配合 `.withTags(['wcag2a', 'wcag2aa', 'wcag21a', 'wcag21aa'])` 运行无障碍扫描，同时官方明确免责声明：自动化检查仅能覆盖部分规则，大量无障碍问题仍需人工/视觉核查（来源：[Playwright Accessibility Testing 文档](https://playwright.dev/docs/accessibility-testing)）。
  - **源码级关键盲区**：直接查看 `axe-core` `color-contrast` 源码可知，`axe-core` 遵循「零误报（no false positives）」原则——当遇到背景图（`bgImage`）、CSS 渐变（`bgGradient`）、内含图片/媒体节点（`imgNode`）、元素重叠（`bgOverlap`）、伪元素遮罩（`pseudoContent`）、复杂阴影（`complexTextShadows`）或半透明前景（`fgAlpha`）以及 WebGL/Canvas 背景时，会返回 `undefined`，将节点归入 **`incomplete`（Needs Review）而非 `violations`**（来源：[axe-core `color-contrast-evaluate.js`](https://raw.githubusercontent.com/dequelabs/axe-core/develop/lib/checks/color/color-contrast-evaluate.js)、[axe-core `color-contrast.json`](https://raw.githubusercontent.com/dequelabs/axe-core/develop/lib/checks/color/color-contrast.json)、[axe-core `get-background-color.js`](https://raw.githubusercontent.com/dequelabs/axe-core/develop/lib/commons/color/get-background-color.js)）。实验期刊大量使用叠加在渐变、WebGL 着色器画布上的排版文字，**若只断言 `violations === []` 而忽略 `incomplete` 与视觉检查，将漏掉最致命的文字不可读缺陷**。

### 1.5 软件渲染 WebGL2（SwiftShader）与滚动/动效时序采样坑点

- **Chromium 移除无提示 SwiftShader 自动回退（Issue 40277080）**：出于 GPU 进程 JIT 代码安全风险与软件降级体验问题，Chromium 已弃用并移除在无物理 GPU 环境下自动回退到 SwiftShader 渲染 WebGL 的默认行为——未显式授权时，`canvas.getContext('webgl2')` 会直接返回 `null` 并导致白屏。开发者测试/CI 场景必须显式传入 `--enable-unsafe-swiftshader`（来源：[Chromium SwiftShader 官方文档](https://chromium.googlesource.com/chromium/src/+/main/docs/gpu/swiftshader.md)、[Chromium Issue 40277080](https://issues.chromium.org/issues/40277080)）。
- **Playwright 默认参数状态与全栈 GPU 开关**：源码核查表明，Playwright 当前在 `chromiumSwitches.ts` L107 **已默认注入 `--enable-unsafe-swiftshader`**；若需在无 GPU 的 Linux CI/VPS 上以 SwANGLE（ANGLE + SwiftShader Vulkan）强制启用完整软件 OpenGL ES 路径或 WebGL 回退，Chromium 官方开关为 `--use-gl=angle --use-angle=swiftshader --enable-unsafe-swiftshader`（注意：若刊物脚本在 `getContext('webgl2', { failIfMajorPerformanceCaveat: true })` 中开启了性能警告失败开关，SwiftShader 作为软件实现会被浏览器拒绝创建上下文！来源：[Playwright `chromiumSwitches.ts` L107](https://raw.githubusercontent.com/microsoft/playwright/main/packages/playwright-core/src/server/chromium/chromiumSwitches.ts)、[MDN `HTMLCanvasElement.getContext()`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLCanvasElement/getContext)）。
- **WebGL2 `preserveDrawingBuffer` 截图空白坑点**：WebGL 规范规定上下文默认属性为 `preserveDrawingBuffer: false`，即每一帧合成（compositing）到页面后，绘制缓冲区（drawing buffer）会被浏览器清空或回收。若 Playwright 截屏在 `requestAnimationFrame` 渲染回调间隙且未重绘时触发，或脚本通过 `toDataURL()` 采样画布，可能抓到全透明/纯黑画布。工程对策：要么在自检页面初始化时注入 hook 覆写 `getContext` 强制 `{ preserveDrawingBuffer: true }`（仅用于 QA 采样），要么在连续 `requestAnimationFrame` 两帧后再截图并做非纯色像素采样校验（来源：[Khronos WebGL 规范](https://registry.khronos.org/webgl/specs/latest/1.0/)、[MDN `getContext()`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLCanvasElement/getContext)、[OpenAI Frontend Prompt 规范](https://developers.openai.com/api/docs/guides/frontend-prompt.md)）。
- **SwiftShader CPU 性能瓶颈**：在无 GPU 的 2–4 vCPU 环境下，SwiftShader 靠 CPU 进行片元着色器光栅化，全屏高分片元着色器（如光线步进 raymarching、多通道后处理）帧率可能跌至 **1–5 FPS**（单帧耗时 200ms–1000ms+），极易阻塞主线程导致 Playwright 超时或动效采样失真。CI 采样时应限制设备像素比 `deviceScaleFactor: 1`、适度控制 WebGL 画布分辨率，并在截图前显式等待至少 2–3 个 `requestAnimationFrame` 完成首帧光栅化。
- **滚动与动效时序采样坑点**：
  1. `animations: 'disabled'` 不控制 `ScrollTimeline` 和 `requestAnimationFrame`。
  2. 依赖 `IntersectionObserver` 的滚动渐显区块（scroll-reveal）在未实际滚动时处于 `opacity: 0` 隐藏态；即使传了 `fullPage: true`，Playwright 扩充视口截全图也不会触发依赖视口滚动事件的 JS 回调。因此必须编写**分步滚动采样脚本**（`window.scrollTo` 到达各段落锚点 → 等待 `requestAnimationFrame` 与 CSS 过渡完成 → 截取视口帧，并结合 `animations: 'allow'` 采样动态中间帧）。
  3. **`page.clock` 的能力边界**：Playwright `page.clock.install()` 覆盖 `Date`、`Temporal.Now`、`setTimeout`、`setInterval`、`requestAnimationFrame`、`requestIdleCallback` 和 `performance`，可实现时间确定性快进（`fastForward` / `runFor`）来截取 JS 驱动动效的第 $t$ 秒关键帧，但必须在页面导航前安装，且**不能控制 CSS `animation`/`transition` 时钟或 WebGL GPU 驱动计时**（来源：[Playwright Clock 文档](https://playwright.dev/docs/clock)）。

---

## 二、VLM 参与 `Generate → Render → Critique → Revise` 多轮闭环的工程边界

### 2.1 程序化 DOM/样式断言 vs. 多模态视觉大模型评审的职责切分

结合 Anthropic *Building effective agents*（Evaluator-Optimizer 模式）、Anthropic *Harness design for long-running application development*（2026-03）及 Deque 自动化覆盖率研究，云端质量门控不应将所有检查都交给 VLM，而必须建立**「确定性前置硬门控 + 独立 VLM 软评审」**两级漏斗：

| 检验维度 | 归属层级 | 判定依据与一手出处 |
| :--- | :--- | :--- |
| JS 异常 / `console.error` / 死链（`requestfailed` + HTTP ≥ 400） | **程序化硬门控** | 二进制可验证事实；有异常直接拦截回炉，零 VLM 幻觉。([Playwright Page API](https://raw.githubusercontent.com/microsoft/playwright/main/docs/src/api/class-page.md)) |
| 字体加载状态（`document.fonts` `error`/`unloaded`） | **程序化硬门控** | VLM 无法可靠分辨相似无衬线替身字体与目标字体；API 可精确读取每条 `FontFace.status`。([MDN `FontFace.status`](https://developer.mozilla.org/en-US/docs/Web/API/FontFace/status)) |
| 全局/局部横向溢出、元素几何遮挡与 `0×0` 塌陷 | **程序化硬门控** | 精确像素边界 (`scrollWidth > clientWidth`、`getBoundingClientRect()`) 属于 VLM 空间定位弱项，DOM 计算 100% 精准。([OpenAI Vision 限制](https://developers.openai.com/api/docs/guides/images-vision.md)) |
| WebGL2 上下文存活与画布非空白检测 | **程序化硬门控** | 检测 `getContext('webgl2') !== null` 及像素方差/采样非纯黑透明，避免渲染器未启动。([OpenAI Frontend Prompt](https://developers.openai.com/api/docs/guides/frontend-prompt.md)) |
| 静态纯色背景 WCAG 对比度、缺失语义标签 / ARIA | **程序化硬门控** | `axe-core` 可稳定覆盖全部已发现无障碍问题按数量计的 **57.38%**（覆盖 16/50 项 WCAG 2.1 AA 成功准则），零误报拦截纯色对比度与结构错误。([Deque Coverage Report](https://www.deque.com/automated-accessibility-coverage-report/)) |
| **复杂背景文字可读性（渐变 / 图像 / WebGL 之上）** | **程序化标疑 + VLM 视觉评审** | `axe-core` 对渐变、背景图、Canvas、伪元素叠加会返回 `incomplete`（Needs Review），必须把截图与 `incomplete` 节点列表一起交由 VLM 视觉核验。([axe-core `color-contrast.json`](https://raw.githubusercontent.com/dequelabs/axe-core/develop/lib/checks/color/color-contrast.json)) |
| **版式节奏、视觉层级、留白失衡、拼版美感与「AI 模板感」** | **独立 VLM 视觉评审** | 无固定公式；Anthropic 研究证实，将设计审美拆解为具象评分标准（Design quality / Originality / Craft / Functionality）并配校准样本，可显著推动 VLM Critic 发现并消除千篇一律的卡片堆砌与默认渐变风。([Anthropic Harness Design](https://www.anthropic.com/research/harness-design-long-running-apps)) |
| **图文越界遮挡感、移动端断点拥挤度、数据图/三维场景构图** | **独立 VLM 视觉评审** | 真实渲染像素可暴露代码层看似合理但视觉失调的构图（例如三维模型偏移视口边缘、长标题换行后撑破视觉重心）。([Anthropic Effective Harnesses](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents)) |

### 2.2 生成器与评审器分离原则（Anthropic 实证结论）

Anthropic 工程团队在 *Harness design for long-running application development* 中明确验证了以下工程规律（来源：[Anthropic Harness Design](https://www.anthropic.com/research/harness-design-long-running-apps)）：

1. **禁止自我评审（Self-Evaluation Bias）**：让同一个模型（同一上下文）评价自己生成的前端页面时，模型会系统性地自信夸赞产出平庸的界面；将 **Generator** 与 **Evaluator（Critic）** 解耦为独立上下文角色，并对 Critic 单独调优「怀疑主义（skeptical）」与 few-shot 评分锚点，是提升前端视觉质量的最关键杠杆。
2. **默认宽容漂移（Out-of-the-Box Leniency）**：未经校准的 Critic VLM 即使在日志中识别出了问题，也倾向于「自我说服问题不大」而放行。必须把严重缺陷定义为硬性一票否决项（如文字不可读、WebGL 空白、核心交互死链），并由代码层强制解析结构化评分。
3. **非单调改进与多轮上限**：实验显示，5–15 轮迭代中质量并非严格线性上升——**经常出现中间某轮优于最后一轮，且后期实现复杂度容易膨胀**。对每日自动生成的期刊而言，将闭环控制在 **2–4 轮** 并保留每轮 HTML/截图快照（按综合分选优或支持人工回滚），性价比和稳定性最佳。

### 2.3 视觉大模型（VLM）已知典型盲区（一手官方声明）

综合 Anthropic *Vision*、OpenAI *Images and vision* 与 Anthropic Harness 工程报告，VLM 在视觉 QA 中存在以下硬性盲区，**严禁仅靠 VLM 兜底**：

1. **精确空间坐标与微小像素错位（Spatial Reasoning）**：Anthropic 与 OpenAI 官方均明确标注模型空间定位与坐标输出仅为近似值，不擅长精确对齐（如 2px 边框错位、轻微基线不齐、精确像素距离判定）（来源：[Anthropic Vision 文档](https://platform.claude.com/docs/en/build-with-claude/vision)、[OpenAI Images and vision](https://developers.openai.com/api/docs/guides/images-vision.md)）。
2. **高密度小物体计数（Counting）**：两家官方文档均警告视觉模型在面对大量小元素时只能给出近似数量（如网格卡片总数、图表数据点个数核对不可信，须用 DOM `querySelectorAll` 计数）。
3. **细小文字与降采样失真（Small Text & Resizing）**：模型输入前会按长边/Patch 预算自动缩放（如 Claude 标准档限长边 1,568 px，高分档限 2,576 px；部分 OpenAI 模型高细节上限 2,048 px / 2,500 patches），极细小字号与超长整页图（`fullPage`）一旦整张塞入会被严重压糊。**工程对策：禁止将 4000px+ 高度的整页长图单张直接送审，必须分段切片（viewport-sized slices）或缩放到规范像素内**（来源：[Anthropic Vision 文档](https://platform.claude.com/docs/en/build-with-claude/vision)、[OpenAI Images and vision](https://developers.openai.com/api/docs/guides/images-vision.md)）。
4. **非拉丁文字识别退化（Non-English / CJK）**：OpenAI 官方文档明确指出处理非拉丁字母（如中文、日文、韩文）文本图像时准确率会下降，易漏看中文排版错别字或断行瑕疵（来源：[OpenAI Images and vision](https://developers.openai.com/api/docs/guides/images-vision.md)）。
5. **旋转文本与细微图表线型（Rotation & Visual Elements）**：OpenAI 指出旋转/倒置文本及虚线/点线/细微颜色差别的图表容易误读。
6. **单帧静态图的交互与动效盲区**：Anthropic 指出，静态截图无法感知连续动画卡顿、WebAudio 声音、悬停/点击状态与浏览器原生弹窗（`alert`/`confirm` 对话框对页面截图不可见）；多帧动画流畅度、交互响应须靠 Playwright 事件断言 + 关键帧序列或交互测试脚本补齐（来源：[Anthropic Effective Harnesses](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents)、[Anthropic Harness Design](https://www.anthropic.com/research/harness-design-long-running-apps)）。

---

## 三、单期 2–4 轮闭环的典型耗时、环境约束与官方计费量级

### 3.1 运行环境约束与基础设施成本对比

根据 GitHub Docs（2026 最新引用规范与计费文档）：

| 环境方案 | 硬件与运行时规格（一手出处） | 并发/时长/存储约束 | 费用量级 | 工程适用性评价 |
| :--- | :--- | :--- | :--- | :--- |
| **GitHub Actions 标准托管（公开仓）** | `ubuntu-latest`：**4 vCPU / 16 GB RAM / 14 GB SSD**（x64），无 GPU（[GitHub Runners Reference](https://docs.github.com/en/actions/concepts/runners/github-hosted-runners)、[Runners 规格表](https://docs.github.com/en/actions/reference/runners/github-hosted-runners)） | 单 Job 上限 **6 小时**；Free 计划最高 20 并发；`ubuntu-slim` 单核无特权容器上限 15 分钟且不适合重度构建。 | 标准托管 Runner 在公开仓库 **\$0（免费无限制）**（[GitHub Billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions)） | **性价比极高**：16 GB RAM 足以无压力运行完整 Chromium + SwiftShader，无需管理服务器运维。 |
| **GitHub Actions 标准托管（私有仓）** | `ubuntu-latest`：**2 vCPU / 8 GB RAM / 14 GB SSD**（x64），无 GPU | 单 Job 上限 6 小时；Artifact 免费额度 500 MB（Free）/ 1 GB（Pro）。 | Linux 2-core (`actions_linux`) **\$0.006/分钟**；Free 计划含 **\$12/月**额度（约合 2,000 分钟），Pro 含 **\$18/月**额度（[GitHub Billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions)） | 若每天跑 1 期、每期 CI 耗时 4 分钟，月消耗 120 分钟 = **\$0.72/月**，远低于 \$12 免费包含额度。 |
| **GitHub Larger Runners (GPU)** | 需 Team / Enterprise Cloud 计划才可开通 GPU Runner | 即使在公开仓也按分钟计费 | 企业级计费 | 对每日视觉期刊属于过度设计，SwiftShader CPU 软渲染静帧已够用。 |
| **轻量 Linux VPS（自托管）** | 典型入门机：1–2 vCPU / 2–4 GB RAM，无 GPU | 需自行维护 Playwright 系统依赖、`/dev/shm`、僵尸 Chromium 进程清理与定时队列 | 固定月租约 \$5–\$12/月 | **主要风险在 2 GB 内存 + 并发渲染 WebGL2 时易 OOM**；优势是可常驻后台并缓存浏览器与依赖，省去 CI 每次冷启动/拉镜像的 ~30–60 秒。 |

### 3.2 主流多模态大模型图像 Token 计算规则与 2026 官方单价

以下公式与价格均直接核查自三家 2026 年 12 月官方文档：

1. **Anthropic Claude**（[Claude Vision 文档](https://platform.claude.com/docs/en/build-with-claude/vision)、[Claude Pricing](https://platform.claude.com/docs/en/about-claude/pricing)）
   - **视觉 Token 公式**：按 28×28 px 分块，`tokens = ceil(width / 28) × ceil(height / 28)`。
   - **双分辨率档位**：**High-resolution**（Claude 4.7 及后续含 5.5 系列）：最长边上限 **2,576 px**、视觉 Token 上限 **4,784**；**Standard**（4.6 及更早模型）：最长边上限 **1,568 px**、视觉 Token 上限 **1,568**。
   - **典型视口截图耗时 Token（High-res）**：`1440×900` = **1,716 tokens**；`1440×2560` 分段长图 = **4,784 tokens**（不缩放达上限）；`390×844`（`scale: 'css'`）= **434 tokens**（若误用 `scale: 'device'` 3× 即 `1170×2532`，则飙升至 **3,822 tokens**）。
   - **官方标准单价（Per 1M tokens）**：`Claude Sonnet 5.5`（\$2.00 输入 / \$10.00 输出）、`Claude Opus 5.5`（\$4.00 输入 / \$20.00 输出）、`Claude Haiku 5.5`（\$0.10 输入 ≤100k / \$0.50 输出）。

2. **Google Gemini**（[Gemini Image Understanding](https://ai.google.dev/gemini-api/docs/image-understanding)、[Gemini API Pricing](https://ai.google.dev/gemini-api/docs/pricing)）
   - **视觉 Token 规则**：双边均 ≤ 384 px 固定 **258 tokens**；更大图像按 768×768 瓦片切分，每片 **258 tokens**（官方文档给出的近似切分算法：`crop_unit = floor(min(w,h)/1.5)`，瓦片数 `ceil(w/crop_unit) × ceil(h/crop_unit)`；Gemini 3+ 亦支持 `media_resolution` 参数控制单图最大 Token 预算）。
   - **典型视口近似 Token**：`1440×900`（6 瓦片）= **1,548 tokens**；`1440×2560`（6 瓦片）= **1,548 tokens**；注意 `390×844` 狭长竖图在该近似切分下会拆成 2×4 = 8 瓦片（**2,064 tokens**），实务中建议配 `media_resolution` 或将移动/桌面竖图拼版送审。
   - **官方标准单价（Per 1M tokens，含 thinking tokens 计入输出）**：`Gemini 4 Hydrogen`（\$1.50 输入 / \$7.50 输出）、`Gemini 4 Neon`（\$3.00 输入 / \$15.00 输出）、`Gemini 3.8 Flash`（2026-12-31 前促销 \$0.75 输入 / \$3.75 输出；2027-01-01 起 \$1.50 / \$7.50）、`Gemini 3.1 Pro Preview`（≤200k：\$2.00 / \$12.00）。

3. **OpenAI API**（[OpenAI Images & Vision](https://developers.openai.com/api/docs/guides/images-vision.md)、[OpenAI API Pricing](https://developers.openai.com/api/docs/pricing.md)）
   - **视觉 Token 规则**：新代模型（`gpt-6-*`、`gpt-5.6-*`、`gpt-5.5`、`gpt-5.4`）采用 32×32 px Patch + 缩放预算（`detail: high` 下 2048 px 限边、2,500 patches 预算，乘 **1.2×** 系数）；传统模型（`gpt-4o`/`gpt-4.1`）采用 85 base + 170/tile（512 px 瓦片）。
   - **典型视口 Token（Patch 模式 `detail: high`，1.2× 系数）**：`1440×900` = **1,566 tokens**；`1440×2560`（缩至 1152×2048）= **2,765 tokens**；`390×844`（`scale: 'css'`）= **422 tokens**。
   - **官方标准单价（Per 1M tokens，短上下文）**：`gpt-6.2-sol`（\$2.00 输入 / \$10.00 输出）、`gpt-6.1-terra`（\$1.00 输入 / \$5.00 输出）、`gpt-6.2-astra`（\$8.00 输入 / \$40.00 输出）、`gpt-5.6-terra`（\$2.00 输入 / \$12.00 输出）。

### 3.3 单期运行 2–4 轮闭环的典型耗时与成本测算

#### 架构 A（推荐）：确定性渲染脚本 + 固定多视口关键帧截图送 Critic VLM（单期 2–4 轮）

- **单轮基准工作量假设**：
  - **渲染与断言阶段**：冷启动/复用 Chromium（~2–4s）、加载并稳定等待字体/2 帧 WebGL2 + 分段滚动采样 + 4 张截图（2× 桌面 `1440×900` 首屏与动画态 + 1× 桌面中段 `1440×2560` + 1× 移动 `390×844` `scale:'css'`）+ DOM 溢出 & `axe-core` 扫描 → **约 12–25 秒/轮**（含容器准备首轮约 30–60 秒）。
  - **Critic VLM 评审**：输入 4 张截图（Claude High-Res 合计 **8,650 tokens**；OpenAI Patch 合计 **6,319 tokens**；Gemini 约 **6,708 tokens**）+ 4,000 tokens 提示词与程序化审计报告（含 `axe-core` `incomplete` 项）；输出 1,500 tokens 结构化评审意见 → **约 10–25 秒/轮**。
  - **Generator/Reviser 修订**（首轮为生成，第 2–4 轮为修订）：输入 20,000 tokens（选题上下文 + 当前单页 HTML/CSS/JS/GLSL 源码 + Critic 反馈），输出 12,000 tokens（完整重写或大段源码生成，含思考 token）→ **约 25–60 秒/轮**。
- **总耗时量级**：单轮约 **47–110 秒**；**2–4 轮合计约 2–7 分钟/期**（完全处于 GitHub Actions 6 小时上限与日常自动化调度舒适区内）。
- **总成本量级（基于 2026 年 12 月官方标准价精确计算）**：

| 模型组合方案（Generator + Critic） | 单轮 Critic 成本（含 4 图） | 单轮 Gen/Revise 成本 | 单轮合计 | **单期 2–4 轮总成本** | **按月 30 期（均值 3 轮）** |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Claude Opus 5.5 + Sonnet 5.5 Critic** | \$0.0403 | \$0.3200 | \$0.3603 | **\$0.72 – \$1.44** | **\$32.43 / 月** |
| **Claude Sonnet 5.5 + Sonnet 5.5 Critic** | \$0.0403 | \$0.1600 | \$0.2003 | **\$0.40 – \$0.80** | **\$18.03 / 月** |
| **OpenAI GPT-6.2 Sol + GPT-6.1 Terra Critic** | \$0.0178 | \$0.1600 | \$0.1778 | **\$0.36 – \$0.71** | **\$16.00 / 月** |
| **Gemini 4 Hydrogen + Gemini 3.8 Flash Critic**（2026 促销价） | \$0.0137 | \$0.1200 | \$0.1337 | **\$0.27 – \$0.54** | **\$12.03 / 月** |

> **关键发现**：在高质量多轮闭环中，**视觉截图输入只占每轮总开销的 4%–20%**；**80%+ 的成本来自 Reviser 每轮全量重写 10k+ output tokens 的 HTML/CSS/WebGL 代码**。若在 Revise 轮采用**局部精准 diff/块级替换**而非全文件重写，单期成本还可再降 40%–60%。

#### 架构 B（警示对照）：全交互式 Playwright MCP 自主 QA 代理

Anthropic 在 *Harness design for long-running application development* 中给出了「让 Critic 代理直接操作 Playwright MCP 自主点击、浏览、多次截屏」的实测数据（使用 Opus 4.6 构建全栈 Web 应用）：
- **仅 QA 阶段**（不含 Build）：第 1 轮 **8.8 分钟（\$3.24）**、第 2 轮 **6.8 分钟（\$3.09）**、第 3 轮 **9.6 分钟（\$4.06）**；整个含 Build 的 3 轮闭环合计 **3 小时 50 分钟、\$124.70**（来源：[Anthropic Harness Design](https://www.anthropic.com/research/harness-design-long-running-apps)）。
- **结论**：对于每日生成的轻量级交互式单页实验期刊，**应由确定性 Playwright 脚本固定采集截图与 DOM 状态，再批量交给 Critic VLM 单次/少轮评审**，切忌在常规每期管线中让多模态代理通过 MCP 多轮漫游点击。

---

## 四、对 Radar 决策地图（#8 与 #10）的直接工程建议

1. **在云端运行环境（#10）中优先采用 GitHub Actions `ubuntu-latest`（或预构建 Playwright Docker 镜像）**：公开仓免费提供 4 vCPU / 16 GB RAM，私有仓每月亦远低于免费 \$12 额度；比租用低配 1–2 GB VPS 少掉进程常驻维护与内存 OOM 风险。
2. **在三轴质量门控（#8）中落地「硬门控前置 + 独立 Critic VLM 评分 + 轮次快照择优」**：
   - 渲染脚本强制配置：桌面 `1440×900` 与移动 `390×844` 分独立 `BrowserContext`，均传 `scale: 'css'`；固定使用 `--enable-unsafe-swiftshader` 与 `deviceScaleFactor: 1` 控制 WebGL2 CPU 渲染负载；截图瞬间用 `style` 参数处理 `position: fixed`；显式抓取 `requestfailed` + `response.status >= 400` + `FontFace.status` + `axe-core`（含 `incomplete` 列表）。
   - WebGL2 与滚动动效：QA 环境注入 `preserveDrawingBuffer: true` 并执行分段滚动采样与非纯色像素检测。
   - **保留每轮快照**（v1/v2/v3/v4）：解决多轮改进非单调问题，允许最终按评分选优或由人工一键回滚。

---

## 五、一手参考信源索引

- Playwright Screenshots 文档：`https://playwright.dev/docs/screenshots`
- Playwright Emulation 文档：`https://playwright.dev/docs/emulation`
- Playwright Accessibility Testing 文档：`https://playwright.dev/docs/accessibility-testing`
- Playwright Clock 文档：`https://playwright.dev/docs/clock`
- Playwright Continuous Integration 文档：`https://playwright.dev/docs/ci`
- Playwright Browsers 文档 & Issue #33566：`https://playwright.dev/docs/browsers`、`https://github.com/microsoft/playwright/issues/33566`
- Playwright 源码（`screenshotter.ts` / `chromiumSwitches.ts` / `crPage.ts` / `chromium.ts` / `class-page.md` / `params.md`）：`https://github.com/microsoft/playwright/tree/main/packages/playwright-core/src/server`
- Chromium SwiftShader 官方文档 & Issue 40277080：`https://chromium.googlesource.com/chromium/src/+/main/docs/gpu/swiftshader.md`、`https://issues.chromium.org/issues/40277080`
- Khronos WebGL 1.0 规范（Drawing Buffer）：`https://registry.khronos.org/webgl/specs/latest/1.0/`
- MDN Web APIs（`HTMLCanvasElement.getContext()`、`FontFaceSet.ready`、`FontFace.status`、`Element.scrollWidth`）：`https://developer.mozilla.org/en-US/docs/Web/API/`
- W3C CSS Font Loading Module Level 3：`https://www.w3.org/TR/css-font-loading-3/`
- Deque `axe-core` 源码（`color-contrast-evaluate.js` / `color-contrast.json` / `get-background-color.js`）：`https://github.com/dequelabs/axe-core/tree/develop/lib`
- Deque Automated Accessibility Coverage Report：`https://www.deque.com/automated-accessibility-coverage-report/`
- GitHub Docs（GitHub-hosted runners & Billing）：`https://docs.github.com/en/actions/concepts/runners/github-hosted-runners`、`https://docs.github.com/en/actions/reference/runners/github-hosted-runners`、`https://docs.github.com/en/billing/concepts/product-billing/github-actions`
- Anthropic Engineering（*Building effective agents* / *Effective harnesses for long-running agents* / *Harness design for long-running application development*）：`https://www.anthropic.com/research/building-effective-agents`、`https://www.anthropic.com/research/effective-harnesses-for-long-running-agents`、`https://www.anthropic.com/research/harness-design-long-running-apps`
- Anthropic Vision & Pricing 文档：`https://platform.claude.com/docs/en/build-with-claude/vision`、`https://platform.claude.com/docs/en/about-claude/pricing`
- Google Gemini Image Understanding & Pricing 文档：`https://ai.google.dev/gemini-api/docs/image-understanding`、`https://ai.google.dev/gemini-api/docs/pricing`
- OpenAI Images & Vision、Frontend Prompt 与 Pricing 文档：`https://developers.openai.com/api/docs/guides/images-vision.md`、`https://developers.openai.com/api/docs/guides/frontend-prompt.md`、`https://developers.openai.com/api/docs/pricing.md`
