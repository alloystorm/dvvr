---
layout: home
locale: zh-TW
title: VR Storm Lab — 專案
toc: false
hero_compact: true
hero_eyebrow: 我們創造酷炫的事物
hero_title: VR Storm Lab
hero_sub: >
  為創作者和熱愛者提供的動畫、音樂和生成式 AI工具。
hero_ctas:
  - label: DanceXR
    url: /tw/dancexr
    style: primary
  - label: GitHub
    url: https://github.com/alloystorm
    style: secondary
nav_links:
  - label: DanceXR
    url: /tw/dancexr
    cta: true
  - label: ComfyStudio
    url: /comfystudio
  - label: vmd2png
    url: /vmd2png
  - label: ShiftPiano
    url: /shiftpiano
slideshows:
  dancexr:
    - '/images/slideshows/dancexr/logo-black.jpg'
  comfystudio:
    - '/images/slideshows/comfystudio/comfystudio.jpeg'
  vmd2png:
    - '/images/slideshows/vmd2png/conqueror.jpg'
  shiftpiano:
    - '/images/slideshows/shiftpiano/shiftpiano.png'
---

<!-- ── DanceXR ──────────────────────────────────────────── -->
<section class="section section-light">
<div class="section-inner">
<div class="section-copy" markdown="1">

{:.section-label}
角色動畫

## DanceXR

載入 PMX（MMD）或 XPS（XNALara）角色模型，即可播放 VMD 或 BVH 動作。

支援 PC、Mac、Android 和 Meta Quest，提供即時物理模擬、AI 語音聊天和電影級攝影機。Creator 版還支援離線渲染影片，包括 VR 格式。

[了解更多](/tw/dancexr){: .btn .btn-primary} [下載](/tw/dancexr/download){: .btn .btn-secondary}

</div>
<div>{% include slideshow.html slides=page.slideshows.dancexr %}</div>
</div>
</section>

<!-- ── ComfyStudio ────────────────────────────────────────── -->
<section class="section">
<div class="section-inner reverse">
<div class="section-copy" markdown="1">

{:.section-label}
生成式 AI

## ComfyStudio

在瀏覽器中以專案管理 ComfyUI 的影像與影片生成工作。

連線至正在執行的 ComfyUI 後，即可將提示詞加入佇列、即時查看生成進度，並管理模型檢查點和 LoRA 範本。

[了解更多](/comfystudio){: .btn .btn-primary} [GitHub](https://github.com/alloystorm/comfystudio){: .btn .btn-secondary}

</div>
<div>{% include slideshow.html slides=page.slideshows.comfystudio %}</div>
</div>
</section>

<!-- ── vmd2png ────────────────────────────────────────────── -->
<section class="section section-light">
<div class="section-inner">
<div class="section-copy" markdown="1">

{:.section-label}
實用工具

## vmd2png

用於將 MMD VMD 動作檔案轉換為 PNG 影像或 NumPy 陣列的 Python 實用程式。

將動作資料編碼為可攜式的 16 位元 PNG 或 NPY 檔案，無需外部軟體即可預覽 3D 動作，合併角色和攝影機的 VMD 檔案，以及轉換回 VMD 格式。例如，17 MB 的 VMD 檔案可轉成約 1.2 MB 的 PNG，直接用圖片檢視器查看。

[了解更多](/vmd2png){: .btn .btn-primary} [GitHub](https://github.com/alloystorm/vmd2png){: .btn .btn-secondary}

</div>
<div>{% include slideshow.html slides=page.slideshows.vmd2png %}</div>
</div>
</section>

<!-- ── ShiftPiano ──────────────────────────────────────────── -->
<section class="section">
<div class="section-inner reverse">
<div class="section-copy" markdown="1">

{:.section-label}
音樂

## ShiftPiano

適用於網頁、桌面和行動裝置的跨平台原聲鋼琴應用程式。

開啟瀏覽器即可用三角鋼琴音色彈奏。

[立即試用](https://alloystorm.github.io/shiftpiano/){: .btn .btn-primary} [了解更多](/shiftpiano){: .btn .btn-secondary} [GitHub](https://github.com/alloystorm/shiftpiano){: .btn .btn-secondary}

</div>
<div>{% include slideshow.html slides=page.slideshows.shiftpiano %}</div>
</div>
</section>
