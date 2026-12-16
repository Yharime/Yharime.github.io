# 项目交接说明（给接手的 AI）

> 这份文件写给任何接手本仓库的 AI。读完它应该能直接改代码、验证、推送，不需要翻聊天记录。
> 最后更新：2026-12-16 · 对应提交 `ce75877` · 详细逐日施工记录在 `.workbuddy/memory/`（仅在本机，**不入 git**）。

---

## 1. 项目是什么

- **Yharim 的个人学习博客**，公开存档为主，主要读者是作者本人，内容以 CS 学习笔记/题解为主。
- 线上地址：<https://yharime.github.io>，仓库 `Yharim/Yharime.github.io`（public，`main` 分支），部署走 GitHub Pages。
- 站点名/作者/简介都在 **`src/consts.ts`** 的 `SITE` 里；想改名改这里。
- 技术栈：**Astro 6 + Markdown 内容集合 + 少量原生 JS + 纯 CSS**，无前端框架、无后端、无数据库。

## 2. 用户与协作方式（重要）

- 用户**没有前端基础**，所有前端改动由 AI 完成。沟通用中文，解释用画面和效果说话，别堆术语。
- 他的工作方式：提需求 → AI 改好 → 本地验证 → 提交并推送 → 他用手机/电脑刷新看效果 → 再反馈。
- **直接动手**，不要让他手动改文件；需要他做的只有两件事：开代理（见下）、事后刷新确认。
- 涉及取舍时给推荐方案 + 一句理由（过去他同意过：开场保留人物、背景用 AI 生成的紫色星云）。
- 同步 GitHub 依赖他电脑上的系统代理（`127.0.0.1:12300`）。`git push` 报 `Failed to connect to github.com:443 over proxy` 时，**提醒他开代理后重试**，不要擅自改 git 配置。
- 给用户的命令/步骤里**不要用 `<占位符>`**：bash 会把 `<` 当重定向，他照抄过并报错。

## 3. 环境、命令与部署

- Node 22.22.2（WorkBuddy 托管）。**Astro 7 要求 Node ≥22.23.4，本机不满足，所以锁定 `astro ^6.4.8`，不要升级大版本。**
- Windows 11 + Git Bash。下列命令都在仓库根目录执行：

| 命令 | 用途 |
| --- | --- |
| `npm run dev` | 本地开发（localhost:4321），**草稿可见** |
| `npm run build` | 构建到 `dist/`，**草稿自动隐藏** |
| `npm run preview` | 以构建产物预览（验证改动的标准前置） |

- 部署：`git push origin main` → `.github/workflows/deploy.yml`（node 22 + `npm ci` + `npm run build` + `upload-pages-artifact` + `deploy-pages`）→ 约 1 分钟后线上生效。
- `dist/`、`.workbuddy/` 都在 `.gitignore` 里。本机 `.workbuddy/wp/` 存着壁纸解包脚本、CDP 截图脚本和一堆旧截图，**可复用但不要提交**。

## 4. 目录地图

```
src/
├─ consts.ts               站点名 / 作者 / 简介
├─ content.config.ts       两个内容集合 posts、notes 的 schema
├─ lib/content.ts          排序、草稿过滤、时间线混排、日期(Asia/Shanghai)、阅读时长、标签统计
├─ layouts/BaseLayout.astro 全站骨架：<head> 内联脚本（is-live / warp-in）、Header/Footer、Sparkles、.page-veil、返回按钮逻辑
├─ components/
│  ├─ Starfield.astro      首页星空场景：开场遮罩、镜头动画、动态模糊、7 颗星、点星转场、bfcache 恢复
│  ├─ Sparkles.astro       全站点击星光 canvas
│  ├─ Timeline.astro       时间线（按年份分组）
│  ├─ Header.astro         顶栏（导航：/timeline/ /tags/ /about/；brand 回 /）
│  └─ Footer.astro
├─ pages/
│  ├─ index.astro          首页：取最新 7 条 → <Starfield>
│  ├─ timeline.astro       白纸 + 时间线（原首页）
│  ├─ posts/[...id].astro  长文页
│  ├─ notes/[...id].astro  短笔记页
│  ├─ tags/index.astro、tags/[tag].astro
│  ├─ about.astro、404.astro、rss.xml.js
├─ styles/global.css       全站样式（1534 行，单文件；含场景/星图/遮罩/响应式/减少动效）
└─ content/
   ├─ posts/*.md           长文（文件名即 URL slug）
   └─ notes/*.md           短笔记（title 可省，缺省取正文第一行）
public/images/             bg.webp、bg-mobile.webp（人物壁纸）、sky.webp（星空背景）
```

