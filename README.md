# SHENGTIAN // M8 — Atelier 官网

纯 HTML + CSS 的静态外贸台球杆网站，共 **5 个页面**，无 JavaScript、无后台、无付费依赖。

视觉方向：**Atelier（黑 + 象牙白 + 香槟金）**。深色页头、衬线大标题、大量留白、细线分隔，去掉荧光绿、技术网格、参数配置器和过多小字。

**正式网址：** <https://oliviazhang387.github.io/m8nborn-cues/>

顶部导航和细系列栏固定；**首页 / COLLECTION / FACTORY / CONTACT** 四个顶部区域统一使用 `assets/img/cover-shengtian-desktop.jpg` 这张球杆图。FAQ 顶部保持纯深色。

## 当前页面

| 页面 | 文件 |
|---|---|
| 首页 | `index.html` |
| COLLECTION 产品总览 | `products.html` |
| 工厂介绍 | `about.html` |
| FAQ | `faq.html` |
| 联系页 | `contact.html` |

> TECHNOLOGY 页面已于 2026-12-11 删除，导航和页脚入口同步移除；旧文件只在本地备份，不在线上。

## 当前产品结构

### Series 01 / Playing cues（打杆）

13 款，代码 `PC-01` — `PC-13`，暂名 `Playing Cue 01–13`。  
图片：`assets/products/pc-01.jpg` — `pc-13.jpg`，按你提供的图片顺序排列。

### Series 02 / Break & jump cues（冲跳杆）

8 款，代码 `BJ-01` — `BJ-08`，暂名 `Break/Jump 01–08`。  
图片：`assets/products/bj-01.jpg` — `bj-08.jpg`。

### Series 03 / Front shafts（前支）

和加长把放在同一个 **Shafts & extensions** 区块里。  
4 张前支分类图（碳纤 / 木纤）：

- `assets/img/shaft-carbon-lineup.jpg`
- `assets/img/shaft-wood-trio.jpg`
- `assets/img/shaft-carbon-four.jpg`
- `assets/img/shaft-wood-detail.jpg`

### Series 04 / Extensions（加长把 / 全碳）

**Full carbon extensions**，全部使用全碳加长把图片：

- `assets/img/extension-carbon-eight.jpg`
- `assets/img/extension-carbon-circle.jpg`

前支和加长把合并在同一区块展示，首页两张分类卡也换成对应实拍图。

### Full range（全系列）

COLLECTION 页最后新增 **The M8 family** 全系列图，使用 `assets/img/tech-range.jpg`；收到新的全系列图后直接替换同名文件即可。

13 款打杆 + 8 款冲跳杆 = 21 款成品都展示在 `products.html`，没有独立详情页；每张卡片点击 **Inquire** 进入联系页。前支和加长把目前在 COLLECTION 底部合并为一个 **Shafts & extensions** 区块，并已换成实拍分类图。

> 原有 9 款 M8 Signature 已于 2026-12-10 删除，包括卡片、详情页、图片和 Sitemap 条目。旧版只在本地 `research/legacy-m8-*` 备份，不在线上。

## 首页现在的结构

1. 深色首屏：`Made for the long line.` + 整幅球杆背景图
2. 工厂介绍
3. **Four categories / One standard**：打杆、冲跳杆、前支、全碳加长把四张分类卡
4. 工坊工艺
5. 深色询盘 CTA
6. 页脚

已移除：参数配置器、技术数据区、荧光绿网格、巨型编号、Additional finishes 画廊。

## 怎么在 GitHub 网页上修改

### 改文字

1. 打开 <https://github.com/oliviazhang387/m8nborn-cues>
2. 点进要改的 `.html` 文件，例如 `index.html`
3. 右上角铅笔 **Edit this file**
4. 修改后点 **Commit changes**
5. 等 1–2 分钟自动更新

### 批量改（推荐）

打开 <https://github.dev/oliviazhang387/m8nborn-cues>，按 `Cmd + Shift + F` 全局搜索，改完提交。

常用搜索：

- WhatsApp 号码：`8618865555579`
- 显示号码：`+86 188 6555 5579`
- 邮箱：`olivie.carbon.07@gmail.com`
- 打杆卡片：`PC-01` 或 `Playing Cue 01`（到 PC-13）
- 冲跳杆卡片：`BJ-01` 或 `Break/Jump 01`（到 BJ-08）

### 改/加产品卡片

打开 `products.html`，搜索 `id="playing-cues"` 或 `id="break-jump"`。每张卡是一个：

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

复制整段，替换图片、代码、名称和饰面描述即可。

### 换图

- 打杆：`assets/products/pc-01.jpg` — `pc-13.jpg`
- 冲跳杆：`assets/products/bj-01.jpg` — `bj-06.jpg`
- 首页系列大图：`assets/img/pc-range.jpg` / `assets/img/bj-range.jpg`
- 首页首屏：`assets/img/cover-shengtian-desktop.jpg`
- 工厂/工坊：`assets/img/factory-building.jpg` / `assets/img/workshop.jpg`

产品图建议 **1200 × 1600、3:4、白底、单张 < 300KB**。

### 改颜色和字体

主要设计变量在 `assets/css/atelier.css` 顶部：

```css
--ink: #141210;       /* 深色 */
--paper: #f4f0e8;     /* 象牙白 */
--brass: #b79a6e;     /* 香槟金 */
--muted: #6f685c;     /* 次要文字 */
--font-serif: "Iowan Old Style", "Baskerville", ...;
```

标题用系统自带的高端衬线字体，正文用系统无衬线字体；没有外部字体请求。

修改 CSS 后，如果浏览器还在用旧样式，把 HTML 头部的 `atelier.css?v=...` 版本号改一下。

## 上线状态

```text
https://oliviazhang387.github.io/m8nborn-cues/
```

日常修改直接在 GitHub 提交后会自动更新，不需要重新部署。

如果迁移到别的 GitHub 账号：

1. 新建 Public 仓库 `m8nborn-cues`
2. 把本目录所有文件上传到仓库根目录
3. Settings → Pages → Deploy from a branch → `main` → `/(root)` → Save
4. 等待 1–2 分钟

不要删除仓库、改成 Private 或随意修改仓库名，否则正式网址会失效或变化。

## 内容仍需确认

- 12 款产品的**正式型号名**
- 12 款产品各自的价格/参数
- 产品图片与型号的对应关系
- 是否需要给 12 款各做独立详情页
- WhatsApp `+86 188 6555 5579` 是否已开通（与微信同号）
- MOQ、交期、运输、质保：FAQ 中只写“确认后回复”，没有虚构具体政策

## 文件结构

```text
.
├── index.html
├── products.html
├── about.html
├── faq.html
├── contact.html
├── robots.txt
├── sitemap.xml
├── .nojekyll
├── README.md
└── assets/
    ├── css/styles.css       # 基础布局
    ├── css/atelier.css      # Atelier 视觉与首页/产品卡
    ├── favicon.svg
    ├── fonts/               # 旧版字体，当前未引用
    ├── products/            # pc-01..06 / bj-01..06
    └── img/                 # 首屏、系列、工厂、分享图
```

## 说明

- 没有联系表单：纯静态站没有后端；询盘直接进入 WhatsApp / 邮件。
- 没有追踪代码、分析工具或外部 CDN。
