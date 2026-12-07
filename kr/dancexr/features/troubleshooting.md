---
layout: feature
title: 문제 해결
locale: ko-KR
---

# 문제 해결

액터별 리깅과 모션 문제를 조정할 수 있습니다. 파일이 없거나 불러오기에 실패하거나 플랫폼에서 문제가 생기면 [일반 문제 해결 가이드](../troubleshooting)를 참고하세요. 본 구조가 잘못 인식되면 [본 매퍼](bone_mapper)부터 확인합니다.

## 설정을 하나씩 확인하기 {#diagnose-one-change-at-a-time}

문제가 재현되는 짧은 모션을 사용해 설정을 하나씩 바꾸고 동일한 프레임을 비교하세요. 이 설정은 모델과 모션 사이의 차이를 보정합니다. 모델에 빠진 본을 추가할 수는 없습니다.

| 증상 | 시도할 설정 | 확인할 점 |
|---|---|---|
| 팔이나 다리 관절이 비틀림 | **Twist Correction**을 켠 뒤 **Upper Arm Twist**, **Lower Arm Twist**, **Leg Twist** 조정 | 다른 팔다리에 영향을 주지 않으면서 해당 관절이 개선되는지 |
| 팔꿈치가 반대로 굽음 | **Elbow Axis** | 여러 프레임에서 굽는 방향 |
| 손 크기가 맞지 않음 | **Hand Scale** | 1부터 시작해 조금씩 조정 |
| BVH 모션에서 엄지 움직임이 과함 | **BVH Thumb Motion** | 문제가 있는 구간의 엄지 움직임 |
| 목이나 머리가 너무 많이 돌아감 | **Limit Neck Rotation**, **Limit Head Rotation** | 움직임과 시선이 자연스러운지 |
| 몸의 회전을 중심 본에 반영해야 함 | **Apply Body Rotation To Center** | 골반과 몸통 회전이 중심 본에 전달되는지 |

## 물리 초기화와 호환성 {#physics-reset-and-compatibility}

**Reset Transition**을 사용하면 물리를 초기화할 때 기본 자세에서 모션 자세로 서서히 전환되어 머리카락과 의상이 안정될 시간을 확보할 수 있습니다. **Leg Pose During Reset**은 초기화할 때 다리의 자세를 바꿉니다. 초기화 직후 머리카락이나 의상이 부자연스러울 때 조정하세요.

**Skip Kinematic Updates**는 모션이 없는 키네마틱 본의 갱신을 생략합니다. 켠 뒤 다른 부위가 자세를 따라가지 못하면 기존 설정으로 되돌리세요. **Ignore Diffuse Color**는 재질 색상에 영향을 줍니다.

가져온 모션의 스케일과 IK는 [모션 설정](motion_settings)에서, 바닥과의 위치와 발 미끄러짐은 [발 조정](feet_adjustment)에서 조정합니다.
