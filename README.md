# TaoLocal  太朴
# TaoLocal · Project Introduction 太朴 TaoLocal · 项目介绍TaoLocal · 项目介绍

A personal, offline-first Android app for reading and searching Daoist (Taoist) literature. Open it and it works: no sign-up, no login, and every byte of data stays on the device.一个自用的、离线优先的道家文化阅读与检索 Android 应用。打开即用，不注册、不登录，全部数据留在本机。

| Item | Value |
| --- | --- |
| Chinese / English name | 太朴 / TaoLocal |
| Application ID | `com.taolocal.android` |
| Gradle project | `TaoLocal` (`rootProject.name` in `settings.gradle`) |
| Form | Single Android app, phone |
| Language | Java (no Kotlin, no Jetpack Compose) |
| Build identity | `versionName v1.0.0_Dev`, `minSdk 26 / targetSdk 34` |

| 项 | 值 |
| --- | --- |
| 中文名 / 英文名 | 太朴 / TaoLocal |
| 包名 | `com.taolocal.android` |
| 工程名 | `TaoLocal`（`settings.gradle` 的 `rootProject.name`） |
| 形态 | 单应用，Android 手机端 |
| 语言 | Java（无 Kotlin、无 Jetpack Compose） |
| 构建标识 | `versionName v1.0.0_Dev`，`minSdk 26 / targetSdk 34` |


---

## 1. Purpose
  一、项目目的

Most apps in this space take one of two paths: they look things up online, so the content lives on someone else's server, or they are e-readers that can only turn pages. This project exists to solve three concrete problems for **one long-term personal user**:
市面上的古籍、道家类应用大多两条路：要么联网查、内容在别人服务器上，要么做成一个只能翻页的电子书。这个项目要解决的是**自己长期用**的三件事：

1. **Make a document collection actually manageable and readable.** Scattered `.txt` files are gathered in one place and typeset into a reading view with text selection, zoom and chapter editing. What you have read is cached, so the second open is instant.
   **文献能真正管起来、读得下去。** 把散落的 txt 文献集中到一处，统一排版成可长按选中、可缩放、可加章节的阅读页；读过的内容有缓存，第二次打开是秒开。

2. **Full-text search that works with the network off.** Document bodies and the almanac/rune knowledge base are indexed on-device; type a word and the whole library is scanned locally, with no online service involved.
   **断网也能全文检索。** 文献正文与命理、符文知识库都在本机构建索引，输入一个词就在本地扫完全部内容，不依赖任何在线服务。

3. **Extensibility without touching the host app.** A permission-gated jar plugin mechanism turns "dictionaries, lookup tables, topic entries" into independent plugins that install, run and uninstall cleanly.
   **能力可以自己往上加，而不用改主程序。** 通过一套受权限约束的 jar 插件机制，把「词典、对照表、专题条目」这类东西做成独立插件，装进去就能用，卸载不残留。

In one sentence: **a personal Daoist library that is fully usable offline, plus a constrained extension interface.**
一句话概括定位：**一个不联网也能完整使用的个人道家文库，加上一个受约束的扩展接口。**

---

## 2. What the app contains  二、应用构成

One Activity hosts four tabs, and each tab keeps its state while you switch:
主界面为单 Activity + 四个页签，切换时保留各页状态：

| Tab | Purpose |
| --- | --- |
| Library | Document list, create/delete documents, open the reader, edit chapters |
| Search | One query across documents and the knowledge base, ranked by match quality, paginated |
| Web | Keyword → search engine → result list → fetch the article body; falls back to the original page; several excerpts can be merged into one document |
| Plugins | Scan, import, enable/disable plugins, and open a plugin's own page |
| 页签 | 作用 |
| --- | --- |
| 文献 | 文献列表、新建/删除文献、进入阅读页、章节编辑 |
| 检索 | 一次查询文献库与知识库，结果按命中度排序、分页展示 |
| 网页 | 关键词 → 搜索引擎 → 结果列表 → 抓正文；抓不到就给原网页兜底；多段正文可攒成一篇文献 |
| 插件 | 扫描、导入、启用/停用、打开插件自己的页面 |

