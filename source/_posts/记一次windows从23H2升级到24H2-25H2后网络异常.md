---
title: 记一次windows从23H2升级到24H2/25H2后网络异常
date: 2026-11-29T10:23:01.000Z
cover: cover.jpg
tags:
  - Windows 11
  - 问题解决
  - 网络优化
  - BBR
  - Steam
  - Windows 24H2
catagories:
  - 疑难排查
description: Windows 11从23H2升级到24H2/25H2后出现网络异常？本文分析原因：Loopback Large MTU与BBR2拥塞控制算法冲突，导致127.0.0.1回环异常，影响VSCode远程连接和Steam启动。提供解决方案：使用netsh命令将拥塞控制算法恢复为cubic，并验证配置生效。
keywords:
  - "Windows 11 24H2 网络异常"
  - "Win11 24H2 BBR2 冲突"
  - "Windows 11 24H2 VSCode 无法连接远程服务器"
  - "Windows 11 24H2 Steam 打不开"
  - "Windows 11 24H2 升级后网络异常"
  - "Win11 24H2 回环网络问题"
  - "Windows 11 24H2 拥塞控制 cubic 修复"
  - "netsh int tcp set supplemental congestionprovider cubic"
  - "Windows 11 24H2 Loopback Large MTU"
  - "Win11 25H2 网络异常"
faqs:
  - q: "Windows 11 24H2 升级后 VSCode 无法连接远程服务器怎么解决？"
    a: "这通常是24H2启用的Loopback Large MTU与BBR2拥塞控制冲突，导致127.0.0.1回环异常。以管理员身份运行 netsh int tcp set supplemental template=internet congestionprovider=cubic，将拥塞控制恢复为cubic，再用 netsh int tcp show supplemental 确认显示 Congestion Control Provider : cubic 即可。"
  - q: "Win11 24H2 升级后 Steam 打不开怎么办？"
    a: "可能是BBR2拥塞控制与Loopback Large MTU冲突，造成本机回环网络异常。以管理员身份运行 netsh int tcp set supplemental template=internet congestionprovider=cubic，把拥塞控制算法改回默认cubic，然后运行 netsh int tcp show supplemental 确认配置生效。"
  - q: "Windows 11 24H2 网络正常但部分应用无法联网如何修复？"
    a: "网页能打开但VSCode、Steam等应用异常，常见原因是24H2的Loopback Large MTU和BBR2冲突。以管理员身份运行命令 netsh int tcp set supplemental template=internet congestionprovider=cubic，将系统拥塞控制恢复为cubic，再用 netsh int tcp show supplemental 验证。"
---
## 现象
系统从23H2更新到24H2或25H2后，能够正常打开网页，但无法使用vscode连接远程服务器，同时部分应用如steam也无法打开。

## 问题分析
windows从24H2版本启用了`Loopback Large MTU`，而这个配置和`BBR2`拥塞控制算法存在冲突，导致本机的127.0.0.1网络回环存在异常。vscode无法连接远程服务器，部分应用无法打开均与此相关。

## 解决方案
使用下面的命令将系统的拥塞控制算法恢复为默认的`cubic`。
```powershell
 Start-Process powershell -Verb RunAs -Wait -ArgumentList '-NoProfile','-Command','netsh int tcp set supplemental template=internet congestionprovider=cubic'
```
输入下面的命令确认验证配置生效，出现`Congestion Control Provider : cubic`字样即可。
```
netsh int tcp show supplemental
```

## 参考文献
[1] [微软官方文档：TCP/IP 性能已知问题 → TCP 环回性能](https://learn.microsoft.com/zh-cn/troubleshoot/windows-server/networking/tcpip-performance-known-issues)
[2] [dogfight360 — 解决TCP拥塞算法导致的CEF等程序异常（总结最完整）](https://www.dogfly360.com/blog/knowledge-base/win11_24h2_tcp)
[3] [V2EX — 修复 Windows 11 24H2 启用 BBR 后的连接问题](https://v2ex.com/t/1135554)
[4] [Reddit r/Windows11 — Windows 11 24H2 and BBR2](https://www.reddit.com/r/Windows11/comments/1h07kj5/windows_11_24h2_and_bbr2)
[5] [Blizzard 论坛 — BBR2 stalls loopback TLS IPC](https://us.forums.blizzard.com/en/blizzard/t/bbr2-congestion-provider-stalls-loopback-tls-ipc/58112)
[6] [Microsoft Q&A — BBR2 导致 Steam steamwebhelper 崩溃](https://learn.microsoft.com/zh-cn/answers/questions/4372916/windows11-bbr2-steam-steamwebhelper)