---
layout: feature
title: ルームステージ設定
locale: ja-JP
---

# ルームステージ設定

シーンの周囲にプロシージャルな部屋を作ります。まずプリセットを選び、形状と各面を調整します。台やプールを作るには地面設定の **Stage / Pool** を使います。外部モデルの読み込みは[ステージ](stages)を参照してください。

## 部屋を作る {#build-a-simple-room}

1. **Room Stage Settings** を開き、**Wood Seamless** または箱型の **Glow Box** を選びます。
2. **Shape** で **Box** または **Circle** を選びます。**Radius** と **Height** で、アクターが動ける広さを確保します。
3. **Offset X** と **Offset Z** で部屋と演技する位置を合わせます。**Rotation** は部屋全体を垂直軸の周りに回転させます。
4. **Ceiling**、**Walls**、**Floor** を個別に調整します。**Back** と **Edge** にも、それぞれ表面の設定があります。
5. 形状と表面を決めたら[ライティング](lighting)を設定します。屋内が明るくなりすぎる場合は、空からの環境光を下げます。

## 形状と外観 {#shape-and-appearance}

**Edge Radius** で角を丸め、**Edge Steps** で角の分割数、**Gap** で各面の間隔を調整します。5 つの面にはそれぞれマテリアルとテクスチャの設定があります。**Wall Shadow**、**Edge Shadow**、**Ceiling Shadow** で面ごとに影を切り替えられます。

プリセットには **Projector Screen Far**、**Projector Screen Near**、**Emissive Screen**、**Gloss Circle** もあります。プリセットを選ぶと形状と外観が変わります。[スクリーン](screen)は別の道具で、動画の再生は[ビデオプレーヤー](video_player)で操作します。

完成した部屋とシーン全体は、[シーンを保存](save_scene)から保存できます。

## 表面の設定リファレンス {#settings-reference}

各面の詳細と既定値は「設定リファレンス」タブで確認できます。

### トゥーンシェーダー {#toon-shader}

**Shading** と **Shadow** で明暗、**Outline** で輪郭線の太さ、**Ambient** で補助光を調整します。**Highlight Area**、**Soft Highlight**、**Shadow Area**、**Soft Shadow** で明暗の範囲と境界を変えます。**Specular** と **Soft Specular** は光沢を調整します。HDRP 以外では **Receive Shadow** でほかの物体から影を受けるか設定できます。

### 特殊シェーダー {#special-shader}

**Mode** で、既定のシェーダー（Off）、ガラスの屈折（Refraction Thick/Thin）、輪郭のみ（Outline）、ライティングなし（Unlit）、実験用（Experiment）を選びます。**Refraction** は屈折率を、**Thickness** は薄いガラスの厚みの見え方を調整します。

### オーディオビジュアライザー {#audio-visualizer}

リングの配置やテクスチャは **Audio Visualizer** で調整します。**Ring Color**、**Background Color**、**Foreground Color** で各色と発光の強さを設定します。自動更新を有効にすると発光が音楽のビートに反応します。
