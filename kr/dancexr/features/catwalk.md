---
layout: release
title: 런웨이 모션
locale: ko-KR
toc: true
---

# 런웨이 모션

런웨이 모션은 음악 타이밍에 맞춰 반복되는 절차적 걷기 모션입니다. 절차적 모션 목록에서 선택하고 음악을 재생한 뒤, [음악 타이밍](music_timing)을 확인하고 보폭, 골반 움직임, 자세를 다듬습니다.

## 보폭과 발 움직임 {#shape-the-stride}

**Distance**는 다리가 움직이는 각도, **Step Height**는 발을 들어 올리는 높이입니다. **Step Rise**가 0.5보다 낮으면 발이 더 일찍 가장 높은 위치에 도달하고, 0.5보다 높으면 더 늦게 도달합니다. **Step Shape**는 발을 들어 올리는 궤적을 바꿉니다. **Curve**를 음수로 설정하면 발로 몸을 지탱하는 단계의 중간에서 움직임이 느려집니다.

**Stance Knee**로 지지하는 다리의 무릎을, **Toe Off**로 발을 떼는 동작을, **Heel Strike**로 착지 직전 발뒤꿈치 각도를 조정합니다. 설정을 바꿀 때마다 한 주기를 끝까지 확인하세요.

## 자세와 상체 {#posture-and-upper-body}

**Swing**과 **Twist**는 골반의 흔들림과 회전을 조절합니다. **Torso Swing**과 **Torso Twist**는 그 움직임이 가슴에 전달되는 정도를 조절합니다. **Lean**은 가슴의 기울기, **Head Follow**는 머리가 몸통의 회전을 따라가는 정도입니다. **Head Follow**가 0이면 머리가 월드 공간에서 방향을 유지합니다.

손의 포즈를 지정합니다. 두 팔을 맞추려면 **Hands Symmetrical**을 켭니다. 다리 모션이 자연스러워질 때까지 골반과 몸통 설정은 조금씩 조정하세요.

## 문제 해결 {#troubleshooting}

신발이 바닥을 뚫고 들어가면 **Heel**, 발을 드는 높이, [발 조정](feet_adjustment)을 확인합니다. 다리가 비틀리거나 반대로 굽으면 본 매핑과 [액터 문제 해결](troubleshooting)을 확인합니다. 동작을 멈추려면 [대기 모션](idle_motion)이나 다른 모션을 선택합니다.
