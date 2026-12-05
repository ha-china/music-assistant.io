---
title: "DLNA"
description: DLNA/UPnP 播放器提供程序（Player Provider）的描述
---

# DLNA/UPnP <img src="/assets/icons/dlna-icon.svg" alt="Preview image" style="width: 70px; float: right;"  loading="lazy" />

Music Assistant 支持基于 uPnP/DLNA 的设备。这是一种（算是）向支持的设备流式传输音频的通用标准。由于各制造商对该协议的实现非常不一致，有些播放器工作良好，而另一些则完全无法工作或需要变通方法。除此之外，如果您的设备能够正常工作，您可以享受快速的本地控制、无损音频支持，并且在很多情况下还能显示正在播放媒体的元数据。

> [!IMPORTANT]
> If your device also supports another protocol, such as [AirPlay](/player-support/airplay/) or [Google Cast](/player-support/google-cast/), use that instead of DLNA. Every manufacturer implements DLNA differently, so problems are common, often need device-specific workarounds, and are low priority to fix. Please don't raise an issue for a DLNA device that can play another way. If DLNA is the only option for your device and playback doesn't work, check the Music Assistant logs for clues and raise an issue with those logs attached.

> [!NOTE]
> 由于各制造商对 DLNA 协议的实现参差不齐，最有可能正常工作的配置是开启 QUEUE FLOW MODE（队列流动模式）。如果在确保已启用此选项后仍有问题，请逐一尝试每种不同的流式传输配置文件

## 功能

- DLNA 设备会在 Music Assistant 中被自动检测到

## 配置

1. 在 Music Assistant 中，前往**设置 → 播放器提供程序**，检查 `DLNA` 是否已在列表中；新安装时会自动添加。如果没有，请点击**添加播放器提供程序**并选择 `DLNA`。
2. 您的 DLNA 设备将被自动发现并出现在播放器列表中。请注意，某些设备可能需要长达 5 分钟才能被发现。

如果设备未出现，请按照[发现检查清单](/faq/networking/#checklist-my-players-are-not-being-discovered)逐一排查。

## 设置

有关 MA 界面中所见设置的信息，请参阅[播放器提供程序设置](/settings/player-provider/)和[单个播放器设置](/settings/individual-player/)页面，包括[大多数协议共享的设置](/settings/individual-player/#settings-shared-by-most-protocols)。与上述不同或 DLNA 特有的设置包括：

- <b>[启用队列流动模式](/settings/individual-player/#enable-queue-flow-mode)。</b> DLNA 默认开启此选项，因为大多数 DLNA 播放器无法自行将下一曲目加入队列
- <b>用停止替换暂停。</b> 一些较旧的 uPnP 播放器无法暂停流式音乐并会忽略该命令。如果出现这种情况，请启用此选项，这样暂停和停止都会发送停止命令
- <b>[此播放器支持的采样率](/settings/individual-player/#sample-rates-supported-by-this-player)。</b> 采样率最高可达 192 kHz / 24 位
- <b>允许不同采样率的曲目之间进行交叉淡入淡出。</b> 如果在曲目切换期间出现音频故障，应禁用此选项。仅对支持无缝播放的播放器显示，且仅在流动模式关闭时显示

## 已知问题 / 说明

- If your device is not found then try turning on the option `allow network scan for discovery`. Note it can take up to 5 mins for players to be discovered (this also applies if a device is turned back on)
- DLNA speakers do not support crossfading of audio. If you want crossfade and/or full gapless support, [queue flow mode](/faq/tech-info/#track-queueing) must be enabled in the player's settings. Enabling flow mode may solve playback issues however it might come with the side effect of disabling actual physical buttons and/or display of metadata on the device itself
- It is possible to group DLNA players via a [Universal Group](/faq/groups/#universal-groups) although they may not play in sync
- Although Sonos devices are strictly also based on DLNA, they created their own extra layer on top of that such as crossfade support and many other goodies. It is therefore advised to use the Sonos Player provider with Music Assistant instead of the DLNA provider. MA disables any discovered Sonos DLNA devices by default
- In order to support a greater number of players, different streaming profiles are available. If the player doesn't work, stops mid stream or has other playback issues then change the player setting `HTTP Profile used for sending audio` and try each option until the player works
- Some players (e.g. JRiver Media Center, Naim NDX) do not support FLAC streams, or only support FLAC at certain quality settings (e.g. 44.1/16). If the play command fails, there is no sound, or you hear distortion, try changing `Output Codec to use for streaming audio to the player` (in the player settings under ADVANCED SETTINGS) to one of the other options
