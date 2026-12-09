<p align="center"><img src="icons/icon128.png" width="88" alt="FleaLens 图标"></p>

<h1 align="center">FleaLens</h1>

<p align="center"><b>在正在浏览的页面上，一次比较韩国三大二手平台的行情。</b><br>
在 Chrome 侧边栏中并排显示 Daangn（胡萝卜）、Bunjang（闪电市场）和 Joongna（中古国度）的价格。</p>

<p align="center">
  <img alt="Chrome Manifest V3" src="https://img.shields.io/badge/Chrome-Manifest%20V3-4285F4?logo=googlechrome&logoColor=white">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-vanilla-F7DF1E?logo=javascript&logoColor=black">
  <img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind%20CSS-4-06B6D4?logo=tailwindcss&logoColor=white">
  <img alt="无服务器" src="https://img.shields.io/badge/server-none-2ea44f">
</p>

<p align="center"><a href="README.md">English</a> · <a href="README.ko.md">한국어</a> · <a href="README.ja.md">日本語</a> · <b>简体中文</b></p>

<p align="center"><img src="docs/images/verdict.webp" width="860" alt="Daangn 商品页上的 FleaLens 侧边栏：价格比三大平台均价高 21%"></p>

## 为什么做 FleaLens

在韩国，同一件二手商品常常以不同价格同时出现在 Daangn、Bunjang 和 Joongna 上。想判断价格是否合理，就得分别搜索三个网站再自己比较。FleaLens 替你完成这些搜索，并把结果显示在商品旁边。

## 功能

| 功能 | 说明 |
|---|---|
| **自动识别** | 在 Daangn、Bunjang、Joongna 的商品页和搜索页读取商品名称 |
| **智能关键词** | 从商品标题中提取品牌、型号和规格，生成搜索词 |
| **行情汇总** | 各平台及三个平台合计的最低价、平均价和最高价 |
| **价格判定** | 将当前商品价格与均价比较，显示便宜、合理或偏贵及百分比 |
| **手动搜索** | 不打开商品页，也可以在侧边栏输入关键词比较 |
| **结果缓存** | 结果在内存中保留 5 分钟（最多 100 条），避免重复请求 |
| **主题** | 浅色、深色或跟随系统 |

<p align="center"><img src="docs/images/search.webp" width="860" alt="Daangn 搜索结果与三大平台行情汇总"></p>

> 由于支持的平台都是韩国服务，界面语言为韩语。

## 隐私

FleaLens 没有自己的服务器。搜索请求由浏览器直接发往三个平台。结果只在内存中保留 5 分钟，唯一保存的是主题设置（`chrome.storage.local`）。不收集、不向其他地方发送任何信息。详见[隐私政策](privacy-policy.html)（韩语）。

| 权限 | 用途 |
|---|---|
| `sidePanel` | 在页面旁显示比较结果 |
| `tabs`, `scripting` | 从当前打开的平台页面读取商品名称 |
| `storage` | 保存主题设置 |
| 访问 Daangn、Bunjang、Joongna | 只搜索这三个网站 |

## 从源码安装

1. 克隆或下载本仓库。
2. 打开 `chrome://extensions`，开启**开发者模式**。
3. 点击**加载已解压的扩展程序**，选择仓库文件夹。
4. 打开 Daangn、Bunjang 或 Joongna 上的商品，再打开 FleaLens 侧边栏。

仓库已包含编译好的样式文件 `dist/output.css`。只有修改样式时才需要重新构建：

```bash
npm install
npm run build:css
```

## 项目结构

| 文件 | 作用 |
|---|---|
| `content.js` | 识别平台页面，提取商品名称和价格 |
| `background.js` | Service Worker。搜索三个平台、解析价格、缓存结果 |
| `sidepanel.html`, `sidepanel.js` | 比较面板和价格判定 |
| `manifest.json` | Manifest V3 配置与权限 |

FleaLens 是个人项目，与 Daangn、Bunjang、Joongna 没有任何关系。平台页面结构变化后，在解析代码更新之前，部分搜索可能无法使用。

## 反馈

请提交 [Issue](https://github.com/j2khub/FleaLens/issues)。
