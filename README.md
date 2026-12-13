<a id="top"></a>

# GeKeCy&emsp;<sub>读音 · /dʒɪkəsiː/</sub>

<!-- README-I18N:START -->
**简体中文** | [繁體中文](./README.zh-TW.md) | [English](./README.en.md)
<!-- README-I18N:END -->

## 关于&emsp;&emsp;&emsp;<a href="#反馈"><sub>直接跳过 README.md ↓</sub></a>

我出生在2012年，我来自中国 · 四川广安。我希望能把这些工具做得更好，现在我正在开发更多的东西。

我创作了一个品牌：GeKeCy · /dʒɪkəsiː/，它的中文名应该可以读作“极客森”

这些页面是跑在 GitHub Pages 上的极简 Web 工具集。没有复杂的配置，简单易用。

---

## 站点地图

| 页面 | 地址 | 说明 |
|:---|:---|:---|
| GitHub仓库 | [`本页`](https://github.com/GeKeCy/GeKeCy.github.io) | 工具的部署地点 |
| 站点地图 | [`/`](https://gekecy.github.io/) | 所有工具的入口，四个卡片 |
| 404 | [`/404`](https://gekecy.github.io/404) | 走错路时出现，只做一件事：把你送回去 |
| 浏览器主页 | [`/homepage`](https://gekecy.github.io/homepage) | 极简、可自定义、多搜索引擎的起始页 |
| 网页查源 | [`/source-viewer`](https://gekecy.github.io/source-viewer) | 查看并下载网页源码，支持编码识别与压缩 |
| TOTP 验证码 | [`/totp-generator`](https://gekecy.github.io/totp-generator) | 纯本地计算的 TOTP / 2FA 验证码生成器 |
| 随机抽取 | [`/random-selector`](https://gekecy.github.io/random-selector) | 数字 / 字母随机抽取，选择困难救星 |

---
<details>
<summary>

## 各工具详细讲解

</summary>

<br>

### 浏览器主页
预置百度、夸克、必应、DuckDuckGo、360 搜索、Yahoo、头条、抖音搜索、GitHub、知乎、秘塔 AI、搜狗、神马等十余种搜索引擎。

支持添加自定义标签和搜索引擎、清空配置、管理顺序、自定义 LOGO 颜色。配置只存在浏览器本地。

### 网页查源
编码自动识别（UTF-8 / GBK / GB18030 / BIG5 / ISO-8859-1 / UTF-16LE / UTF-16BE），可去除注释与多余空白并显示压缩率，带行号标注。抓取走三条通道依次降级，服务器端不对数据做持久化储存，数据安全可控。

### TOTP 验证码
支持 6 / 7 / 8 位输出，SHA-1 / SHA-256 / SHA-512 三种算法。全部计算通过浏览器原生 Web Crypto API（`crypto.subtle`）完成，密钥永远不会离开设备，安全可靠又便捷快速，页面内附常见问题详细解答。

### 随机抽取
从数字或字母范围中随机抽取指定次数。字母模式可选抽取后打乱顺序，并可禁动已抽出的项。纯前端实现。

</details>

---

## 技术

- 托管：GitHub Pages
- 后端：Cloudflare 和 Supabase（网页查源）

---

<a id="反馈"></a>

## 反馈&emsp;&emsp;&emsp;<a href="#top"><sub>回到 README.md 顶部 ↑</sub></a>

如果你发现这些工具有问题或有建议，欢迎在仓库提 Issue。求喷，求反馈 bug。

---