### 路由

| 路径 | 内容 |
| --- | --- |
| `/` | **星空场景**（沉浸式，`<BaseLayout scene>`，不渲染顶栏/页脚） |
| `/timeline/` | 白纸 + 时间线，所有文章/笔记列表；顶栏「时间线」指这里 |
| `/posts/<文件名>/`、`/notes/<文件名>/` | 原文页，底部「← 返回」（`data-back`） |
| `/tags/`、`/tags/<标签>/` | 标签列表 / 聚合 |
| `/about/`、`/rss.xml`、`/404.html` | 静态页 |

## 5. 首页星空场景（最核心、最易改坏的部分）

### 5.1 结构
- `BaseLayout` 收到 `scene` 时给 `<html data-scene>`：隐藏 `body::before/after` 壁纸，`main` 去掉白纸样式，`<body>` 不再渲染 Header/Footer。
- `Starfield.astro` 渲染 `.scene > .scene-plate(.plate-sky > .plate-photo > .plate-glow) + .scene-head + nav.stars(7 个 a.star) + a.scene-exit(/timeline/) + .splash`。
- 7 颗星 = `getTimeline()`（posts + notes 按日期倒序混排）的前 7 条。坐标在 `Starfield.astro` 顶部的 `DESKTOP` / `MOBILE` 两个数组里（百分比 `--x/--y` 与 `--mx/--my`）；增删文章只会换链接/标题，不会改坐标。

### 5.2 状态机

| 状态 | 触发 | 表现 |
| --- | --- | --- |
| 初始 | 首次进入会话（`sessionStorage.scene !== '1'`） | `.splash` 全屏遮罩 + 提示；`.plate-photo` 显示人物（`scale(1.1)`），`.plate-sky` 藏在下面 |
| 点「进入」 | 点 splash 任意处 / Enter / Space / Esc | 加 `.is-leaving`（splash 淡出）+ `.is-dolly`；同时 `motionBlur(2600)`；820ms 后移除 splash；写 `sessionStorage.scene='1'` |
| 推镜中 | `.is-dolly` 生效 | 2.6s 内：`.plate-photo` → `scale(1) translateY(74%)`，1.45s 后开始淡出；`.plate-sky` → `scale(1.02)` 接管全屏；星点按 `1.25s + i*0.11s` 错峰淡入；左上标题 1.5s、左下按钮 1.85s 淡入 |
| 动态模糊 | rAF 写 `--mb` 到 `.scene` | `blur = sin(π · u^0.42) · peak`（桌面 8 / 手机 6），`.plate-photo` 用 `×1px`，`.plate-sky` 用 `×0.2px`；30fps 写入，2.6s 结束移除 `--mb` |
| 已在会话内进过（刷新/后退） | `<head>` 内联脚本在首帧前加 `html.is-live` | splash 移除/隐藏；CSS 强制画板、星点、标题、按钮直接终态，**不重播动画** |
| 点星离开 | 点 `.star`（忽略带修饰键的新开标签） | 加 `.is-warping`：`.scene-plate` 0.42s 内 → `scale(1.85)` + `blur(9px) brightness(1.12)` + `opacity .12`；星图/标题/按钮 0.26s 淡出；写 `sessionStorage.warp='1'`；**460ms** 后 `location.href` |
| 目标页转场 | 文章/笔记页加载 | `<head>` 脚本读 `warp` → 删掉它 → `html.warp-in`；body 末尾脚本用 **inline style + 双 rAF** 把 `.page-veil` 从 1 淡到 0（0.65s） |
| 从文章页后退 | 浏览器后退命中 bfcache（`pageshow` + `event.persisted`） | 首页：清 warp 定时器、去 `.is-warping`、去 `--mb`、补 `root.is-live` + `scene.is-dolly`、移除 splash；非首页：去 `warp-in`，把所有 `.page-veil` inline 设为 `opacity:0; transition:none` |
| `pagehide` | 离开页面 | 清掉未执行的 warp 定时器，否则后退回来它还会再把人送走 |

### 5.3 sessionStorage 键
- `scene = '1'`：本次会话已进过首页 → 下次刷新/回退直接落在星空终态。**想让动画每次刷新都播**，改 `BaseLayout.astro` 的 head 脚本与 `Starfield.astro` 里的判断即可。
- `warp = '1'`：一次性标记，目标页 head 脚本读取后立即 `removeItem`。

