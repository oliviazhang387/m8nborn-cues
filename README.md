# SHENGTIAN // M8 — Carbon Lab 官网

纯 HTML + CSS 的静态外贸台球杆网站，当前共 **5 个页面**，无 JavaScript、无后台、无付费依赖。视觉方向为 **Carbon Lab**：黑底、酸性荧光绿、技术网格、等宽数据标签和参数配置器。

**正式网址：** <https://oliviazhang387.github.io/m8nborn-cues/>  
**GitHub 仓库：** <https://github.com/oliviazhang387/m8nborn-cues>

## 当前页面

| 页面 | 文件 |
|---|---|
| 首页 | `index.html` |
| COLLECTION 产品总览 | `products.html` |
| 工厂介绍 | `about.html` |
| FAQ | `faq.html` |
| 联系页 | `contact.html` |

> 2026-12-11：TECHNOLOGY 页面及导航入口已按要求删除；原 `technology.html` 只在本地备份，不在线上。首页的技术说明区块保留，CTA 改为联系页。

产品不再拆独立详情页：12 款产品都展示在 `products.html`，每张卡片点击 **Ask about this cue** 进入联系页。后续需要独立详情页可以再补。

## 当前产品结构

### Series 01 / Playing cues（打杆系列）

6 款，代码 `PC-01` — `PC-06`，名称暂为 `Playing Cue 01–06`。  
图片：`assets/products/pc-01.jpg` — `pc-06.jpg`（1200 × 1600）。

### Series 02 / Break & jump cues（冲跳杆系列）

6 款，代码 `BJ-01` — `BJ-06`，名称暂为 `Break/Jump 01–06`。  
图片：`assets/products/bj-01.jpg` — `bj-06.jpg`（1200 × 1600）。

冲跳杆参数没有虚构，卡片上先写：

```text
Break / jump · Carbon platform · Built to order
```

### Additional finishes

`products.html` 底部保留了 9 张饰面参考图（`finish-01.jpg` — `finish-09.jpg`），只作为定制饰面参考，不是独立型号。

> 2026-12-10 已按要求删除原有 9 款 M8 Signature（Onyx / Crimson / Emerald / Azure / Amethyst / Amber / Blush / Ivory / Carbon）及其独立详情页、Sitemap 条目和主图。旧页面备份只在本地 `research/legacy-m8-20261210`，不在线上仓库。

## 首页现在的结构

1. Carbon Lab 主视觉：M8 / CARBON / SYSTEM
2. 工厂介绍 + 12 款核心型号数据
3. 参数配置器（纯 CSS）
4. Series 01 打杆系列介绍
5. Two series / 产品预览
6. 碳纤维技术
7. 工厂实拍
8. 询盘 CTA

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
- 页头品牌：`SHENGTIAN // M8`
- 打杆卡片：`PC-01` 或 `Playing Cue 01`
- 冲跳杆卡片：`BJ-01` 或 `Break/Jump 01`

### 改/加产品卡片

打开 `products.html`，搜索 `id="playing-cues"` 或 `id="break-jump"`。  
每张卡是一个：

```html
<a class="product-card series-card" href="contact.html">
  ...
</a>
```

复制一整段，替换：

- 图片文件名
- `PC-01` / `BJ-01` 代码
- 产品名称
- 饰面描述
- `product-index` 编号

图片放到 `assets/products/`，建议 **1200 × 1600、3:4、白底、单张 < 300KB**。

### 换图

- 打杆：`assets/products/pc-01.jpg` — `pc-06.jpg`
- 冲跳杆：`assets/products/bj-01.jpg` — `bj-06.jpg`
- 饰面参考：`finish-01.jpg` — `finish-09.jpg`
- 首页主视觉：`assets/img/cover-shengtian-desktop.jpg` / `cover-shengtian-mobile.jpg`
- 技术页全系列图：`assets/img/tech-range.jpg`

替换同名文件即可，不需要改 HTML。

### 改参数配置器

文件：`index.html` 的 `<section class="lab-build" id="build">`。

- 每个可选项是 `radio + label`
- 右侧 Build Sheet 使用纯 CSS `:has()` 联动
- 改数值时，要同时改 input/label、`data-tip` / `data-weight` / `data-taper`，以及 `assets/css/carbon-lab.css` 中对应的 `:has()` 选择器

如果只改产品参数表、不改配置器，就不用碰 CSS。

### 改颜色

主要颜色在 `assets/css/carbon-lab.css` 顶部的 `.theme-lab`：

- `--lab-bg`：背景黑
- `--lab-acid`：荧光绿
- `--lab-ink`：浅色文字
- `--lab-muted`：次要文字

修改 CSS 后，如果浏览器还用旧样式，把 HTML 头部的 `carbon-lab.css?v=...` 版本号改一下。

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
- 12 款产品各自的价格/参数（现在打杆用 M8 平台参数，冲跳杆只写 Built to order）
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
    ├── css/styles.css
    ├── css/carbon-lab.css
    ├── favicon.svg
    ├── fonts/                # 旧版封面字体，当前主题不引用
    ├── products/             # pc-01..06 / bj-01..06 / finish-01..09
    └── img/                  # 首页/工厂/细节/分享图
```

## 说明

- 没有联系表单：纯静态站没有后端；询盘直接进入 WhatsApp / 邮件。
- 没有追踪代码、分析工具或外部 CDN。
