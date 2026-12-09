<p align="center"><img src="icons/icon128.png" width="88" alt="FleaLens アイコン"></p>

<h1 align="center">FleaLens</h1>

<p align="center"><b>見ている中古品の相場を、韓国の 3 大フリマで一度に比較します。</b><br>
Daangn（タングン）、Bunjang（ポンゲジャント）、Joongna（チュンゴナラ）の相場を Chrome のサイドパネルに並べて表示します。</p>

<p align="center">
  <img alt="Chrome Manifest V3" src="https://img.shields.io/badge/Chrome-Manifest%20V3-4285F4?logo=googlechrome&logoColor=white">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-vanilla-F7DF1E?logo=javascript&logoColor=black">
  <img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind%20CSS-4-06B6D4?logo=tailwindcss&logoColor=white">
  <img alt="サーバーなし" src="https://img.shields.io/badge/server-none-2ea44f">
</p>

<p align="center"><a href="README.md">English</a> · <a href="README.ko.md">한국어</a> · <b>日本語</b> · <a href="README.zh-CN.md">简体中文</a></p>

<p align="center"><img src="docs/images/verdict.webp" width="860" alt="Daangn の商品ページ上の FleaLens サイドパネル：3 サイトの平均より 21% 高いという判定"></p>

## FleaLens について

韓国では同じ中古品が Daangn、Bunjang、Joongna に違う価格で出品されていることがよくあります。価格が妥当か確かめるには、3 つのサイトで検索して比べる必要があります。FleaLens はその検索を代わりに行い、結果を出品ページの横に表示します。

## 機能

| 機能 | 内容 |
|---|---|
| **自動検出** | Daangn、Bunjang、Joongna の商品ページと検索ページで商品名を読み取ります |
| **検索語の自動整形** | 商品名からブランド、モデル、仕様を抜き出して検索語を作ります |
| **相場の要約** | サイトごと、3 サイト全体の最安値、平均、最高値 |
| **価格の判定** | 表示中の価格を平均と比べ、安い・適正・高いを割合とともに表示します |
| **手動検索** | 商品ページを開かなくても、サイドパネルでキーワードを入れて比較できます |
| **結果のキャッシュ** | 同じ検索を繰り返さないよう、結果をメモリに 5 分間（最大 100 件）保持します |
| **テーマ** | ライト、ダーク、システム設定に従う |

<p align="center"><img src="docs/images/search.webp" width="860" alt="Daangn の検索結果と 3 サイトの相場要約"></p>

> 対応サイトが韓国のサービスのため、画面は韓国語です。

## プライバシー

FleaLens は独自のサーバーを持ちません。検索はブラウザから 3 つのサイトへ直接送られます。結果はメモリに 5 分間だけ保持し、保存するのはテーマ設定（`chrome.storage.local`）だけです。情報の収集や外部送信はしません。詳しくは[プライバシーポリシー](privacy-policy.html)（韓国語）をご覧ください。

| 権限 | 用途 |
|---|---|
| `sidePanel` | ページの横に比較結果を表示 |
| `tabs`, `scripting` | 開いているサイトのページから商品名を読み取る |
| `storage` | テーマ設定の保存 |
| Daangn、Bunjang、Joongna へのアクセス | この 3 サイトだけを検索 |

## ソースからインストール

1. このリポジトリをクローンするかダウンロードします。
2. `chrome://extensions` を開き、**デベロッパー モード**をオンにします。
3. **パッケージ化されていない拡張機能を読み込む**でリポジトリのフォルダーを選びます。
4. Daangn、Bunjang、Joongna の商品を開き、FleaLens のサイドパネルを開きます。

ビルド済みのスタイル `dist/output.css` が含まれています。スタイルを変更したときだけ再ビルドしてください。

```bash
npm install
npm run build:css
```

## 構成

| ファイル | 役割 |
|---|---|
| `content.js` | サイトのページを検出し、商品名と価格を抽出 |
| `background.js` | サービスワーカー。3 サイトの検索、価格の解析、結果のキャッシュ |
| `sidepanel.html`, `sidepanel.js` | 比較パネルと価格の判定 |
| `manifest.json` | Manifest V3 の設定と権限 |

FleaLens は Daangn、Bunjang、Joongna とは関係のない個人プロジェクトです。各サイトの画面構成が変わると、解析コードを更新するまで一部の検索が動かないことがあります。

## フィードバック

[Issue](https://github.com/j2khub/FleaLens/issues) でお知らせください。
