# SHENGTIAN // M8 — Atelier 官网

纯 HTML + CSS 的静态外贸台球杆网站，共 **4 个页面**，无 JavaScript、无后台、无付费依赖。

视觉方向：**Atelier（黑 + 象牙白 + 香槟金）**。深色固定页头、衬线大标题、大量留白、细线分隔；无荧光绿、无技术网格、无参数配置器。

**正式网址：** <https://oliviazhang387.github.io/m8nborn-cues/>

## 当前页面

| 页面 | 文件 |
|---|---|
| COLLECTION（官网首屏） | `index.html` |
| FACTORY 工厂 | `about.html` |
| FAQ | `faq.html` |
| CONTACT | `contact.html` |

- 打开官网直接进入 **COLLECTION**，不再有单独的品牌首页。
- 旧的 `/products.html` 现在自动跳转到首页，旧链接不会 404。
- 顶部导航和细系列栏固定在所有页面上。

## 顶部固定与图片

- 顶部导航：`SHENGTIAN // M8` + Collection / Factory / Contact + Inquire
- 导航下方：细系列栏 `M8 / 01 Playing Cues / 02 Break & Jump`
- 所有页面都有，滚动或跳转后不消失
- **COLLECTION / FACTORY / CONTACT** 三页顶部统一使用同一张球杆特写图：`assets/img/cover-shengtian-desktop.jpg`

## 产品结构

### Series 01 / Playing cues（打杆）

6 款，代码 `PC-01` — `PC-06`，暂名 `Playing Cue 01–06`。  
图片：`assets/products/pc-01.jpg` — `pc-06.jpg`。

### Series 02 / Break & jump cues（冲跳杆）

6 款，代码 `BJ-01` — `BJ-06`，暂名 `Break/Jump 01–06`。  
图片：`assets/products/bj-01.jpg` — `bj-06.jpg`。

12 款都展示在首页 COLLECTION 中，没有独立详情页；每张卡片点击 **Inquire** 进入联系页。

> 原有 9 款 M8 Signature 与 TECHNOLOGY 页面已删除；旧版备份只在本地 `research/`，不在线上。

## 怎么在 GitHub 网页上修改

1. 打开 <https://github.com/oliviazhang387/m8nborn-cues>
2. 点进要改的 `.html` 文件，例如 `index.html`
3. 右上角铅笔 **Edit this file**
4. 修改后点 **Commit changes**
5. 等 1–2 分钟自动更新

更快的批量编辑：<https://github.dev/oliviazhang387/m8nborn-cues>，按 `Cmd + Shift + F` 全局搜索。

常用搜索：

- WhatsApp 号码：`8618865555579`
- 显示号码：`+86 188 6555 5579`
- 邮箱：`olivie.carbon.07@gmail.com`
- 打杆卡片：`PC-01` / `Playing Cue 01`
- 冲跳杆卡片：`BJ-01` / `Break/Jump 01`

### 改/加产品卡片

打开 `index.html`，搜索 `id="playing-cues"` 或 `id="break-jump"`。每张卡：

```html
<a class="atl-card" href="contact.html">
  <figure class="atl-card-media">
    <img src="assets/products/pc-01.jpg" ...>
  </figure>
  <div class="atl-card-body">
    <p class="atl-card-meta"><span>PC-01</span><span>Playing</span></p>
    <h3>Playing Cue 01</h3>
    <p class="atl-card-finish">Black lacquer / gold geometric inlays</p>
    <span class="text-link">Inquire →</span>
  </div>
</a>
```

复制整段，替换图片、代码、名称和饰面描述。

### 换图

- 打杆：`assets/products/pc-01.jpg` — `pc-06.jpg`
- 冲跳杆：`assets/products/bj-01.jpg` — `bj-06.jpg`
- **三页顶部大图**：`assets/img/cover-shengtian-desktop.jpg`
- 系列横图：`assets/img/pc-range.jpg` / `assets/img/bj-range.jpg`
- 工厂/工坊：`assets/img/factory-building.jpg` / `assets/img/workshop.jpg`

产品图建议 **1200 × 1600、3:4、白底、单张 < 300KB**。

### 改颜色和字体

主要变量在 `assets/css/atelier.css` 顶部：

```css
--ink: #141210;       /* 深色 */
--paper: #f4f0e8;     /* 象牙白 */
--brass: #b79a6e;     /* 香槟金 */
--muted: #6f685c;     /* 次要文字 */
--font-serif: "Iowan Old Style", "Baskerville", ...;
```

修改 CSS 后，如果浏览器还在用旧样式，把 HTML 头部的 `atelier.css?v=...` 版本号改一下。

## 上线状态

```text
https://oliviazhang387.github.io/m8nborn-cues/
```

日常修改直接在 GitHub 提交后自动更新，不需要重新部署。

如果迁移到别的 GitHub 账号：

1. 新建 Public 仓库 `m8nborn-cues`
2. 把本目录所有文件上传到仓库根目录
3. Settings → Pages → Deploy from a branch → `main` → `/(root)` → Save
4. 等待 1–2 分钟

不要删除仓库、改成 Private 或随意修改仓库名，否则正式网址会失效或变化。

## 内容仍需确认

- 12 款产品的正式型号名
- 12 款产品各自的价格/参数
- 产品图片与型号的对应关系
- 是否需要给 12 款各做独立详情页
- WhatsApp `+86 188 6555 5579` 是否已开通（与微信同号）
- MOQ、交期、运输、质保：FAQ 中只写“确认后回复”，没有虚构具体政策

## 文件结构

```text
.
├── index.html              # COLLECTION，官网首屏
├── about.html              # FACTORY
├── faq.html
├── contact.html
├── products.html           # 旧链接跳转到首页
├── robots.txt
├── sitemap.xml             # 4 个页面
├── .nojekyll
├── README.md
└── assets/
    ├── css/styles.css      # 基础布局
    ├── css/atelier.css     # Atelier 视觉、固定顶栏、顶部大图
    ├── favicon.svg
    ├── fonts/              # 旧版字体，当前未引用
    ├── products/           # pc-01..06 / bj-01..06
    └── img/                # 三页顶部图、系列图、工厂、分享图
```

## 说明

- 没有联系表单：纯静态站没有后端；询盘直接进入 WhatsApp / 邮件。
- 没有追踪代码、分析工具或外部 CDN。
