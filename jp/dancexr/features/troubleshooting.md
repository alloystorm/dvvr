---
layout: feature
title: トラブルシューティング
locale: ja-JP
---

# トラブルシューティング

モデル固有のリグやモーションの問題を調整します。ファイルが見つからない、読み込めない、特定のプラットフォームで動かない場合は[トラブルシューティングガイド](../troubleshooting)を参照してください。骨格が正しく認識されない場合は[ボーンマッパー](bone_mapper)から確認します。

## 設定を 1 項目ずつ確認する {#diagnose-one-change-at-a-time}

問題を再現できる短いモーションを使い、1 項目ずつ調整して同じフレームを比較します。これらの設定はモデルとモーションの違いを補正します。モデルに欠けているボーンは追加されません。

| 症状 | 試す設定 | 確認する点 |
|---|---|---|
| 腕や脚の関節がねじれる | **Twist Correction** を有効にし、**Upper Arm Twist**、**Lower Arm Twist**、**Leg Twist** を調整 | 問題の関節が改善し、ほかの手足への影響がないか |
| 肘が逆に曲がる | **Elbow Axis** | 複数のフレームで肘の曲がる向き |
| 手の大きさが合わない | **Hand Scale** | 1 から少しずつ調整 |
| BVH で親指の動きが大きすぎる | **BVH Thumb Motion** | 問題が起きるモーションでの親指の動き |
| 首や頭が回りすぎる | **Limit Neck Rotation**、**Limit Head Rotation** | 動きやアイコンタクトが自然か |
| 体の回転をセンターボーンに反映したい | **Apply Body Rotation To Center** | 腰と胴体の回転がセンターボーンに反映されるか |

## 物理演算のリセットと互換性 {#physics-reset-and-compatibility}

**Reset Transition** は物理演算をリセットしたとき、基準ポーズから再生中のポーズへ徐々に移行させます。**Leg Pose During Reset** は、そのときの脚のポーズを変更します。リセット直後に衣装や髪の位置が不自然な場合に調整します。

**Skip Kinematic Updates** はアニメーションのないキネマティックボーンの更新を省きます。オンにして別の部位がポーズに追従しなくなった場合は、設定を戻します。**Ignore Diffuse Color** はマテリアルの色に影響します。

読み込んだモーションのスケールや IK は[モーション設定](motion_settings)、接地や足滑りは[足の調整](feet_adjustment)で調整します。
