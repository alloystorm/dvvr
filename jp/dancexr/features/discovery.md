---
layout: release
title: DanceXR Discovery
locale: ja-JP
---

# DanceXR Discovery

DanceXR Discovery は、DeviantArt のコンテンツを探し、DanceXR のコンテンツライブラリに取り込むためのアプリです。ダウンロードと展開は Discovery で行い、取り込んだモデルなどは DanceXR で読み込みます。

## Windows でのセットアップ {#windows-setup}

Windows 版に付属する [DanceXR Launcher](../download) で Discovery のインストール、更新、修復ができます。手動でインストールする場合は、DanceXR の各ビルドと共有の `content` フォルダーと同じ場所に展開します。

```
DanceXR Root Folder
├─ content
├─ DanceXR HD Pro_WIN64
├─ DanceXR RT Pro_WIN64
└─ dancexr-discovery-win32-x64
```

使うビルドがコンテンツフォルダーにアクセスできることを確認してください。別のライブラリに入れたモデルは現在の一覧には表示されません。対応するフォルダー構成と形式は[コンテンツライブラリ](../preparecontent)をご覧ください。

## 最初のダウンロード {#first-download}

1. Discovery を開き、指示に従って DeviantArt アカウントへのアクセスを許可します。コンテンツの閲覧やお気に入りの管理に使われます。
2. 対応するモデルや素材を選び、ダウンロードします。展開が終わるまで待ちます。
3. DanceXR のコンテンツブラウザーを開き、該当する一覧で項目を探します。起動中だった場合は再スキャンするか、一覧を開き直します。
4. 一度に多数のモデルを追加する前に、1 つを読み込んでモデルとテクスチャを確認してください。

Android や Quest にファイルを移す前に、[モバイル版のコンテンツライブラリ](../content_android_quest)をご確認ください。保存場所とアクセス権限が Windows と異なります。[Google Drive 連携](googledrive)でも共有フォルダーを同期できます。

## コンテンツが表示されない場合 {#if-content-does-not-appear}

ダウンロードと展開が終わっていること、Discovery と DanceXR が同じコンテンツライブラリにアクセスできること、対応形式のモデルやモーションが含まれていることを確認します。テクスチャが見つからない場合は、展開した素材の中身を確認し、モデルとテクスチャを元の構成のまま配置します。認証に失敗した場合は、DeviantArt のアクセス権限を確認してからやり直します。

{% include video id="bMtgN0cNJm8" provider="youtube" %}
