# SHENGTIAN // M8 — Carbon Lab 官网

纯 HTML + CSS 的静态外贸台球杆网站，共 **15 个页面**，无 JavaScript、无后台、无付费依赖。视觉方向为 **Carbon Lab（碳纤实验室）**：黑底、酸性荧光绿、技术网格、等宽数据标签和参数配置器。

**正式网址：** <https://oliviazhang387.github.io/m8nborn-cues/>  
**GitHub 仓库：** <https://github.com/oliviazhang387/m8nborn-cues>

## 页面结构

| 页面 | 文件 |
|---|---|
| 首页 | `index.html` |
| 产品总览 | `products.html` |
| 9 个产品详情 | `product-onyx.html`、`product-crimson.html`、`product-emerald.html`、`product-azure.html`、`product-amethyst.html`、`product-amber.html`、`product-blush.html`、`product-ivory.html`、`product-carbon.html` |
| 碳纤维技术 | `technology.html` |
| 工厂介绍 | `about.html` |
| FAQ | `faq.html` |
| 联系页 | `contact.html` |

## 这次 Carbon Lab 改了什么

- 页头品牌：`SHENGTIAN // M8`，不再出现 M8nborn
- 首页：技术网格主视觉、超大字 M8 / CARBON / SYSTEM、参数读数、十字准星
- 新增纯 CSS 的 **M8 参数配置器**：选择杆头直径、重量、锥度，右侧 Build Sheet 会实时显示所选组合
- 全站改为深色技术风，产品图保留在浅色图框中，形成对比
- 产品页、详情页、技术页、工厂页、FAQ、联系页统一重做
- 产品图仍是 **1200 × 1600（3:4）** 白底图；产品列表新增 9 张 Additional finishes 参考图
- 网站不引用任何外部字体、图片或第三方 JS

> 参考封面只借鉴了构图和品牌气质；没有使用 Shane Van Boening 的照片、签名、名人戒指或原始球杆图。

## 怎么在 GitHub 网页上修改

### 改文字

1. 打开 <https://github.com/oliviazhang387/m8nborn-cues>
2. 点进要改的 `.html` 文件，例如 `index.html`
3. 右上角铅笔 **Edit this file**
4. 修改后点 **Commit changes**
5. 等 1–2 分钟，页面自动更新

### 批量改（推荐）

打开 <https://github.dev/oliviazhang387/m8nborn-cues>，按 `Cmd + Shift + F` 全局搜索，改完提交。

- 改 WhatsApp 号码：搜索 `8618865555579`
- 改显示号码：搜索 `+86 188 6555 5579`
- 改邮箱：搜索 `olivie.carbon.07@gmail.com`
- 页头/页脚品牌：搜索 `SHENGTIAN//M8` 或 `SHENGTIAN <span class="brand-slash">//</span> M8`

### 改首页主视觉

文件：`index.html` 里的 `<section class="lab-hero">`。  
背景图：

- `assets/img/cover-shengtian-desktop.jpg`（桌面）
- `assets/img/cover-shengtian-mobile.jpg`（手机）

这两个文件名是早期留下的，现在用于 Carbon Lab 首屏。替换同名图片即可；建议横图 2048px 宽、白底/暗底都可以。

### 改参数配置器

文件：`index.html` 里的 `<section class="lab-build" id="build">`。

- 每个可选项是一个 `radio + label`
- 右侧 Build Sheet 的默认值通过 `checked` 控制
- 选中项与汇总值之间的联动在 `assets/css/carbon-lab.css` 里，用了纯 CSS `:has()`；替换数值时，需要同时改 input/label、`data-tip`/`data-weight`/`data-taper` 和 CSS 里的 `:has()` 选择器

如果你只改产品参数表、不改配置器，就不用碰 CSS。

### 换产品图

进入 `assets/products/`，上传同名图片覆盖：

- 主线：`m8-c01.jpg` 到 `m8-c09.jpg`
- 更多饰面：`finish-01.jpg` 到 `finish-09.jpg`

建议：**1200 × 1600、3:4、白底、单张 < 300KB**。替换后产品卡片和详情页会一起更新。

### 改颜色

