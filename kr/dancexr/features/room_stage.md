---
layout: feature
title: 룸 무대 설정
locale: ko-KR
---

# 룸 무대 설정

씬 주변에 절차적으로 생성한 방을 배치합니다. 프리셋을 선택한 뒤 모양과 표면을 조정하세요. 단상이나 수영장은 지면 설정의 **Stage / Pool**에서 만듭니다. 외부 모델은 [무대](stages)를 참고하세요.

## 방 만들기 {#build-a-simple-room}

1. **Room Stage Settings**를 열고 **Wood Seamless** 또는 상자 형태의 **Glow Box**를 선택합니다.
2. **Shape**에서 **Box** 또는 **Circle**을 선택합니다. 액터가 움직일 공간을 확보하도록 **Radius**와 **Height**를 설정합니다.
3. **Offset X**와 **Offset Z**로 방을 공연 위치에 맞춥니다. **Rotation**은 방 전체를 수직축을 기준으로 회전합니다.
4. **Ceiling**, **Walls**, **Floor**를 각각 조정합니다. **Back**과 **Edge**에도 별도의 표면 설정이 있습니다.
5. 모양과 표면을 정한 다음 [조명](lighting)을 설정합니다. 실내가 지나치게 밝으면 하늘의 환경광을 낮춥니다.

## 모양과 외관 {#shape-and-appearance}

**Edge Radius**는 모서리를 둥글게 만들고, **Edge Steps**는 모서리의 분할 수, **Gap**은 표면 사이의 간격을 조정합니다. 다섯 면의 재질과 텍스처는 각각 설정할 수 있습니다. **Wall Shadow**, **Edge Shadow**, **Ceiling Shadow**로 각 면의 그림자를 전환합니다.

**Projector Screen Far**, **Projector Screen Near**, **Emissive Screen**, **Gloss Circle** 프리셋도 사용할 수 있습니다. 프리셋을 선택하면 모양과 표면이 함께 바뀝니다. [화면](screen)은 별도의 소품이며 동영상은 [동영상 플레이어](video_player)에서 재생합니다.

완성한 실내와 전체 배치를 보존하려면 [씬 저장](save_scene)을 사용하세요.

## 표면 설정 참조 {#settings-reference}

각 면의 세부 설정과 기본값은 설정 참조 탭에서 확인할 수 있습니다.

### 툰 셰이더 {#toon-shader}

**Shading**과 **Shadow**로 명암, **Outline**으로 윤곽선 두께, **Ambient**로 주변광을 조절합니다. **Highlight Area**, **Soft Highlight**, **Shadow Area**, **Soft Shadow**로 밝고 어두운 영역의 범위와 경계를 조정합니다. **Specular**와 **Soft Specular**는 광택을 조절합니다. HDRP 이외의 렌더링에서는 **Receive Shadow**로 다른 물체의 그림자를 받을지 설정합니다.

### 특수 셰이더 {#special-shader}

**Mode**는 기본 셰이더(Off), 유리 굴절(Refraction Thick/Thin), 윤곽선(Outline), 조명 없음(Unlit), 실험 효과(Experiment)를 선택합니다. **Refraction**은 굴절률을, **Thickness**는 얇은 유리의 두께 표현을 조절합니다.

### 오디오 시각화 도구 {#audio-visualizer}

**Audio Visualizer**에서 링의 배치와 텍스처를 조정합니다. **Ring Color**, **Background Color**, **Foreground Color**로 각 요소의 색상과 발광 강도를 설정합니다. 자동 업데이트를 켜면 발광이 음악의 박자에 반응합니다.
