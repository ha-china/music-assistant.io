---
title: "远程访问"
---

# 远程访问设置 <img src="/assets/icons/remote-access-icon.png" alt="Preview image" style="width: 70px; float: right;"  loading="lazy" />

远程访问（Remote Access）允许您从世界任何地方安全地连接到您的 Music Assistant 服务器。它还使[内置网页播放器](/player-support/sendspin/#the-web-player)能够从您自己的网络之外访问您的服务器。

## 配置

- Toggle the Remote Access Status to on. Setup is automatic and further instructions are shown in the MA UI
- If you have a Home Assistant Link subscription from <a href="https://www.nabucasa.com/" target="_blank" rel="noopener noreferrer">Nabu Casa</a>, ensure the option `WebRTC Connections` (in the Home Assistant Link settings) is ON

对于大多数用户来说，完成以上步骤就足够了。

## 技术细节

Remote access usually works without a Home Assistant Link subscription. The exception is complex network environments, for example double NAT, mobile carriers, or corporate networks blocking standard <a href="https://medium.com/@jamesbordane57/what-is-a-stun-server-df3563dbf14a" target="_blank" rel="noopener noreferrer">STUN servers</a>. This is where TURN servers (which Home Assistant Link provides) are useful as they relay the traffic.

更多信息会显示在 MA UI 中。有关本文档其他部分使用的网络术语，请参阅[网络基础](/faq/networking/)。
