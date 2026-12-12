# SHENGTIAN // M8 — Atelier 官网

纯 HTML + CSS 的静态外贸台球杆网站，共 **4 个页面**，无 JavaScript、无后台、无付费依赖。

**正式网址：** <https://oliviazhang387.github.io/m8nborn-cues/>

视觉方向：**Atelier（黑 + 象牙白 + 香槟金）**。深色页头、衬线大标题、大量留白、细线分隔。

## 页面

| 页面 | 文件 |
|---|---|
| COLLECTION（网站首页） | `index.html` |
| FACTORY | `about.html` |
| FAQ | `faq.html` |
| CONTACT | `contact.html` |

- 旧 `products.html` 现在是一个跳转页，会回到 `index.html`。
- 原首页（`Made for the long line.` / `CARBON CUE SYSTEMS · CHINA`）已删除，现在打开官网直接进入 COLLECTION。
- TECHNOLOGY 页面已于 2026-12-11 删除。

## 固定结构

- 顶部深色导航固定。
- 细系列栏固定：`01 Playing / 02 Break & jump / 03 Shafts / 04 Extensions`。
- COLLECTION、FACTORY、CONTACT 顶部统一使用 `assets/img/cover-shengtian-desktop.jpg` 球杆背景图。
- FAQ 顶部保持纯深色。

## 产品结构

### 01 / Playing cues（打杆）

**12 款**，代码 `PC-01` — `PC-12`，暂名 `Playing Cue 01–12`。  
图片：`assets/products/pc-01.jpg` — `pc-12.jpg`，按顺序排列；原第三款重复图已删除并重新编号。

### 02 / Break & jump cues（冲跳杆）

**8 款**，代码 `BJ-01` — `BJ-08`，暂名 `Break/Jump 01–08`。  
图片：`assets/products/bj-01.jpg` — `bj-08.jpg`。

### 03 / 04 — Shafts & extensions

前支和加长把合并在同一个区块。

**前支（4 张分类图，碳纤 / 木纤）：**

- `assets/img/shaft-carbon-lineup.jpg`
- `assets/img/shaft-wood-trio.jpg`
- `assets/img/shaft-carbon-four.jpg`
- `assets/img/shaft-wood-detail.jpg`

**全碳加长把（2 张分类图）：**

- `assets/img/extension-carbon-eight.jpg`
- `assets/img/extension-carbon-circle.jpg`

### Full range

COLLECTION 页最后是 **The M8 family** 全系列图，使用 `assets/img/tech-range.jpg`。

共 **29 款成品**：21 款打杆 + 8 款冲跳杆；前支和加长把为分类展示。没有独立产品详情页，产品卡片的 **Inquire** 进入 CONTACT。

## COLLECTION 页面结构

1. 顶部整幅球杆背景 + `Four categories. One standard.`
2. Series 01 / Black：7 张黑杆产品卡
3. Series 01 / Colour：14 张彩色打杆产品卡
3. Series 02 / Break & jump：8 张产品卡
4. Series 03 + 04：Shafts & extensions，前支 4 图 + 全碳加长把 2 图
5. Full range：The M8 family
6. 页脚

已移除：旧首页 hero、参数配置器、技术数据区、荧光绿网格、Additional finishes 画廊。

## 文件结构

```text
.
├── index.html              # COLLECTION（首页）
├── products.html           # 旧地址跳转页
├── about.html
├── faq.html
├── contact.html
├── robots.txt
├── sitemap.xml             # 4 个正式页面
├── .nojekyll
├── README.md
└── assets/
    ├── css/styles.css
    ├── css/atelier.css
    ├── favicon.svg
    ├── products/           # pc-01..13 / bj-01..08
    └── img/                # 顶部图、系列图、前支/加长把图、全系列图
```

## 待确认

- 21 款打杆（7 黑 + 14 彩）、8 款冲跳杆的正式型号名
- 各款价格 / 参数
- 前支、加长把的具体型号与规格
- 新的全系列图（如有）
- WhatsApp `+86 188 6555 5579` 是否与微信同号
- MOQ、交期、运输、质保等具体政策

## 部署

本目录是网站根目录；GitHub Pages 从 `main` 分支根目录发布。  
`products.html` 只是旧地址跳转，正式首页是 `index.html`。

## COLLECTION 顶部 Banner

- 桌面：`assets/img/collection-banner-desktop.jpg`
- 手机：`assets/img/collection-banner-mobile.jpg`
- 原图中心圆形 Logo 区的拼写错误已清理，替换为 SHENGTIAN / M8 品牌圆章；手机端使用独立竖版构图。
- 说明：这一版只改 4 页线上站的 COLLECTION 顶部，25 页改版草稿仍暂停，未发布。