The knowledge base ships with three categories — almanac (命理), runes (符文), other — and 144 seed entries (121 almanac, 23 runes), all editable.
知识库内置三类：命理、符文、其他。随包种子 144 条（命理 121 条、符文 23 条），可自行增删改。

---

## 3. Main technologies  三、主要技术

### 3.1 A purely local data layer, no database   1. 纯本地数据层：不用数据库

- Documents: plain text under `docs/`, one file per document, each indexed up to 1,000,000 characters (`DocLibrary.MAX_CHARS`) so an oversized file cannot blow up memory.
- Knowledge base: a single JSON array in `knowledge/entries.json`, loaded whole at startup and grouped by the `type` field. One file, so any editor can edit it.
- Deletions: `knowledge/removed.json` records deleted entry ids so seed data cannot "come back" on the next launch.
- Configuration: `config.properties`, split into an in-memory `Config` and a persistence layer `ConfigStore`.
- Cache and drafts: reader HTML cache under `cache/html`, web drafts in `cache/web-draft.json` — process data that never pollutes the library.
- 文献：`docs/` 下的纯文本，一文件一篇；单篇索引上限 1 000 000 字符（`DocLibrary.MAX_CHARS`），防止超大文件撑爆内存。
- 知识库：`knowledge/entries.json` 单文件 JSON 数组，启动时整体加载，条目靠 `type` 字段归类。选单文件是为了让用户能用任意编辑器直接改。
- 删除记录：`knowledge/removed.json` 保存已删条目 id，避免种子数据在下次启动时「复活」。
- 配置：`config.properties`，由 `Config`（内存模型）+ `ConfigStore`（落盘）分离处理。
- 缓存与草稿：阅读缓存放 `cache/html`，网页草稿放 `cache/web-draft.json`——属于过程数据，不进文库也不污染文库。

No SQLite, no ORM, no accounts, no cloud sync.
没有 SQLite、没有 ORM、没有账号体系、没有云同步。

### 3.2 Chinese full-text search: hand-written tokenizer and inverted index  2. 中文全文检索：自己写的分词与倒排索引

- **Tokenizer**: no third-party segmentation library. On the index side, CJK characters emit both **unigrams and bigrams**, while Latin/digit runs are emitted as words. On the query side, consecutive Chinese is split into bigrams, single-character queries stay unigrams, and Latin words stay whole. Unigrams guarantee recall, bigrams guarantee precision, and for a personal library the index size is entirely acceptable.
- **Inverted index**: term → ascending array of document ids, **with no positions stored**, which halves index memory.
- **Verification**: after a candidate hit, the body text is checked for an exact substring, so two separately matched characters are never mistaken for a phrase. Documents and the knowledge base get separate indexes behind one query entry point, with paginated results (30 per page).
- **分词（`Tokenizer`）**：不引第三方分词库。索引侧对 CJK 字符同时输出「单字」和「二元组」，拉丁字母数字按词输出；查询侧把连续中文按二元组切分、单字查询保留单字、拉丁词整体保留。单字保证召回，二元组保证精度，个人文库量级下索引体量完全可接受。
- **索引（`InvertedIndex`）**：词项 → 文档 id 升序数组，**不存词位**，省掉约一半索引内存。
- **校验（`SearchService`）**：命中后回到正文做一次精确子串校验，保证「分字命中」不会被当成短语命中；文献索引与知识库索引各一套，统一查询入口，结果分页（每页 30 条）。

### 3.3 The reader: plain text rendered as a self-contained web page  3. 阅读页：把纯文本排成网页再由 WebView 渲染

