---
layout: home
locale: ko-KR
title: VR Storm Lab — 프로젝트
toc: false
hero_compact: true
hero_eyebrow: 우리는 멋진 것을 만듭니다
hero_title: VR Storm Lab
hero_sub: >
  크리에이터와 애호가를 위한 애니메이션, 음악 및 생성 AI 도구.
hero_ctas:
  - label: DanceXR
    url: /kr/dancexr
    style: primary
  - label: GitHub
    url: https://github.com/alloystorm
    style: secondary
nav_links:
  - label: DanceXR
    url: /kr/dancexr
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
캐릭터 애니메이션

## DanceXR

PMX(MMD) 또는 XPS(XNALara) 캐릭터 모델을 불러와 VMD 또는 BVH 모션을 재생할 수 있습니다.

PC, Mac, Android, Meta Quest에서 실시간 물리 시뮬레이션, AI 음성 채팅, 시네마틱 카메라를 이용할 수 있습니다. Creator 에디션은 VR 영상을 비롯한 오프라인 렌더링을 지원합니다.

[자세히 알아보기](/kr/dancexr){: .btn .btn-primary} [다운로드](/kr/dancexr/download){: .btn .btn-secondary}

</div>
<div>{% include slideshow.html slides=page.slideshows.dancexr %}</div>
</div>
</section>

<!-- ── ComfyStudio ────────────────────────────────────────── -->
<section class="section">
<div class="section-inner reverse">
<div class="section-copy" markdown="1">

{:.section-label}
생성 AI

## ComfyStudio

ComfyUI 이미지와 영상 생성 작업을 브라우저에서 프로젝트별로 관리할 수 있습니다.

실행 중인 ComfyUI에 연결해 프롬프트를 대기열에 추가하고 생성 진행 상황을 실시간으로 확인할 수 있습니다. 모델 체크포인트와 LoRA 템플릿도 관리할 수 있습니다.

[자세히 알아보기](/comfystudio){: .btn .btn-primary} [GitHub](https://github.com/alloystorm/comfystudio){: .btn .btn-secondary}

</div>
<div>{% include slideshow.html slides=page.slideshows.comfystudio %}</div>
</div>
</section>

<!-- ── vmd2png ────────────────────────────────────────────── -->
<section class="section section-light">
<div class="section-inner">
<div class="section-copy" markdown="1">

{:.section-label}
유틸리티

## vmd2png

MMD VMD 모션 파일을 PNG 이미지 또는 NumPy 배열로 변환하는 Python 유틸리티.

모션 데이터를 휴대용 16비트 PNG 또는 NPY 파일로 인코딩하고, 외부 소프트웨어 없이 3D 모션을 미리 보고, 액터와 카메라의 VMD 파일을 합치고, VMD 형식으로 다시 변환합니다. 예를 들어 17 MB VMD 파일을 이미지 뷰어에서 확인할 수 있는 약 1.2 MB PNG로 변환할 수 있습니다.

[자세히 알아보기](/vmd2png){: .btn .btn-primary} [GitHub](https://github.com/alloystorm/vmd2png){: .btn .btn-secondary}

</div>
<div>{% include slideshow.html slides=page.slideshows.vmd2png %}</div>
</div>
</section>

<!-- ── ShiftPiano ──────────────────────────────────────────── -->
<section class="section">
<div class="section-inner reverse">
<div class="section-copy" markdown="1">

{:.section-label}
음악

## ShiftPiano

웹, 데스크톱 및 모바일용 크로스 플랫폼 어쿠스틱 피아노 앱.

브라우저에서 그랜드 피아노 음색으로 바로 연주할 수 있습니다.

[지금 연주하기](https://alloystorm.github.io/shiftpiano/){: .btn .btn-primary} [자세히 알아보기](/shiftpiano){: .btn .btn-secondary} [GitHub](https://github.com/alloystorm/shiftpiano){: .btn .btn-secondary}

</div>
<div>{% include slideshow.html slides=page.slideshows.shiftpiano %}</div>
</div>
</section>