主要颜色集中在这里：

- `assets/css/carbon-lab.css` 顶部的 `.theme-lab` 变量
- `--lab-bg`：背景黑
- `--lab-acid`：荧光绿
- `--lab-ink`：浅色文字
- 修改 CSS 后，如果看到浏览器用旧样式，把 HTML 头部的 `carbon-lab.css?v=...` 版本号改一下即可

## 上线状态

网站当前发布在 GitHub Pages：

```text
https://oliviazhang387.github.io/m8nborn-cues/
```

日常修改直接在 GitHub 提交后会自动更新，不需要重新部署。

如果以后要迁移到别的 GitHub 账号：

1. 新建 Public 仓库 `m8nborn-cues`
2. 把本目录所有文件上传到仓库根目录
3. Settings → Pages → Deploy from a branch → `main` → `/(root)` → Save
4. 等待 1–2 分钟

不要删除仓库、改成 Private 或随意修改仓库名，否则正式网址会失效或变化。

## 打杆系列（2026-12-10 新增）

- COLLECTION 页最前面新增 **Series 01 / Playing cues（打杆系列）**，共 6 款
- 图片：`assets/products/pc-01.jpg` 到 `pc-06.jpg`，1200 × 1600
- 卡片代码：`PC-01` 到 `PC-06`；“Playing Cue 01–06”是临时名称，正式型号名可直接改 HTML
- 这 6 张卡片目前点击进入联系页，没有单独详情页；需要独立详情页可以再补
- 原有 9 款仍保留在下方 **M8 Signature / Nine finishes**，没有删除
- 冲跳杆系列已加入 Series 02（见下一节）

## 冲跳杆系列（2026-12-10 新增）

- COLLECTION 页已加入 **Series 02 / Break & jump cues（冲跳杆系列）**，共 6 款
- 图片：`assets/products/bj-01.jpg` 到 `bj-06.jpg`，1200 × 1600
- 卡片代码：`BJ-01` 到 `BJ-06`；“Break/Jump 01–06”是临时名称
- 这 6 张卡片目前点击进入联系页，没有单独详情页
- 现在页面顺序：Series 01 打杆 → Series 02 冲跳杆 → M8 Signature 原有九款 → Additional finishes
- 如果你只想保留两个系列、把原有 M8 Signature 九款收起来或移到单独页面，告诉我

## 内容仍在占位 / 需确认

- **产品名称和文案**：Onyx、Crimson 等是按外观区分的系列名，需按你的正式型号核对
- **参数**：10.5–12.9 mm 杆头、17.5–19.5 oz、3/8 × 10 接牙、21.4 mm 接牙环，来自原 PPT；**58 in 标准长度** 是行业常用默认值，需确认
- **图片与型号映射**：目前按颜色/外观将图片对应到 9 个系列名；如对应关系不对，改文件名或告诉我
- **Additional finishes**：是饰面参考，不是独立 SKU，也没有独立详情页；需要升级为正式型号时补名称和参数
- **WhatsApp**：使用 `+86 188 6555 5579`（与微信同号），请用手机确认已开通 WhatsApp
- **MOQ、交期、运输、质保**：FAQ 中只写“确认后回复”，没有虚构具体政策

## 文件结构

```text
.
├── index.html
├── products.html
├── product-*.html ×9
├── technology.html
├── about.html
├── faq.html
├── contact.html
├── robots.txt
├── sitemap.xml
├── .nojekyll
├── README.md
└── assets/
    ├── css/styles.css        # 基础布局与旧组件
    ├── css/carbon-lab.css    # Carbon Lab 主题与配置器
    ├── favicon.svg
    ├── fonts/                # 旧版封面字体（当前主题不引用，可删）
    ├── products/             # 9 款产品图 + 9 张饰面参考图
    └── img/                  # 首页/工厂/细节/分享图
```

## 说明

- 没有联系表单：纯静态站没有后端；询盘直接进入 WhatsApp / 邮件，零费用、无垃圾邮件风险。
- 如果要“在正式网址里登录后台编辑”，需要 CMS 或后端，不再是纯静态方案。
- 本次改版没有加入追踪代码、分析工具或外部 CDN。