- `ReaderHtml` turns one document into a **fully self-contained** HTML file — dark paper styling, first-line indents, paragraph spacing, and a generated table of contents with anchors from `## chapter` markers — which the reader opens in a WebView.
- Layout is delegated to the web engine: selection, zoom and anchor jumps are native behaviour instead of hand-rolled TextView layout.
- **The cache key is a hash of "last modified time + byte count"**, so editing the source invalidates the cache automatically; there is no expiry to maintain, and stale caches are cleared from the menu.
- `ReaderHtml` 把一篇文献生成一个**完全自包含**的 HTML（深色纸底、首行缩进、段落间距、`## 章节` 自动生成目录与锚点），由阅读页 WebView 打开。
- 排版细节交给网页内核：长按选中、缩放、跳转都是原生行为，不必自己写 TextView 排版。
- **缓存键 = 「原文最后修改时间 + 字节数」的哈希**：原文一改哈希就变，自然失效，不用维护过期时间；旧缓存由菜单统一清理。

### 3.4 The web tab: keyword search, body extraction, original-page fall back   4. 网页线：关键词检索、正文抽取、原网页兜底

- `WebSearch` builds search URLs and tries **Bing → Baidu → Sogou** in order, using whichever returns results first. Parsing is deliberately loose — the goal is only to reliably pull out title/link/summary, with a generic `h3` link matcher as fallback; better a few results missing than a crashed parse. No API keys, no accounts.
- `PageFetcher` fetches pages with a user agent, timeouts and a size cap (200,000 characters per page).
- `HtmlExtractor` strips `script/style/noscript/head` wholesale, converts block-level tags to line breaks, removes remaining tags, decodes HTML and numeric entities, then collapses blank lines. Pages that need JavaScript to render yield nothing here, so the "Original page" screen takes over (converted to plain text, or opened in a browser) and returns you to the result list.
- `WebDraftStore` collects excerpts from several pages into one draft (each excerpt keeps its source URL) that you can edit and trim, then save as a single document.
- `WebSearch`：把关键词拼成搜索引擎地址，按**必应 → 百度 → 搜狗**的顺序依次尝试，哪个先出结果用哪个；解析用宽松正则，只求稳定捞出「标题 / 链接 / 摘要」，抓不到退回通用 `h3` 链接匹配，宁可少几条也不让整页解析崩掉。不申请 API key，不维护账号。
- `PageFetcher`：带 UA、超时与抓取上限（单页 200 000 字符）的取页器。
- `HtmlExtractor`：`script/style/noscript/head` 整段删除 → 块级标签替换为换行 → 去标签 → HTML 实体与数字实体解码 → 压缩空行。重度依赖 JS 渲染的页面会抽不出正文，此时由「原网页」页兜底（转纯文字或用浏览器打开），并从原网页返回结果列表。
- `WebDraftStore`：从多篇网页取的正文可以攒进同一份草稿（每段带来源网址），编辑、删段、改错字，最后一次性存成一篇文献。

### 3.5 Plugin system: contract isolation plus a permission gate  5. 插件系统：契约隔离 + 权限门

