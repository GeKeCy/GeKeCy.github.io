<a id="top"></a>

# GeKeCy&emsp;<sub>pronounced · /dʒɪkəsiː/</sub>

<!-- README-I18N:START -->
[简体中文](./README.md) | [繁體中文](./README.zh-TW.md) | **English**
<!-- README-I18N:END -->

## About&emsp;&emsp;&emsp;<a href="#feedback"><sub>Skip to the bottom of README.md ↓</sub></a>

I was born in 2012, and I'm from Guang'an, Sichuan, China. I want to keep making these tools better, and I'm building more right now.

I created a brand: GeKeCy · /dʒɪkəsiː/, whose Chinese name can be read as "极客森" (Jíkèsēn).

These pages are a minimalist web toolkit running on GitHub Pages. No complicated setup, easy to use.

---

## Site Map

| Page | URL | Description |
|:---|:---|:---|
| GitHub repository | [`this page`](https://github.com/GeKeCy/GeKeCy.github.io) | Where the tools are deployed |
| Site map | [`/`](https://gekecy.github.io/) | The entry point to all tools — four cards |
| 404 | [`/404`](https://gekecy.github.io/404) | Shows up when you take a wrong turn; it does one thing: send you back |
| Browser homepage | [`/homepage`](https://gekecy.github.io/homepage) | A minimalist, customizable start page with multiple search engines |
| Source viewer | [`/source-viewer`](https://gekecy.github.io/source-viewer) | View and download webpage source, with encoding detection and compression |
| TOTP generator | [`/totp-generator`](https://gekecy.github.io/totp-generator) | A TOTP / 2FA code generator computed entirely on your device |
| Random picker | [`/random-selector`](https://gekecy.github.io/random-selector) | Random number / letter picker — a lifesaver for the indecisive |

---
<details>
<summary>

## Detailed tool guide

</summary>

<br>

### Browser homepage
Ships with more than ten search engines: Baidu, Quark, Bing, DuckDuckGo, 360 Search, Yahoo, Toutiao, Douyin Search, GitHub, Zhihu, Metaso AI, Sogou and Shenma.

You can add custom tabs and search engines, clear your settings, reorder them, and customize the logo color. Settings are stored only in your browser.

### Source viewer
Automatic encoding detection (UTF-8 / GBK / GB18030 / BIG5 / ISO-8859-1 / UTF-16LE / UTF-16BE), with the option to strip comments and extra whitespace and show the compression ratio, plus line numbers. Fetching falls back through three channels in order, and the server does not persist any data, so your data stays under control.

### TOTP generator
Supports 6 / 7 / 8-digit output and three hash algorithms: SHA-1 / SHA-256 / SHA-512. All computation runs locally through the browser's native Web Crypto API (`crypto.subtle`), so keys never leave your device — secure, reliable, fast and convenient, with a detailed FAQ on the page.

### Random picker
Picks randomly from a range of numbers or letters a specified number of times. In letter mode, you can shuffle the order after picking and lock items that have already been drawn. Pure front-end implementation.

</details>

---

## Tech

- Hosting: GitHub Pages
- Backend: Cloudflare and Supabase (source viewer)

---

<a id="feedback"></a>

## Feedback&emsp;&emsp;&emsp;<a href="#top"><sub>Back to the top of README.md ↑</sub></a>

If you find a problem or have a suggestion, feel free to open an Issue in the repository. Roast us, report bugs.

---