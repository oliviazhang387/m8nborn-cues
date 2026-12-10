# M8nborn 外贸台球杆官网

纯 HTML + CSS 的静态展示站，共 **15 个页面**，无 JavaScript、无框架、无付费依赖。可直接双击 `index.html` 预览。

**正式网址：** <https://oliviazhang387.github.io/m8nborn-cues/>  
**GitHub 仓库：** <https://github.com/oliviazhang387/m8nborn-cues>  
**在线修改：** 打开仓库 → 点进文件 → 右上角铅笔；或按 `.` 进入 github.dev 批量编辑。

## 页面结构

| 页面 | 文件 | 用途 |
|---|---|---|
| 首页 | `index.html` | 品牌介绍、主打碳纤维球杆、系列预览、工厂实力 |
| 产品总览 | `products.html` | 9 款 M8 系列球杆 |
| 产品详情 ×9 | `product-onyx.html` 等 | 参数、图片、WhatsApp 询盘 |
| 碳纤维技术 | `technology.html` | 碳纤维、接牙、锥度、参数平台 |
| 工厂介绍 | `about.html` | 胜天科技工厂、流程、OEM/贴牌能力 |
| 常见问题 | `faq.html` | 样品、定制、MOQ、交期、运输 |
| 联系页 | `contact.html` | WhatsApp 一键询盘、邮件、微信 |

产品详情页对应：Onyx、Crimson、Emerald、Azure、Amethyst、Amber、Blush、Ivory、Carbon。

## 2026-12-06 产品图片更新

已把新提供的白底产品图整理并接入网站：

- 9 款主线产品主图已替换为竖版白底图，统一为 **1200 × 1600（3:4）** 画布
- 产品页新增 **9 张 Additional finishes / 更多饰面** 参考图，展示在 9 款主产品之后
- 重复图片未重复上传
- 原图仍保留在工作区备份，不放进公开仓库

产品图对应关系：

| 页面型号 | 图片文件 | 对应原图 |
|---|---|---|
| M8-C01 Onyx | `m8-c01.jpg` | 黑底象牙色点纹 / gold crest |
| M8-C02 Crimson | `m8-c02.jpg` | 黑底红色点纹 |
| M8-C03 Emerald | `m8-c03.jpg` | 黑底绿色点纹 |
| M8-C04 Azure | `m8-c04.jpg` | 深蓝后把 |
| M8-C05 Amethyst | `m8-c05.jpg` | 深紫后把 |
| M8-C06 Amber | `m8-c06.jpg` | 金色后把 |
| M8-C07 Blush | `m8-c07.jpg` | 粉色后把 |
| M8-C08 Ivory | `m8-c08.jpg` | 白色后把 |
| M8-C09 Carbon | `m8-c09.jpg` | 黑色碳纤后把 |

另 9 张为 `finish-01.jpg` 到 `finish-09.jpg`，作为**饰面参考图**展示，不单独建产品详情页，也不代表独立 SKU。  
如果其中某张其实是正式型号，请把型号、参数和名称给我，我可以把它升级成独立产品页。

## 2026-12-10 首页封面

首页换成了参考图片气质重新设计的 SHENGTIAN 封面：

- 借鉴的是**构图、字号层级、品牌签名式标题、底部标语**，不是直接使用参考图里的照片、球杆、名人签名或 Hall of Fame 戒指
- 主视觉使用你提供的 3D 球杆图，并合成了深蓝/虹彩质感背景
- 标题：**Shengtian**（自托管 Great Vibes 字体，SIL OFL 授权）
- 副标题：`M8NBORN / CARBON CUE SYSTEMS`
- 底部标语：`THE CRAFT CONTINUES.`
- 首页隐藏了悬浮 WhatsApp 按钮，避免挡住封面标语
- 社交分享图 `assets/img/og-cover.jpg` 也同步换成这套封面

文件：

- 桌面封面：`assets/img/cover-shengtian-desktop.jpg`
- 手机封面：`assets/img/cover-shengtian-mobile.jpg`
- 字体：`assets/fonts/great-vibes.woff2`
- 字体授权：`assets/fonts/OFL.txt`

页头品牌已改为 **`Shengtian`**，不再显示 `M8nborn`；`M8nborn` 仍作为产品系列名出现在页脚、封面副标题和产品文案中。  
如果要把页脚和全部 SEO 标题也统一成 `SHENGTIAN`，可以继续统一替换。

## 本地预览

最简单：直接双击 `index.html`。

如果浏览器限制本地文件，可在本目录运行：

```bash
python3 -m http.server 8080
```

然后打开 `http://localhost:8080/`。

## 上线到 GitHub Pages

免费 GitHub Pages 需要一个 GitHub 账号，并发布为 **Public（公开）仓库**。注册和登录必须由你本人完成，不要把账号密码交给任何人。

网站已经上线（2026-12-05）：

```text
https://oliviazhang387.github.io/m8nborn-cues/
```

如果以后需要重新部署或迁移到另一个账号，步骤是：

1. 登录 <https://github.com>，打开 <https://github.com/new>。
2. Repository name 填 `m8nborn-cues`，选择 **Public**，不要勾选 “Add a README file”，点击 **Create repository**。
3. 把本文件夹内的所有文件上传到仓库根目录（不要只上传外层文件夹）。
4. 打开仓库的 **Settings → Pages**：
   - Source 选择 **Deploy from a branch**
   - Branch 选择 **main**，目录选择 **/(root)**
   - 点击 **Save**
5. 等待约 1–2 分钟，网址为：

