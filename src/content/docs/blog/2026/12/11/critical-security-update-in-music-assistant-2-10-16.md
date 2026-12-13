---
head:
  - tag: meta
    attrs:
      property: "og:image"
      content: "https://www.music-assistant.io/images/blog/2026/12/11/critical-security-update-in-music-assistant-2-10-16/art.webp"
  - tag: meta
    attrs:
      name: "twitter:image"
      content: "https://www.music-assistant.io/images/blog/2026/12/11/critical-security-update-in-music-assistant-2-10-16/art.webp"
  - tag: meta
    attrs:
      property: og:image:alt
      content: "Music Assistant 2.10.16 中的严重安全更新"
  - tag: meta
    attrs:
      property: "og:image:author"
      content: "Marcel van der Veldt"
  - tag: meta
    attrs:
      property: "og:image:category"
      content: "Public Service Announcement"

title: "Music Assistant 2.10.16 中的严重安全更新"
description: "请立即将 Music Assistant 更新至 2.10.16，以修复 orjson 的严重漏洞。以下是更新应用或容器的方法，以及其他需要更新的内容。"
cover:
    image: "../../../../../../../public/images/blog/2026/12/11/critical-security-update-in-music-assistant-2-10-16/art.webp"
    alt: "Music Assistant 2.10.16 中的严重安全更新"
excerpt: "请立即将你的 Music Assistant 更新至 2.10.16 或 2.11.0rc6，以修复严重的安全漏洞。"
date: 2026-12-11T00:00:00.000Z
authors:
  - marcel
tags:
  - security
---

请立即将你的 Music Assistant 更新至 2.10.16 或 2.11.0rc6，以修复严重的安全漏洞。

<!--more-->

目前没有证据表明这些漏洞在任何 Music Assistant 实例中被利用。对于所有此类严重程度的威胁，我们都立即采取了行动，并将随着事态发展持续监控和分析情况。

2026 年 12 月 10 日，安全研究机构 Trail of Bits 公开披露了 orjson 中的严重漏洞，orjson 是 Music Assistant 用于处理 JSON 的一个 Python 库。我们已立即发布 2.10.16 版本以解决此问题。如果你目前运行的是 Music Assistant 的测试版，请改为更新至 2.11.0rc6。

**Home Assistant 中的 Music Assistant 应用：** 如果你在 Home Assistant 中还没有看到更新，请前往 设置 → ⋮（右上角）→ 检查更新。之后即可安装 Music Assistant 应用 2.10.16 的更新。

请确保你同时将 Home Assistant 更新至 2026.12.2。作为预防措施，<a href="https://www.nabucasa.com/news/2026-12-10-remote-access-security-update/" target="_blank" rel="noopener">Nabu Casa 已禁用远程访问</a>，针对 Home Assistant 2026.12.1 及更早版本，通过 Home Assistant Link（原 Home Assistant Cloud）进行的远程访问已被禁用，并已开始通过电子邮件通知所有 Link 用户。一旦你升级到 2026.12.2，Link 即可恢复正常工作。我们知道这会带来不便，尤其是当你不在家时。

如果你不在 Home Assistant 附近且远程访问已被禁用，你可以从 <a href="https://account.nabucasa.com/" target="_blank" rel="noopener">Nabu Casa 账户页面</a>临时重新启用它。如果你这样做了，请立即开始更新 Home Assistant，然后更新 Music Assistant。完整说明请参阅 <a href="https://support.nabucasa.com/hc/en-us/articles/41353664169757-Reconnect-Home-Assistant-Link-after-remote-access-has-been-disabled" target="_blank" rel="noopener">Nabu Casa 的支持文档</a>。

**Music Assistant 容器：** 将你的容器更新至 2.10.16 版本。

如需了解更多详情，你可以阅读 Trail of Bits 的安全公告"<a href="https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/" target="_blank" rel="noopener">Unpatched critical vulnerabilities in orjson</a>"，其中说明他们发现的漏洞*"……在序列化不受信任的数据时可能允许任意代码执行，并允许攻击者在解析不受信任的 JSON 时篡改应用程序读取的内容。"*

在我们得知这些漏洞后，Open Home Foundation 的开发者们立即开始为所有受影响的项目开发更新，包括 Home Assistant 及其 Supervisor，以及 Music Assistant 和 ESPHome。所有项目现在都已提供更新，用 meteorjson 替换了 orjson，meteorjson 是 Trail of Bits 的一个分支，其中包含了修复。我们要感谢 Trail of Bits 的研究工作以及提供这些修复。

如果你同时也是 <a href="https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/" target="_blank" rel="noopener">Home Assistant</a> 或 <a href="https://esphome.io/blog/2026/12/11/critical-security-update-in-esphome-2026-11-3/" target="_blank" rel="noopener">ESPHome</a> 的用户，请也更新这些项目。
