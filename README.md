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
4. 图片建议：长宽比接近原图、**1600px 左右宽、白底、300KB 以内**
5. Commit changes

首页主图：`assets/img/hero-3d-desktop.jpg`（桌面）/ `assets/img/hero-3d-mobile.jpg`（手机）  
工厂图：`assets/img/factory-building.jpg`、`assembly-line.jpg`、`workshop.jpg`、`shaft-room.jpg`  
细节图：`assets/img/carbon-detail.jpg`、`joint-detail.jpg`
旧版首页图：`assets/img/hero-cues.jpg`（已不再被首页引用，可保留作备份）

### 改 WhatsApp / 邮箱 / 微信

- WhatsApp 号码：全站搜索 `8618865555579`
- 显示号码：搜索 `+86 188 6555 5579`
- 邮箱：搜索 `olivie.carbon.07@gmail.com`
- 产品详情页的 WhatsApp 预填文字也在对应 `.html` 文件中

改完后建议在手机上点一次 WhatsApp 按钮，确认号码能打开聊天窗口。

## 需要注意 / 上线前确认

这是首版静态站，以下内容是基于 PPT 产品目录生成的**可编辑占位内容**，正式发给客户前请逐项确认：

- **产品名称与英文文案**：Onyx、Crimson 等是为了区分外观风格起的系列名，不是 PPT 中已有的官方型号，请按你的实际型号命名修改。
- **参数**：10.5–12.9 mm 杆头、17.5–19.5 oz 重量、3/8 × 10 接牙、21.4 mm 接牙环、渐进/锥形锥度，来自 PPT 产品页；**58 in 标准长度**是常用行业默认值，需你确认。
- **MOQ、交期、运输、质保**：FAQ 中只写了“需确认”，没有虚构具体天数或政策。若有正式条款，请补充。
- **品牌英文名**：目前用 `M8nborn`（与 PPT 产品上的标识一致）和 `Shengtian Technology`（胜天科技音译）；如有正式英文名请统一替换。
- **图片**：首版产品图是从 PPT 中裁切的产品图，作为占位预览使用；建议上线前换成你的实拍图。若要“图片占位框”而不是实拍图，也可以直接删除产品图并按 README 示意替换。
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
    ├── favicon.svg
    ├── products/*.jpg
    └── img/*.jpg
```

## 说明

- 没有联系表单：静态站没有后端，表单需要服务器或第三方服务。现在询盘直接进入 WhatsApp / 邮件，零费用、无垃圾邮件风险。
- 如果以后需要“在网站里登录后台编辑”，需要接入 CMS 或后端，不再是纯静态免费方案。
- 所有页面都适配手机；移动端导航、FAQ 折叠均使用纯 HTML/CSS。
