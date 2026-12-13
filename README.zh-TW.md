<a id="top"></a>

# GeKeCy&emsp;<sub>讀音 · /dʒɪkəsiː/</sub>

<!-- README-I18N:START -->
[简体中文](./README.md) | **繁體中文** | [English](./README.en.md)
<!-- README-I18N:END -->

## 關於&emsp;&emsp;&emsp;<a href="#feedback"><sub>直接跳過 README.md ↓</sub></a>

我出生在 2012 年，我來自中國 · 四川廣安。我希望能把這些工具做得更好，現在我正在開發更多東西。

我創作了一個品牌：GeKeCy · /dʒɪkəsiː/，它的中文名應該可以讀作「極客森」。

這些頁面是跑在 GitHub Pages 上的極簡 Web 工具集。沒有複雜的設定，簡單易用。

---

## 網站地圖

| 頁面 | 網址 | 說明 |
|:---|:---|:---|
| GitHub 倉庫 | [`本頁`](https://github.com/GeKeCy/GeKeCy.github.io) | 工具的部署地點 |
| 網站地圖 | [`/`](https://gekecy.github.io/) | 所有工具的入口，四張卡片 |
| 404 | [`/404`](https://gekecy.github.io/404) | 走錯路時出現，只做一件事：帶你回去 |
| 瀏覽器首頁 | [`/homepage`](https://gekecy.github.io/homepage) | 極簡、可自訂、多搜尋引擎的起始頁 |
| 網頁查源 | [`/source-viewer`](https://gekecy.github.io/source-viewer) | 檢視並下載網頁原始碼，支援編碼辨識與壓縮 |
| TOTP 驗證碼 | [`/totp-generator`](https://gekecy.github.io/totp-generator) | 純本機運算的 TOTP / 2FA 驗證碼產生器 |
| 隨機抽取 | [`/random-selector`](https://gekecy.github.io/random-selector) | 數字 / 字母隨機抽取，選擇困難救星 |

---
<details>
<summary>

## 各工具詳細說明

</summary>

<br>

### 瀏覽器首頁
預設百度、夸克、Bing、DuckDuckGo、360 搜尋、Yahoo、頭條、抖音搜尋、GitHub、知乎、秘塔 AI、搜狗、神馬等十餘種搜尋引擎。

支援新增自訂標籤和搜尋引擎、清空設定、管理順序、自訂 LOGO 顏色。設定只存在瀏覽器本機。

### 網頁查源
編碼自動辨識（UTF-8 / GBK / GB18030 / BIG5 / ISO-8859-1 / UTF-16LE / UTF-16BE），可移除註解與多餘空白並顯示壓縮率，附行號標註。擷取走三條通道依次降級，伺服器端不對資料做持久化儲存，資料安全可控。

### TOTP 驗證碼
支援 6 / 7 / 8 位輸出，SHA-1 / SHA-256 / SHA-512 三種演算法。全部運算透過瀏覽器原生 Web Crypto API（`crypto.subtle`）完成，金鑰永遠不會離開裝置，安全可靠又便捷快速，頁面內附常見問題詳細解答。

### 隨機抽取
從數字或字母範圍中隨機抽取指定次數。字母模式可選抽取後打亂順序，並可禁動已抽出的項目。純前端實作。

</details>

---

## 技術

- 託管：GitHub Pages
- 後端：Cloudflare 和 Supabase（網頁查源）

---

<a id="feedback"></a>

## 意見回饋&emsp;&emsp;&emsp;<a href="#top"><sub>回到 README.md 頂部 ↑</sub></a>

如果你發現這些工具有問題或有建議，歡迎在倉庫提 Issue。求噴，求回報 bug。

---