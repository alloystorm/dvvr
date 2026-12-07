---
layout: release
title: Google Drive 集成
locale: zh-CN
---

# Google Drive 集成

DanceXR 可以从共享的 Google Drive 文件夹同步文件到设备的内容库。如果你在另一台设备上管理源文件，可以用这种方式将内容导入 Quest 或 Android。

## 链接并下载文件夹 {#link-and-download-a-folder}

1. 将要导入的内容放进 Google Drive 文件夹，整理好角色、动作和其他资源包，便于辨认下载项。
2. 允许通过共享链接访问该文件夹。DanceXR 的下载功能不会登录 Google 账号，因此无法读取访问受限的文件夹。
3. 在 DanceXR 的内容或下载菜单中选择 **Link Google Drive**。
4. 输入共享网址或文件夹 ID。跳转到文件夹链接的短网址也可使用。
5. 选择已链接的文件夹开始同步。下载完成后，打开对应的内容浏览器并加载条目。

重新同步时，请确保仍能访问已链接的文件夹。下载的文件也必须符合[内容库支持的格式](../preparecontent)。

## 同步失败时 {#if-synchronization-fails}

先检查文件夹的共享权限和链接，再检查设备的网络连接与可用空间。排除问题后，如果有 **Retry** 选项，即可重试。如果 Google 暂时限制下载，请稍后再试。

如果资源包已下载却无法加载，请按[内容准备指南](../preparecontent)检查文件格式、压缩包结构和所需纹理。

{% include video id="N7o0CdbFvD4" provider="youtube" %}
