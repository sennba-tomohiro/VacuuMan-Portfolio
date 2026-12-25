# VacuuMan-Portfolio
<link rel="stylesheet" href="style.css">


### 掃除機で部屋を綺麗にする3Dアクションゲーム
![プレイ動画](movie/mainGame.gif)

## ゲームコンセプト

掃除機を使って部屋に落ちているゴミを集め、
ゴミ箱に捨てて部屋をきれいにする3Dアクションゲームです。  


# 目次

| NO. | セクション |
|:---:|:---|
| 1 | [自己紹介](#1-自己紹介) |
| 2 | [作品概要](#2-作品概要) |
| 3 | [ゲーム紹介](#3-ゲーム紹介) |
| 4 | [担当コード](#4-担当コード) |
| 5 | [技術紹介](#5-技術紹介) |
| 6 | [今後の実装予定](#6-今後の実装予定) |

## 1. 自己紹介
- 名前 : 仙波 知裕 (せんば ともひろ)

- 学校 : 河原電子ビジネス専門学校 ゲームクリエイター科

- メール : ca01254010@st.kawahara.ac.jp


 ## 2. 作品概要

| 項目 | 内容 |
|:---|:---|
| **タイトル** | VacuuMan |
| **ジャンル** | 3D アクションゲーム |
| **制作人数** | 1人 |
| **制作期間** | 2026年9月 ～ 現在 |
| **プレイ人数** | 1人 |
| **対応ハード** | PC（Windows 11） |
| **コントローラー** | Xbox 360 コントローラー |

### 🔗リンク
| 項目 | リンク |
|:---|:---|
| **GitHub** |　[VacuuMan/Portfolio](https://github.com/sennba-tomohiro/VacuuMan-Portfolio)
| **YouTube** | [VacuuMan](https://www.youtube.com/watch?v=qSUyE67EL3I)
### 使用ツール

| カテゴリ | ツール |
|:---|:---|
| **エンジン** | 学内エンジン(k2Engine) |
| **エディタ** | Visual Studio 2026 |
| **使用言語** | C++,HTML |
| **3Dモデル** | 3ds Max 2026 |
| **エフェクト** | Effekseer |
| **画像編集** | Adobe Photoshop, Python |
| **バージョン管理** | GitHub,Fork |


## 3. ゲーム紹介
### 🎮コンセプト

| 項目 | 内容 |
|:---|:---|
| **コンセプト** | 掃除機を使って部屋に落ちているゴミを集めるアクションゲーム。
| **コアループ** | 部屋に落ちているごみをゴミ箱に入れて、部屋を素早く綺麗にする。
|**差別化ポイント** | 犬が登場することで掃除をするか犬をケージに格納するかを判断する。

### 🎥PV
ゲームの紹介映像です。
掃除機でゴミを吸う様子、集めたゴミをゴミ箱に格納する処理などをまとめて紹介しています。

動画のURL : https://www.youtube.com/watch?v=qSUyE67EL3I

## ■４分割エリア

![4分割エリア](movie/DivideArea.gif)
 - 私がこのゲームを非常勤の先生に紹介した際に、「ただ掃除をするだけのゲーム」「今のままだと戦略性があんまりない」というご指摘を受け、ステージのエリアを４分割にする実装をしました。

 - エリア内のゴミが全てなくなるとエリアを確保したことになりゴミがないことが分かるような仕組みにしました。

 - この実装によりどこのエリアから綺麗にするかという戦略性を持たせることもできました。

## ■確保エフェクト
![確保エフェクト](movie/CleanArea.gif)
 - エリアを確保したことが分かるように緑の確保エフェクトを実装しました。

 - この実装によりエリア内にゴミがないことが分かるようになりました。

## ■犬の格納
### 吸い込み
![犬を吸い込み](movie/Dog_Suction.gif)
  - 走り回っている犬を掃除機で吸っている状態で近づくと、犬を掃除機に引っ付けることが出来ます。    
### 犬の運搬
![犬の運搬](movie/Dog_Carry.gif)
 - 犬をケージに運んでいる間は、掃除機が使えないのでいつ犬をケージに運ぶのかが大事になっています。

 - 移動速度も低下しているので、運ぶのが難しくなっています。  
### 犬の格納  
![犬の格納](movie/Dog_Store.gif)

 - ケージに格納することが出来たら、犬がゴミを落とさなくなるので掃除に集中することが出来ます。


## 4. 担当コード
以下は私が担当したコードファイルの一覧です。  
ファイルパスはGameフォルダからの相対パスで記録しています。  
🤖がついているファイルはAIに生成してもらったコードです。




<details>
<summary>自分で実装したファイル一覧</summary>

### Game/Source/Actor

Actor.h  \
Actor.cpp

### Game/Source/Actor/Stage

Stage.h  
Stage.cpp

### Game/Source/Actor/VacuumCleaner

VacuumCleaner.h  

VacuumCleaner.cpp


### Game/Source/Actor
Actor.h  
Actor.cpp

### Game/Source/Actor/Character  
Character.h  
Character.cpp

### Game/Source/Actor/Stage  
Stage.h  
Stage.cpp  
Trash.h  
Trash.cpp  

### Game/Source/Actor/VacuumCleaner
VacuumCleaner.h  
VacuumCleaner.cpp  

### Game/Source/Actor/Character/Player
Player.h  
Player.cpp  
### Game/Cage
Cage.h  
Cage.cpp

### Game/CountDown
CountDown.h  
CountDown.cpp

### Game/EffectManager
EffectManager.h  
EffectManager.cpp

### Game/GameScene
Game.h  
Game.cpp  
GameClear.h  
GameClear.cpp  
GameOver.h  
GameOver.cpp  
 
Title.h  
Title.cpp

### Game/GameTimer
GameTimer.h  
GameTimer.cpp

### Game/Score
Score.h  
Score.cpp
### Game/SoundManager
SoundManager.h  
SoundManager.cpp
### Game/TransForm
TransForm.h  
TransForm.cpp
### Game/TrashBox
TrashBox.h  
TrashBox.cpp

### Game/Cage
Cage.h  
Cage.cpp

</details>

<details>
<summary>🤖AIを活用したファイル一覧</summary>

### Game/Source/Actor/Character/Dog

Dog.h
Dog.cpp

- AIへの指示：犬がステージ内を移動し、ゴミを発生させるタイミングやケージに戻す処理の実装を依頼しました。
- 確認したこと：犬の移動先の決定、移動処理、ゴミの発生タイミング、ケージに戻した際の動作を確認しました。
- 修正・調整：実際のゲーム画面で犬の移動速度やゴミの発生タイミングを調整し、掃除の妨害要素として機能するようにしました.

### Game/Source/Actor/Stage

TrashManager.h
TrashManager.cpp

- AIへの指示： ステージ内のゴミを管理し、ゴミの生成や削除を一括で行う処理、配置を行う処理の実装を依頼しました。
- 確認したこと： ゴミの配置数や生成位置、削除後の管理状態を確認しました。
- 修正・調整： 実際のゲーム画面でゴミの配置を確認し、ステージ内に適切に配置されるよう調整しました。

### Game/Pause
Pause.h  
Pause.cpp    
- AIへの指示： ポーズ画面の表示・非表示や、ゲームの一時停止・再開を行い、選ばれていない箇所を暗くする処理の実装を依頼しました。
- 確認したこと： ポーズ中にプレイヤーやゲーム内の時間が停止するか、再開時に正常に動作するかの確認をしました。
- 修正・調整： ポーズ画面の切り替えとゲームの再開処理が正しく連動するように調整しました。  

SoundPause.h  
SoundPause.cpp  

- AIへの指示： ポーズ中にゲーム内のBGMやSEを一時停止する処理や、音量の調整が出来る処理の実装を依頼しました。
- 確認したこと： ポーズ時とゲーム再開時に、音声が正しく停止・再生され、調整できるかの確認をしました。
- 修正・調整： ゲームの進行状態に合わせて音声の停止・再開され、音量の調整が行われるように調整しました。



### Game/CleanRate
CleanRate.h  
CleanRate.cpp

- AIへの指示： ゴミ箱に捨てたゴミの数に応じて、部屋の達成率を計算する処理の実装を依頼しました。
- 確認したこと： ゴミを捨てた際に達成率が正しく増加するか、クリア条件の判定が正しく行われるかを確認しました。
- 修正・調整： ゴミを捨てたタイミングで達成率が更新されるように調整しました。

### Game/GameCamera
GameCamera.h  
GameCamera.cpp

- AIへの指示： プレイヤーの位置に合わせてカメラを俯瞰にして見せる処理の実装を依頼しました。
- 確認したこと： カメラがどの位置から、画面の表示位置が適切か確認しました。
- 修正・調整： プレイヤーとカメラの位置関係を確認し、ゲーム画面が見やすくなるよう調整しました。

### Game/k2Engine
AnimSpriteRender.h  
AnimSpriteRender.cpp

- AIへの指示： 連番DDS画像を時間経過に合わせて切り替える処理の実装を依頼しました。
- 確認したこと： 画像の切り替わる順番や再生速度、ループ処理を確認しました。
- 修正・調整： 実際のゲーム画面で動作を確認し、ロード処理とゲーム開始のタイミングを調整しました。

### Game/HeldTrashUI
HeldTrashUI.h  
HeldTrashUI.cpp　

- AIへの指示： プレイヤーが吸い込んだゴミの所持数を画面に表示するUIの実装を依頼しました。
- 確認したこと： ゴミを吸い込んだ際やゴミ箱に捨てた際に、所持数が正しく更新されるか確認しました。
- 修正・調整： ゴミの所持状態とUIの表示が一致するように調整しました。

### Game/FakeTrash
FakeTrash.h  
FakeTrash.cpp　　
- AIへの指示： 犬が発生させる偽物のゴミを管理し、通常のゴミとは異なる処理を行う仕組みの実装を依頼しました。
- 確認したこと： 偽物のゴミが通常のゴミと区別され、意図した動作をするか確認しました。
- 修正・調整： 通常のゴミと誤認しないよう、吸い込みや判定の処理を調整しました。
### Game/GameScene
LoadingScene.h  
LoadingScene.cpp 

- AIへの指示： ロード画面の表示や、ロード完了後にゲーム画面へ切り替える処理の実装を依頼しました。
- 確認したこと： ロード中の画面表示や、ロード完了後のシーン切り替えが正しく行われるか確認しました。
- 修正・調整： ロード画面からゲーム画面へ正常に移行するように調整しました。
</details>

## 5. 技術紹介
### ◉.円形ゲージ
![円形ゲージ](sprite/gauge.png)

- 円形ゲージを実装するために、まずゲージの背景画像を作成します。
- 次にPythonを使用して、ゲージの進行部分となる画像を3.6度(360÷100)に切り取って作成します。
- Pythonを使用することで、度数を変更しても対応することが出来ます。
- 作成した画像を少しずつ回転させ、ゴミを捨てた割合に応じて描画することで、円形ゲージを表現しました。

### 🎥.GIFアニメーションの再生
![Gifアニメーションの再生](sprite/loading_flow.png)


- ロード中に掃除機を動かすため、AnimSpriteRenderクラスを作成しました。
- GIFを直接扱えないため、29枚の連番DDS画像を時間経過に合わせて切り替えることで、アニメーションを再現しています。
- 時間経過でコマを切り替え、Gif画像の再生が終わるとゲームが始まるようにしました。
- ロード処理を分割して実行することで、1フレームごとの負荷を減らし、アニメーションが止まらないような工夫をしました。
- 連番パスをsprintf_sと%02dを使い、anim_01.dds〜anim_29.dds のパスをループで生成し、ファイルを1つずつ書く手間を削減しました。

### ◌.ゴミを置く場所の判定
![ゴミを置く場所の判定](sprite/ray.png)
 - 空中から真下にレイを飛ばし、最初に当たった高さが床 〜 カーペットの間だと「上に何もない」と判定し、ゴミを設置。
 - 中心+上下左右の5点すべてが床ならOK(ゴミの半径ぶん家具に食い込まないように判定)
 - 他のごみと50以上離す(距離の2乗で比較し、sqrtを省いて高速化)ようにしている。
 - 100回まで引き直し、置ける場所が見つからなければ生成しない(無限ループの防止)


## 6. 今後の実装予定
 - 時間制限付きミッションの実装。
 - リザルト画面でスコアの反映。
 - 犬をケージに戻した後もケージから出てきて部屋を走り回るようにする。
 - 落ちているゴミの吸い込みやすさの変更。 

