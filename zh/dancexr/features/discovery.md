---
layout: release
title: DanceXR Discovery
locale: zh-CN
---

# DanceXR Discovery

DanceXR Discovery 可以从 DeviantArt 查找内容，并安装到 DanceXR 内容库。Discovery 负责下载和解压，安装后的模型及其他支持的内容可以在 DanceXR 中加载。

## 在 Windows 上设置 {#windows-setup}

Windows 版随附的 [DanceXR Launcher](../download) 可以安装、更新或修复 Discovery。手动安装时，请将 Discovery 解压到与 DanceXR 运行环境和共享 `content` 文件夹同一级的目录。

```
DanceXR Root Folder
├─ content
├─ DanceXR HD Pro_WIN64
├─ DanceXR RT Pro_WIN64
└─ dancexr-discovery-win32-x64
```

请确认要使用的 DanceXR 版本可以访问内容文件夹。安装在其他内容库中的模型不会出现在当前列表中。支持的文件夹和资源包结构请参阅[内容库](../preparecontent)。

## 首次下载 {#first-download}

1. 打开 Discovery，按提示授权访问 DeviantArt 账号，以便浏览内容和管理收藏。
2. 选择支持的模型或素材并开始下载，等待下载和解压完成。
3. 打开 DanceXR 的内容浏览器，在对应列表中找到已安装的条目。如果 DanceXR 已经打开，请先重新扫描或重新打开列表。
4. 批量安装前先加载一个条目，检查模型、纹理和兼容性。

将文件移到 Android 或 Quest 前，请查看[移动设备内容库设置](../content_android_quest)。移动设备的存储位置和权限与 Windows 共享文件夹不同。也可以用 [Google Drive 集成](googledrive)同步共享文件夹。

## 内容未显示时 {#if-content-does-not-appear}

确认下载和解压已经完成、Discovery 和 DanceXR 使用同一个内容库，并且资源包里包含支持的模型或动作。如果模型缺少纹理，请检查下载的资源包，将纹理按原有目录结构与模型放在一起。如果授权失败，请先检查 DeviantArt 账号权限，再重试。

{% include video id="bMtgN0cNJm8" provider="youtube" %}
