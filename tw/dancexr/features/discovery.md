---
layout: release
title: DanceXR Discovery
locale: zh-TW
---

# DanceXR Discovery

DanceXR Discovery 可從 DeviantArt 尋找內容並安裝到 DanceXR 內容庫。Discovery 負責下載與解壓縮，安裝完成的模型與其他支援的內容可在 DanceXR 中載入。

## 在 Windows 上設定 {#windows-setup}

Windows 版隨附的 [DanceXR Launcher](../download) 可以安裝、更新或修復 Discovery。若要手動安裝，請將 Discovery 解壓縮到與 DanceXR 執行環境及共用 `content` 資料夾相同的目錄。

```
DanceXR Root Folder
├─ content
├─ DanceXR HD Pro_WIN64
├─ DanceXR RT Pro_WIN64
└─ dancexr-discovery-win32-x64
```

請確認要使用的 DanceXR 版本能存取內容資料夾。安裝在其他內容庫的模型不會出現在目前的清單中。支援的資料夾與套件結構請參閱[內容庫](../preparecontent)。

## 首次下載 {#first-download}

1. 開啟 Discovery，依提示授權存取 DeviantArt 帳戶，以搜尋內容和管理最愛。
2. 選擇支援的模型或資源並開始下載，等待下載與解壓縮完成。
3. 開啟 DanceXR 的內容瀏覽器，在對應的清單中找出已安裝的項目。如果 DanceXR 已經開啟，請先重新掃描或重新開啟清單。
4. 大量安裝之前，先載入一個項目，確認模型、紋理與相容性。

將檔案移到 Android 或 Quest 之前，請先查看[行動裝置的內容庫設定](../content_android_quest)。儲存位置和權限與 Windows 的共用資料夾不同。也可以使用 [Google Drive 整合](googledrive)同步共用資料夾。

## 內容未顯示時 {#if-content-does-not-appear}

確認下載與解壓縮已完成、Discovery 和 DanceXR 使用同一個內容庫，以及套件中包含支援的模型或動作。若缺少紋理，請檢查下載的套件，並將紋理依原有結構與模型放在一起。遇到授權錯誤時，請先檢查 DeviantArt 帳戶權限，再重新嘗試。

{% include video id="bMtgN0cNJm8" provider="youtube" %}