```text
https://oliviazhang387.github.io/m8nborn-cues/
```

日常修改不需要重新部署：直接在 GitHub 网页提交后，Pages 会自动更新。

> 根目录下的 `.nojekyll`、`robots.txt`、`assets/` 都要一起上传，否则图片或页面可能打不开。

## 上线后如何“在网址内修改”

GitHub Pages 没有网站后台，所以不能像 WordPress 一样在正式网址里编辑。但你可以直接在 GitHub 网页上改，改完自动更新。

### 改文字 / 参数 / 价格提示

1. 打开 <https://github.com/oliviazhang387/m8nborn-cues>
2. 点进要修改的 `.html` 文件
3. 点右上角铅笔图标 **Edit this file**
4. 修改后点 **Commit changes**

页面会在 1–2 分钟内自动更新。

### 批量替换（例如换 WhatsApp 号码）

1. 打开 <https://github.dev/oliviazhang387/m8nborn-cues>，会自动进入在线编辑器
2. 按 `Cmd + Shift + F`（Mac）或 `Ctrl + Shift + F`（Windows）全局搜索
3. 搜索旧号码，点 Replace All 批量替换
4. 左侧 Source Control 中提交修改

### 换产品图

1. 进入 `assets/products/`
2. 点 **Add file → Upload files**
3. 上传同名图片覆盖原图（例如 `m8-c01.jpg`）
4. 产品图现在是 **3:4 竖版、1200 × 1600、白底**；保持这个比例最省事
5. 图片建议 **300KB 以内**，白底或纯色浅底
6. Commit changes

- 9 款主产品图：`m8-c01.jpg` 到 `m8-c09.jpg`
- 9 张更多饰面：`finish-01.jpg` 到 `finish-09.jpg`
- 首页旗舰区也使用 `m8-c01.jpg`，替换时请注意会同步更新

首页封面：`assets/img/cover-shengtian-desktop.jpg`（桌面）/ `assets/img/cover-shengtian-mobile.jpg`（手机）  
工厂图：`assets/img/factory-building.jpg`、`assembly-line.jpg`、`workshop.jpg`、`shaft-room.jpg`  
细节图：`assets/img/carbon-detail.jpg`、`joint-detail.jpg`
旧版首页图：`assets/img/hero-cues.jpg`、`hero-3d-desktop.jpg`、`hero-3d-mobile.jpg`（已不再被首页引用，可保留作备份）

### 改 WhatsApp / 邮箱 / 微信

- WhatsApp 号码：全站搜索 `8618865555579`
- 显示号码：搜索 `+86 188 6555 5579`
- 邮箱：搜索 `olivie.carbon.07@gmail.com`
- 产品详情页的 WhatsApp 预填文字也在对应 `.html` 文件中

改完后建议在手机上点一次 WhatsApp 按钮，确认号码能打开聊天窗口。

## 需要注意 / 上线前确认

以下内容仍需要你确认，正式发给客户前请逐项核对：

- **产品名称与英文文案**：Onyx、Crimson 等是为了区分外观风格起的系列名，不是 PPT 中已有的官方型号，请按你的实际型号命名修改。
- **参数**：10.5–12.9 mm 杆头、17.5–19.5 oz 重量、3/8 × 10 接牙、21.4 mm 接牙环、渐进/锥形锥度，来自 PPT 产品页；**58 in 标准长度**是常用行业默认值，需你确认。
- **MOQ、交期、运输、质保**：FAQ 中只写了“需确认”，没有虚构具体天数或政策。若有正式条款，请补充。
- **品牌英文名**：目前用 `M8nborn`（与 PPT 产品上的标识一致）和 `Shengtian Technology`（胜天科技音译）；如有正式英文名请统一替换。
- **产品图片**：已用 2026-12-06 提供的白底图替换 9 款主图，并增加 9 张 Additional finishes 参考图。图片按颜色/外观对应到现有 9 个系列名，若与实际型号不一致，请告诉我映射关系，我改文件名和页面即可。Additional finishes 目前不是独立 SKU，也没有独立详情页。
- **WhatsApp**：使用的是 PPT 上的 `+86 188 6555 5579`（与微信同号）。请确认该号码已开通 WhatsApp，否则国外客户点击会提示号码未注册。
- **联系方式**：邮箱 `olivie.carbon.07@gmail.com` 来自 PPT；没有写工厂地址和具体营业时间，避免信息不实。

## 文件结构

```text
.
├── index.html
├── products.html
├── product-onyx.html
├── product-crimson.html
├── product-emerald.html
├── product-azure.html
├── product-amethyst.html
├── product-amber.html
├── product-blush.html
├── product-ivory.html
├── product-carbon.html
├── technology.html
├── about.html
├── faq.html
├── contact.html
├── robots.txt
├── sitemap.xml
├── .nojekyll
├── README.md
└── assets/
    ├── css/styles.css
    ├── fonts/great-vibes.woff2
    ├── fonts/OFL.txt
    ├── favicon.svg
    ├── products/m8-c01.jpg ... m8-c09.jpg
    ├── products/finish-01.jpg ... finish-09.jpg
    └── img/*.jpg
```

## 说明

- 没有联系表单：静态站没有后端，表单需要服务器或第三方服务。现在询盘直接进入 WhatsApp / 邮件，零费用、无垃圾邮件风险。
- 如果以后需要“在网站里登录后台编辑”，需要接入 CMS 或后端，不再是纯静态免费方案。
- 所有页面都适配手机；移动端导航、FAQ 折叠均使用纯 HTML/CSS。