- **Contract module** `taolocal-plugin-api`: `TaoPlugin` (a minimal plugin implements only `getId()` and `onLoad()`), `PluginContext` (the only capability entry point), `PluginPermission`, `KnowledgeEntry`, `PluginSearchSource`. Plugins depend on the contract only.
- **Plugin format**: a jar/zip/apk containing `classes.dex` — Android has no `URLClassLoader`, so plugin code must be dexed first (with the SDK's `d8`).
- **Loading**: scan → read the optional `plugin.properties` manifest → intersect permissions → create a dedicated class loader → instantiate reflectively → run `onLoad` under a 3-second timeout. Plugin files are made read-only before loading (Android 14 requires dynamically loaded files to be non-writable), and unreadable files fail fast with a hint to use in-app import, which sidesteps the external-storage FUSE ownership restriction.
- **Class loader**: `PluginDexClassLoader` extends `DexClassLoader` and adds a package whitelist — only `...plugin.api.` is allowed, so `core/app/ui/plugin` internals are refused.
- **Permissions**: `KNOWLEDGE_READ`, `KNOWLEDGE_WRITE`, `SEARCH_REGISTER`, `UI_MENU`, `DOC_READ`; exceeding them throws `SecurityException`.
- **Plugin pages**: `getPageHtml()` returns a whole page and `onPageLink()` receives in-page clicks through a `taolocal:` URL bridge, so a plugin can offer tabbed, drill-down screens with a working back path instead of a flat entry list.
- Scope is explicit: this is **contract-level isolation, not a system sandbox**. Protection comes from installing only self-authored plugins and from a permission gate that exposes a small API surface.
- **契约模块** `taolocal-plugin-api`：`TaoPlugin`（最小实现只需 `getId()` 与 `onLoad()`）、`PluginContext`（唯一能力入口）、`PluginPermission`、`KnowledgeEntry`、`PluginSearchSource`。插件只依赖契约包。
- **插件形态**：含 `classes.dex` 的 jar/zip/apk（手机端没有 `URLClassLoader`，代码必须先 dex 化，用 SDK 的 `d8` 生成）。
- **加载（`PluginHost`）**：扫描 → 读可选清单 `plugin.properties` → 权限取交集 → 建专属类加载器 → 反射实例化 → 3 秒超时保护下执行 `onLoad`。加载前把插件文件设为只读（Android 14 起要求动态加载的文件不可写），读不到的文件直接判失败并提示改用应用内「导入插件」（绕开外部存储 FUSE 的属主限制）。
- **类加载器（`PluginDexClassLoader`）**：继承 `DexClassLoader`，加一层包白名单——只放行 `...plugin.api.`，拒绝访问 `core/app/ui/plugin` 下的实现类。
- **权限**：`KNOWLEDGE_READ`、`KNOWLEDGE_WRITE`、`SEARCH_REGISTER`、`UI_MENU`、`DOC_READ`，越权即抛 `SecurityException`。
- **插件页面**：`getPageHtml()` 返回整页 HTML、`onPageLink()` 接收页内点击（`taolocal:` 协议桥），插件因此可以有带页签、二级页和返回路径的完整界面，而不只是一个词条列表。
- 定位明确：这是**契约级隔离**，不是系统级沙箱；防护靠「只装自己写的插件」+ 权限门只暴露有限 API。

### 3.6 UI and back navigation  6. 界面与返回路径

- A single `MainActivity` plus four `Fragment`s using `add/show`, so each tab keeps its state.
- A `BackAware` interface dispatched from `MainActivity.onBackPressed()` lets the reader, the web tab and plugin pages unwind level by level — plugin pages are asked through their own `taoBack()` first, so an inner page does not close the app.
- `RecyclerView` and Material components over a single dark ink palette (ink `#100E0B`, paper `#1A1613`, cinnabar `#C0492F`, ochre `#C9A063`).
- 单 `MainActivity` + 四个 `Fragment`，用 `add/show` 保存各页状态。
- `BackAware` 接口 + `MainActivity.onBackPressed()` 分发：阅读页、网页线、插件页都能逐级回退（插件页先问页面 `taoBack()`，页面说「还有上一级」就不退出）。
- `RecyclerView` + Material 组件，深色墨底主题一套色板（墨 `#100E0B`、纸 `#1A1613`、朱砂 `#C0492F`、赭金 `#C9A063`）。

### 3.7 Splash animation: pure geometry, not a single image  7. 启动动画：纯几何绘制，不用一张图

- `TaijiSplashView` draws three movements on a Canvas: **Wuji** (a dot of white ink plus three cinnabar ripples) → **Taiji gives birth to the two modes** (the disc forms, the dark half washes in left to right, the fish eyes fade in) → **endless circulation** (the whole disc rotates 72°, breathes slightly, a cinnabar ring is drawn in one stroke of 360°), after which the text lines rise and fade in sequence. 2.8 seconds, tappable to skip.
- The yin-yang shape is built with `Path.op` **union / difference** — `(left half-disc ∪ top small circle) − bottom small circle` — rather than adding a counter-clockwise circle to the same path, which under the default `WINDING` fill rule leaks an extra wedge of ink.
- On Android 12+ the system splash screen is flattened to plain ink (transparent icon, zero duration) so it joins the custom animation instead of flashing an icon.
- The title uses a **bundled calligraphic (xingshu) font subset** of 5.5 KB containing only the nine characters needed, because `fontFamily="serif"` silently falls back to a sans-serif face for Chinese on most ROMs.
- `TaijiSplashView` 用 Canvas 画完三段：**无极**（一点白墨 + 三圈朱砂涟漪）→ **太极生两仪**（盘成形、阴面自左向右「浸染」揭示、鱼眼淡入）→ **周行而不殆**（整盘右旋 72°、轻微呼吸、朱砂外环一笔画满 360°），文字随后依次上浮淡入。2.8 秒，点屏可跳过。
- 阴阳盘形状用 `Path.op` 做**并集 / 差集**得到（`(左半圆 ∪ 上半小圆) − 下半小圆`），而不是「同路径里再来一个逆时针圆」——后者在默认的 `WINDING` 填充规则下会漏出一块墨。
- Android 12+ 的系统启动画面被压成纯墨底（透明图标 + 0 时长），与自定义动画接上，不闪图标。
- 标题用**行书字体子集**（随包 5.5 KB，只含用到的九个字），避免 `fontFamily="serif"` 在中文环境静默回退成黑体。

### 3.8 Engineering and build  8. 工程与构建

- Gradle 8.1.4 with AGP 8.1.4, JDK 17, `compileSdk 34 / targetSdk 34 / minSdk 26`, `buildToolsVersion 34.0.0`.
- Only three AndroidX/Material dependencies (appcompat, material, recyclerview) — no network library, no image library, no database framework. The APK is about 5.8 MB.
- **The signing key lives in the project** (`keystore/taolocal-debug.jks`, referenced explicitly from `app/build.gradle`), so any machine or Termux environment produces the same certificate and builds can be installed over each other.
- `build-apk.sh` builds in one command; `termux/` holds on-device packaging scripts; plugins have their own `build-plugin.sh` (`javac → d8 → jar`).
- Gradle 8.1.4 + AGP 8.1.4，JDK 17，`compileSdk 34 / targetSdk 34 / minSdk 26`，`buildToolsVersion 34.0.0`。
- 依赖只有三个 AndroidX / Material 组件（appcompat、material、recyclerview），没有网络库、没有图片库、没有数据库框架，APK 约 5.8 MB。
- **签名密钥随工程走**（`keystore/taolocal-debug.jks`，`app/build.gradle` 里显式指向），换机器、换 Termux 环境签出的都是同一份证书，能直接覆盖安装。
- `build-apk.sh` 一键出包；`termux/` 提供手机上用 Termux 打包的脚本；插件有独立的 `build-plugin.sh`（`javac → d8 → jar`）。

---

## 4. Design trade-offs  四、技术取舍

| Choice | Reason |
| --- | --- |
| JSON and plain text instead of a database | The data volume is a personal library; single readable files can be fixed in any text editor |
| Unigrams plus bigrams instead of a segmentation library | One dependency and one dictionary fewer; recall and precision are recovered by the inverted index plus body verification |
| Tag replacement instead of an HTML parsing library | Only the body text matters; pages that cannot be extracted are handled by the original-page fallback |
| A WebView reader instead of hand-drawn TextView layout | Typesetting, selection and zoom belong to the engine; the app only owns content and caching |
| Contract isolation instead of a sandbox for plugins | For personal use, "own plugins only plus a permission gate" is enough, and far simpler to maintain |
| 取舍 | 理由 |
| --- | --- |
| 不引数据库，用 JSON + 纯文本 | 数据量是个人文库，单文件可读可改，出问题用文本编辑器就能修 |
| 不引中文分词库，用单字 + 二元组 | 少一个依赖、少一份词典；召回与精度用「倒排 + 正文校验」补齐 |
| 不引 HTML 解析库，用标签替换近似 | 只要能稳定抽出正文；抽不出的页面交给「原网页」兜底 |
| 阅读页用 WebView 而非自绘 TextView | 排版、选中、缩放交给内核，自己只负责内容与缓存 |
| 插件做契约隔离而非沙箱 | 自用场景下，「只装自己的插件 + 权限门」足够，且实现简单可维护 |

> （注：部分内容由豆包 AI 生成）