### 5.4 当前视觉参数速查（要调外观改这些）

| 想改什么 | 位置 | 现值 |
| --- | --- | --- |
| 星空底图 | `global.css` `.plate-sky` | `/images/sky.webp?v=2`，`background-position: center 46%`，`cover` |
| 开场人像图 | `.plate-photo` | 桌面 `/images/bg.webp?v=4`（`30% center`）；≤640 及 641–899 用 `bg-mobile.webp?v=4`；≥900 且接近方形用 `bg-mobile` |
| 人像图顶边羽化 | `.plate-photo` 的 `mask-image` | 0% 透明 → 7% 半透 → 16% 实，去掉会出现横向硬接缝 |
| 四周暗角 | `.scene::after` | 径向渐晕（中间透、边缘到 `rgba(6,4,12,.72)`）+ 上下压暗线性渐变 |
| 星核 | `.star-core` | 6px 纯白圆点，白光晕 `0 0 13px 5px rgba(228,238,255,.6)` + 蓝白外晕；2K 屏 7px |
| 十字星芒 | `.star::before/::after` | 桌面长 **96px**、手机 52px、`min-width:1400px` 为 **112px**；1px 粗，中心白两端透明；悬停 `scaleX/Y(1.32)`、星核 `scale(1.55)` |
| 星点热区 | `.star` | 56px（手机 50px，2K 76px） |
| 星星闪烁 | `@keyframes twinkle` | 3.9s，各星 `--d`（`i*0.47s`）错峰 |
| 标题标签 | `.star-label` | 桌面悬停才显；`max-width:640px` 或 `hover:none` 时**常显**（opacity .55、单行省略），手机上否则不知道点的啥 |
| 点星转场强度 | `.scene.is-warping .scene-plate` | scale 1.85 / blur 9px / opacity .12 / 420ms；延迟跳转 460ms 在 `Starfield.astro` |
| 推镜模糊强度 | `Starfield.astro` `motionBlur()` | `peak = innerWidth < 700 ? 6 : 8`，曲线指数 0.42，时长 2600ms |
| 推镜时长 | `.plate-photo` / `.plate-sky` 的 `transition` + `motionBlur(2600)` + `.star` 延迟 | 三处要同步改 |
| 开场遮罩 | `.splash` | 底部渐变压暗 + 标题/简介/「进入」按钮；`100lvh` 固定高度 |

**星点为什么是白色 + 十字**：用户明确不要金色（突兀），要和背景里的白星同色系，只靠「更亮的核 + 更长的十字星芒」区分可点与不可点。不要再改回暖金/金色。

**减少动效**：`prefers-reduced-motion: reduce` 时模糊脚本直接 return，推镜无过渡直接切星空，星星不闪。

## 6. 其它页面与全局件

- **白纸/时间线/文章页**：背景仍是人物壁纸 `body::before`（`bg.webp?v=3` / 媒体查询处 `bg-mobile.webp?v=3`，fixed + `height:100lvh`；≤899px 或 `hover:none` 关闭 `bg-drift` 漂移动画，否则手机滚动时背景撕裂）。白纸 `--panel: rgba(253,252,250,0.965)`。**这层背景还没统一成星云。**
- **`Sparkles.astro`**：全站单 canvas（z-index 9999，`pointer-events:none`），`pointerdown` 时炸出 16–22 粒子（reduced 时 6 个）+ 一圈扩散细环；dpr 上限 2；粒子上限 160；无粒子时停 rAF。颜色为白/淡蓝/淡紫。
- **返回按钮**：文章/笔记页的 `a.back-link[data-back]`（「← 返回」），`href="/timeline/"`。`BaseLayout` 里的脚本：若 `document.referrer` 同源 → `preventDefault()` + `history.back()`，并用 600ms 定时器兜底（新标签页没有历史时跳 `href`）；站外/直接打开则正常走链接。
- **`html.is-live`** 同时在两个地方被用到：`<head>` 脚本（首帧前，基于 `sessionStorage.scene`）和 `Starfield.astro` 的 `pageshow`。**给场景加新元素时记得它也要有 `is-live` 终态**。

## 7. 图片素材

