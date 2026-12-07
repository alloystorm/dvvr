---
layout: release
title: Google Drive 整合
locale: zh-TW
---

# Google Drive 整合

DanceXR 可以從共用的 Google Drive 資料夾同步檔案到裝置的內容庫。如果原始檔案由另一部裝置管理，可用這個方式將內容匯入 Quest 或 Android。

## 連結並下載資料夾 {#link-and-download-a-folder}

1. 將要匯入的內容放進 Google Drive 資料夾，整理角色、動作和其他套件，以便辨識下載項目。
2. 允許透過共用連結存取資料夾。DanceXR 的下載功能不會登入 Google 帳戶，因此無法讀取限制存取的資料夾。
3. 在 DanceXR 的內容或下載選單中選擇 **Link Google Drive**。
4. 輸入共用網址或資料夾 ID。會轉址到資料夾連結的短網址也可使用。
5. 選取已連結的資料夾開始同步。下載完成後，開啟對應的內容瀏覽器並載入項目。

重新同步時，請確認仍能存取連結的資料夾。下載的檔案也必須符合[內容庫支援的格式](../preparecontent)。

## 同步失敗時 {#if-synchronization-fails}

先檢查資料夾共用權限和連結，再檢查裝置的網路與可用儲存空間。排除問題後，若有 **Retry** 選項即可重試。若 Google 暫時限制下載，請稍後再試。

如果套件已下載卻無法載入，請依照[內容準備指南](../preparecontent)確認檔案格式、壓縮檔結構和所需紋理。

{% include video id="N7o0CdbFvD4" provider="youtube" %}
