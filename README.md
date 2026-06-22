# 🛡️ 職場霸凌風險分析系統

> 主管會議溝通守護工具 — 依據《職業安全衛生法》2026年職場霸凌防治專章，以 AI 分析會議語句風險，協助主管提早預防霸凌行為。

[![GitHub Pages](https://img.shields.io/badge/Demo-GitHub%20Pages-blue?logo=github)](https://YOUR_USERNAME.github.io/workplace-bullying-guard/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![PWA Ready](https://img.shields.io/badge/PWA-Ready-green?logo=pwa)](https://YOUR_USERNAME.github.io/workplace-bullying-guard/)

---

## 📌 背景

2025年12月，立法院三讀通過《職業安全衛生法》修正案，新增**職場霸凌防治專章**，並於 **2026年7月1日** 正式施行。

新法明確定義職場霸凌行為、要求雇主訂定防治措施，違反者最高罰鍰 **450萬元**。

然而，霸凌的調查曠日廢時，且往往需要大量佐證才能認定。本工具的目標是：

> **讓主管在每次會議後，透過 AI 提前自我審視，降低無意間落入霸凌風險區的機率。**

---

## ✨ 功能特色

| 功能 | 說明 |
|------|------|
| 🎙️ 會議錄音 | 即時語音轉文字（支援 zh-TW，Chrome/Edge） |
| ✏️ 文字輸入 | 貼入逐字稿或會議摘要 |
| 🤖 AI 風險分析 | 依職安法五大樣態逐句評估，給出高/中/低風險評分 |
| 🚨 語句標記 | 標記風險語句並說明原因 |
| 💡 改善建議 | 針對每句風險語句提供替代表達方式 |
| ✅ 正向回饋 | 標記會議中良好的溝通亮點 |
| 📊 趨勢追蹤 | 儲存歷次分析，觀察溝通模式改善情形 |
| 📵 離線支援 | PWA 架構，可安裝至手機桌面，離線查閱法條 |
| ⚖️ 法條參考 | 內建職安法相關條文與五大行為樣態說明 |

---

## 🚀 快速開始

### 線上使用（GitHub Pages）

1. 開啟 [線上版](https://YOUR_USERNAME.github.io/workplace-bullying-guard/)
2. 至「⚙️ 設定」輸入 OpenAI API Key
3. 開始分析會議內容

### 安裝到手機

在 Android Chrome 開啟網頁後，點選瀏覽器選單 → 「**加入主畫面**」即可安裝為 App。

iOS Safari 請點選「分享」→「**加入主畫面**」。

### 本機執行

```bash
git clone https://github.com/YOUR_USERNAME/workplace-bullying-guard.git
cd workplace-bullying-guard
# 直接開啟 index.html，或啟動本機伺服器：
npx serve .
```

---

## 🔑 API Key 設定

本工具使用 **OpenAI API** 進行 AI 分析。

1. 至 [OpenAI Platform](https://platform.openai.com/api-keys) 建立 API Key
2. 在 App 的「⚙️ 設定」頁面輸入 Key
3. API Key 僅儲存於**瀏覽器本機（localStorage）**，不上傳任何伺服器

推薦模型：`GPT-4o`（最精準）

---

## ⚖️ 法條依據

### 《職業安全衛生法》第22條之1（2026.7.1 施行）

> 本法所稱職場霸凌，指勞工於勞動場所執行職務，因其事業單位人員**利用職務或權勢等關係**，**逾越業務上必要且合理範圍**，持續以冒犯、威脅、冷落、孤立、侮辱或其他不當之言詞或行為，致其**身心健康遭受危害**。但情節重大者，不以持續發生為必要。

### 五大不當行為樣態（職場霸凌防治準則草案）

| 樣態 | 說明 |
|------|------|
| 🗣️ 言語暴力 | 冒犯、謾罵、侮辱、恐嚇、威脅、不當斥責 |
| 🚫 社交排斥 | 刻意排擠、孤立、冷落、不讓參與必要會議 |
| 📁 職務干預 | 刁難、隱瞞資訊、破壞工作、不實指令 |
| 👊 權力濫用 | 以職權欺壓、分配不合理任務目標 |
| 💬 名譽侵害 | 散布謠言、當眾羞辱、嘲諷、揭露隱私 |

---

## 🏗️ 技術架構

```
workplace-bullying-guard/
├── index.html          # 主程式（單一檔案 PWA）
├── manifest.json       # PWA Manifest
├── service-worker.js   # 離線快取 Service Worker
├── icons/              # PWA 圖示（72–512px）
│   ├── icon-72.png
│   ├── icon-192.png
│   └── icon-512.png
└── .github/
    └── workflows/
        └── deploy.yml  # GitHub Actions 自動部署
```

- **前端**：純 HTML / CSS / JavaScript（無框架相依）
- **AI 分析**：OpenAI Chat Completions API（gpt-4o）
- **語音辨識**：Web Speech API（zh-TW）
- **資料儲存**：localStorage（本機）
- **部署**：GitHub Pages + GitHub Actions

---

## 🔒 資料安全聲明

- API Key 和會議紀錄**僅儲存於用戶本機瀏覽器**，不傳送至本專案任何伺服器
- AI 分析時，會議文字內容將透過 HTTPS 傳送至 OpenAI API
- 請遵守公司資訊安全政策，避免輸入具識別性的個人資料

---

## ⚠️ 免責聲明

本工具分析結果**僅供參考**，不構成法律意見。AI 判讀需結合完整脈絡，不得單純依賴此工具作為法律爭議之依據。

涉及正式職場霸凌申訴，請諮詢：
- 所在縣市**勞工局**
- 勞動部 1955 勞工諮詢專線
- 專業**勞動法律顧問**

---

## 🤝 貢獻方式

歡迎改善本工具！請參閱 [CONTRIBUTING.md](CONTRIBUTING.md)。

---

## 📄 授權

本專案採用 [MIT License](LICENSE) 授權。
