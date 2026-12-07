---
layout: release
title: 대기 모션
locale: ko-KR
toc: true
---

# 대기 모션

대기 모션은 체중 이동과 작은 몸동작을 포함한 휴식 자세입니다. 액터가 춤을 추지 않을 때 사용할 절차적 모션으로 지정할 수 있습니다. 다른 모션에 눈 깜빡임, 호흡, 시선을 더하려면 [사실적인 움직임](lifelike_motions)을 사용하세요.

## 대기 포즈 만들기 {#make-a-resting-pose}

1. **Idle Motion**을 선택하고 액터의 모션 설정을 엽니다.
2. **Stand**, **Sit**, **On Floor** 중 하나를 선택합니다. 손 포즈와 자세도 바뀌므로 모델에서 결과를 확인하세요.
3. 손 포즈와 **Lift**, **Hip Bend**를 조정해 몸의 높이와 골반 굽힘을 맞춥니다.
4. 체중을 옮기도록 하려면 **Shifting**을 켭니다. **Shift Interval**은 간격, **Random**은 체중 이동의 변화를 조정합니다.
5. **Micro Twist**와 **Head Turn**을 켜고 끄면서 필요한 움직임의 정도를 정합니다.

정지 자세를 만들려면 움직임 스위치를 끕니다. 춤을 추게 하려면 다른 모션을 지정합니다. 팔다리를 직접 끌거나 발을 고정하려면 [자유 포즈 모션](free_pose)을 사용합니다.

## 관객 액터 {#spectators}

관객 액터에는 **Follow Actor**, **Min Distance**, **Follow Speed**, **Walking**, **Turn To Speaker**가 추가됩니다. 관객이 제자리에 있어야 한다면 걷기와 따라가기부터 끕니다. 필요한 동작을 켠 뒤에는 다른 액터와의 간격을 확인하세요. 런웨이 보폭은 [런웨이 모션](catwalk)에서 조정합니다.

## 모델 확인하기 {#check-the-model}

대기 자세에서 몸이 이상하게 굽으면 [본 매퍼](bone_mapper)와 [액터 문제 해결](troubleshooting)을 확인합니다. 발이 뜨거나 지면 안으로 들어가면 움직임을 추가하기 전에 액터의 높이와 [발 조정](feet_adjustment)을 확인하세요.
