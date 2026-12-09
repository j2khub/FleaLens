<p align="center"><img src="icons/icon128.png" width="88" alt="FleaLens icon"></p>

<h1 align="center">FleaLens</h1>

<p align="center"><b>Compare secondhand prices across Korea's three big marketplaces from the page you are already on.</b><br>
Daangn, Bunjang and Joongna side by side, in a Chrome side panel.</p>

<p align="center">
  <img alt="Chrome Manifest V3" src="https://img.shields.io/badge/Chrome-Manifest%20V3-4285F4?logo=googlechrome&logoColor=white">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-vanilla-F7DF1E?logo=javascript&logoColor=black">
  <img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind%20CSS-4-06B6D4?logo=tailwindcss&logoColor=white">
  <img alt="No server" src="https://img.shields.io/badge/server-none-2ea44f">
</p>

<p align="center"><b>English</b> · <a href="README.ko.md">한국어</a> · <a href="README.ja.md">日本語</a> · <a href="README.zh-CN.md">简体中文</a></p>

<p align="center"><img src="docs/images/verdict.webp" width="860" alt="FleaLens side panel on a Daangn item page: the price is 21% above the average across Daangn, Bunjang and Joongna"></p>

## Why FleaLens

In Korea the same used item is often listed on Daangn, Bunjang and Joongna at very different prices. Checking whether a price is fair means three searches and some mental math. FleaLens does the searches for you and shows the answer next to the listing.

## Features

| Feature | What it does |
|---|---|
| **Automatic detection** | Opens on Daangn, Bunjang and Joongna item and search pages and reads the item name |
| **Smart keywords** | Builds a clean search phrase from the brand, model and specs in the listing title |
| **Price summary** | Lowest, average and highest price for each marketplace and for all three together |
| **Price verdict** | Compares the current listing with the average: cheap, fair or expensive, with the percentage |
| **Manual search** | Type any keyword in the side panel to compare without opening a listing |
| **Request cache** | Results are kept in memory for 5 minutes (up to 100 entries) so the same query is not sent twice |
| **Themes** | Light, dark or follow the system |

<p align="center"><img src="docs/images/search.webp" width="860" alt="Search results on Daangn with the FleaLens price summary for all three marketplaces"></p>

> The interface is in Korean because the supported marketplaces are Korean.

## Privacy

FleaLens has no server of its own. Searches go from your browser straight to the three marketplaces. Results are cached in memory for 5 minutes, and the only thing saved is your theme choice in `chrome.storage.local`. Nothing is collected or sent anywhere else. See the [privacy policy](privacy-policy.html).

| Permission | Why |
|---|---|
| `sidePanel` | Shows the comparison next to the page |
| `tabs`, `scripting` | Reads the item name from the current marketplace page |
| `storage` | Saves your theme choice |
| Host access to Daangn, Bunjang, Joongna | Searches those three sites only |

## Install from source

1. Clone or download this repository.
2. Open `chrome://extensions` and turn on **Developer mode**.
3. Click **Load unpacked** and select the repository folder.
4. Visit an item on Daangn, Bunjang or Joongna and open the FleaLens side panel.

The compiled stylesheet `dist/output.css` is included. Rebuild it only if you change the styles:

```bash
npm install
npm run build:css
```

## How it is built

| File | Role |
|---|---|
| `content.js` | Detects marketplace pages and extracts the item name and price |
| `background.js` | Service worker. Searches the three marketplaces, parses prices, caches results |
| `sidepanel.html`, `sidepanel.js` | The comparison panel and the price verdict |
| `manifest.json` | Manifest V3 configuration and permissions |

FleaLens is not affiliated with Daangn, Bunjang or Joongna. Marketplace pages change from time to time, so a site update can break a search until the parser is updated.

## Feedback

Please open an [issue](https://github.com/j2khub/FleaLens/issues).