| 文件 | 内容 | 尺寸 / 生成方式 |
| --- | --- | --- |
| `public/images/sky.webp` | 首页星空背景（紫色星云 + 斜向银河带 + 冷光柱） | 2560×1345，~314KB。来源：AI 生成 2048×1152 → **裁掉底部 76px 去掉右下角「AI生成 WORKBUDDY」水印** → sharp lanczos3 放大 + 轻微 sharpen → webp q90。生成脚本 `.workbuddy/wp/build_sky.cjs` |
| `public/images/bg.webp` | 开场人像壁纸（伊蕾娜 + 星空，加宽版） | 7244×3264，~188KB。从 Wallpaper Engine 场景包 `scene.pkg` 解包的两层（`背景3` + 独立头发层 `头发1`）合成，左侧用最左竖条水平镜像补 1420px 星空把人物推到 64% 处。处理脚本 `.workbuddy/wp/build_wide.cjs` 等 |
| `public/images/bg-mobile.webp` | 竖幅人像壁纸 | 860×1529，~119KB，用于手机与窄屏、以及宽屏但接近方形时 |

**版权/来源**：sky 是 AI 生成、bg 来自用户本机壁纸包。

**换图铁律（缓存）**：GitHub Pages 对静态资源发 `Cache-Control: max-age=600`，在 `public/images/` **原地覆盖同名文件必须改引用处的 `?v=N`**，否则老访客十分钟内甚至更久都看到旧图（之前「人物没头发」「还是旧壁纸」两次都是这个原因）。注意同一张图在 `global.css` 里可能有多处引用（`body::before` 的 `?v=3` 与场景的 `?v=4` 目前版本号不同），换图时全部搜一遍 `grep -n "url('/images" src/styles/global.css`。

## 8. 踩坑速查（前人真实踩过的）

1. **bfcache 让脚本不重跑**：任何「离开前改 class/样式」的转场，返回时必须靠 `pageshow` + `event.persisted` 复位，否则黑屏/卡死；返回后 CSS 过渡会重播，必须显式加终态类（`is-live`），不然要干等 2 秒星星才出来。
2. **class 切换会重置 `transition`**：`page-veil` 的首帧必须写 inline style 再双 rAF 淡出，纯 class 切换曾经导致遮罩不消失整页全黑。
3. **`filter` 不能写进 `.scene-plate` 的基础 `transition`**，否则 `--mb` 动态模糊拖尾；只在 `.is-warping` 规则里单独写。
4. **全屏统一模糊会毁掉星空**：背景星点是 1px 级别，全屏 blur 像失焦不像移动。必须分层：人像 1x、星空 0.2x。
5. **手机背景跳变**：`inset:0` / `100vh` 会随地址栏伸缩 → 背景固定层用 `height:100lvh`，触屏关掉持续 transform 动画（`bg-drift`）。移动端白纸面板 `flex:1 1 auto` 铺到页脚，不然卡片下缘切出「半截人」。
6. **CDP 验证**：`--window-size=390` 不会应用移动视口，必须 `Emulation.setDeviceMetricsOverride({width,height,deviceScaleFactor:1,mobile:true})`，否则得到假的溢出截图。复用 `.workbuddy/wp/cdp2.mjs`、`frames.mjs`、`backtest.mjs`（Edge 路径 `C:/Program Files (x86)/Microsoft/Edge/Application/msedge.exe`，Node 22 自带 WebSocket，无需 puppeteer）。
7. **本环境同一条 bash 命令偶尔会执行两次**：用 heredoc/脚本追加 CSS 后一定 `grep -n` 检查选择器没有重复块（历史上出过整段 CSS、整个 `<html><head>` 重复的事故）。大改时优先 Read 全文后用 Write 整文件重写。
8. **YAML 单引号**：`tags: ['DFS''剪枝''DP']` 会被解析成一个标签，正确写法 `['DFS', '剪枝', 'DP']`。
9. **AI 生成图的水印**：ImageGen 会在右下角打「AI生成 WORKBUDDY」，必须裁掉（2048×1152 时裁底部 76px 即可）；提示词里若背景不需要星点，写 `almost no individual stars` 避免和可点的星打架。
10. **sharp 顺序**：`.composite()` 在 `.extract()` 之前执行，需分两次 `toBuffer()`；负的 left/top 不被接受，要先建带 padding 的画布。
11. **中文文件名会进 URL**：`src/content/posts/博客维护日志.md` 的链接是百分号编码的中文；改文件名 = 改 URL，旧链接全失效，用户没确认前不要改。
12. **不要升级 Astro 到 7**（见第 3 节）；也**不要删除 `.workbuddy/`**（里面是项目记忆和工具脚本）。
13. 场景页 `html[data-scene]` 设了 `overflow:hidden` 且固定全屏，它的 `main` 去掉了白纸样式；新加内容要注意别被 `.scene::after`（z-index 5 暗角）盖住——交互元素 z-index 要高于 5（星图 20、标题/按钮 40、splash 100）。

