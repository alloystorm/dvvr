---
layout: home
locale: zh-CN
title: VR Storm Lab — 项目
toc: false
hero_compact: true
hero_eyebrow: 我们创造酷炫的事物
hero_title: VR Storm Lab
hero_sub: >
  为创作者和爱好者提供的动画、音乐和生成式 AI工具。
hero_ctas:
  - label: DanceXR
    url: /zh/dancexr
    style: primary
  - label: GitHub
    url: https://github.com/alloystorm
    style: secondary
nav_links:
  - label: DanceXR
    url: /zh/dancexr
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
角色动画

## DanceXR

加载 PMX（MMD）或 XPS（XNALara）角色模型，即可播放 VMD 或 BVH 动作。

支持 PC、Mac、Android 和 Meta Quest，提供实时物理模拟、AI 语音聊天和电影级摄影机。Creator 版还支持离线渲染视频，包括 VR 格式。

[了解更多](/zh/dancexr){: .btn .btn-primary} [下载](/zh/dancexr/download){: .btn .btn-secondary}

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

在浏览器中按项目管理 ComfyUI 的图像和视频生成任务。

连接到正在运行的 ComfyUI 后，即可将提示词加入队列、实时查看生成进度，并管理模型检查点和 LoRA 模板。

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
实用工具

## vmd2png

用于将 MMD VMD 动作文件转换为 PNG 图像或 NumPy 数组的 Python 实用程序。

将动作数据编码为便携式的 16 位 PNG 或 NPY 文件，无需外部软件即可预览 3D 动作，合并角色和摄影机的 VMD 文件，以及转换回 VMD 格式。例如，17 MB 的 VMD 文件可转换成约 1.2 MB 的 PNG，转换后可直接用图片查看器打开。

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
音乐

## ShiftPiano

适用于网页、桌面和移动设备的跨平台原声钢琴应用程序。

打开浏览器即可用三角钢琴音色弹奏。

[立即试用](https://alloystorm.github.io/shiftpiano/){: .btn .btn-primary} [了解更多](/shiftpiano){: .btn .btn-secondary} [GitHub](https://github.com/alloystorm/shiftpiano){: .btn .btn-secondary}

</div>
<div>{% include slideshow.html slides=page.slideshows.shiftpiano %}</div>
</div>
</section>