## 9. 内容写作约定

- **长文**：`src/content/posts/<slug>.md`，frontmatter：
  ```yaml
  ---
  title: 标题
  description: 一句摘要（可空）
  date: 2026-12-15T20:00:00+08:00
  tags: ['标签1', '标签2']
  draft: false
  ---
  ```
  文件名建议英文 slug、不带日期（进 URL，一次定终身）。
- **短笔记**：`src/content/notes/*.md`，`title` 可选（省略则取正文第一个非空行、28 字截断）；文件名建议 `YYYY-MM-DD-slug`。
- 标签不要含 `/`。草稿 `draft: true`：本地 `npm run dev` 可见，`npm run build`/线上隐藏。
- 支持 LaTeX 公式（remark-math + rehype-katex）和代码高亮（shiki github-light）。
- 日期统一按 `Asia/Shanghai` 输出，避免 CI 时区差一天。
- 每篇新文章 build 后自动出现在 `/timeline/`、`/tags/`、RSS；**最新 7 条还会成为首页的 7 颗星**（星坐标固定，第 8 篇以后旧文不再占星位）。

## 10. 改完怎么验证（标准流程）

1. `npm run build` 必须零报错；看输出页数是否合理。
2. 启动预览：`npx astro preview --port 4321`（本环境可用后台运行方式），`curl -s -o /dev/null -w "%{http_code}" http://localhost:4321/` 应为 200。
3. 用 CDP（Edge headless）截图核对，至少覆盖：
   - 视口：`1366×768`、`1920×1080`、`1440×900`、`800×1000`、`390×844`（涉及手机改动用 `mobile:true`）。
   - 首页：开场 splash（人物完整、顶部羽化无硬缝）→ 点进入后 0.4s / 0.9s / 终态（星空清晰、7 颗白星带十字、标签不裁切、按钮可读）→ 悬停某颗星（星芒变长、标题出现）。
   - 转场：点星后落到正确文章页、`page-veil` 已消失；**浏览器后退**应立刻回到星空；**同会话刷新**应直接终态；直接打开文章点「← 返回」应到 `/timeline/`。
   - 手机：滚动到底背景不撕裂/不跳动；星点标签常显不重叠。
4. 检查重复块：`grep -c` 关键选择器（如 `.splash {`、`@media (min-width: 1400px)`）应为 1。
5. 验证后关掉本地 preview/preview 进程；临时截图可留在 `.workbuddy/wp/`（不入库）。
6. `git add` 相关文件 → 中文描述性 commit → `git push origin main` → 等 ~1 分钟 → 用 curl 检查线上 HTML/CSS 含新代码、必要时线上再截一张图。

**改了样式但用户可能还看到旧版**：先确认 `?v=N` 是否升级（图片）或 CSS 文件名 hash 是否已在线上 HTML 里变化（Astro 构建自动带 hash，CSS 不需要手加版本号）。

## 11. 待办 / 悬而未决

- [ ] **搜索功能**（第二轮遗留）：构建时生成 `/search.json` + 原生 `<dialog>` + `/` 或 `Ctrl+K` 唤起；已决定**不引入 Pagefind**，避免改 CI。
- [ ] **文章页/时间线背景仍是人物壁纸**（`body::before`），未和首页紫色星云统一。上轮末尾问过用户「要不要也换成星云」，他还没答复，可以先问再做。
- [ ] `src/content/posts/博客维护日志.md` 的中文文件名是否改英文 slug（改了会断旧链接），用户未回复。
- [ ] 开场动画每个会话只播一次（`sessionStorage.scene`）。若用户想要「每次刷新都播」，去掉 `BaseLayout.astro` head 脚本里 `is-live` 判断和 `Starfield.astro` 里对应的 `is-live` 分支即可（但注意会重新引入「后退黑屏」类问题，要保留 `pageshow` 复位逻辑）。
- [ ] 手机端白纸铺满后，内容少时底部可能留白约 1/3 屏（低优先级，用户未再提）。
- [ ] （小不一致）`body::before` 引用的背景图版本是 `?v=3`，首页画板是 `?v=4`；下次换图统一升一遍。

## 12. 一句话原则

**别让用户写代码；改完必须 build + 截图验证 + 推送；转场类改动必测「后退 / 刷新 / 直接打开」三条路径；换图必改 `?v=`；星星保持冷白 + 十字。**
