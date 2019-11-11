# PCB基板作成メモ

## 概要

- 基板作成のメモを残す。
- getting startedを見る限りでは難しい。
- 現状、Udemyで勉強中。
  - 作業の備忘録も含め記載する。

## 開発環境

- CADツール
  - KiCad - 無償で使えるCADソフト
    - http://www.kicad-pcb.org/
    - http://kicad.jp/translate/getting_started_in_kicad.pdf
- OS
  - Windows10 64bit
  - mac, ubuntuでも可能のようだ

## 作業の流れ

KiCadことはじめ - ドキュメント（getting started）の
Chapter2 - KiCad作業の流れを参照のこと

## よく使うショートカット

### Eeschema - 回路図の作成

| 内容 | ショートカット |
----|----
| Add Symbol | A |
| Rotate     | R |
| Drag Item  | G |
| Move Item  | M |
| Begin Wire | W |


### Pcbnew - 

| 内容 | ショートカット |
----|----
| Copy Item    | C |
| Rotate       | R |
| Drag Item    | G |
| Move Item    | M |
| Add New Track| W |

## Udemy - Tech Explorations KiCad Like a Pro 2nd edition視聴メモ

- Udemy有料動画 - Tech Explorations KiCad Like a Pro 2nd editionの視聴メモを記載
  - Uemyは定期的にセールを行っている
  - 個人的には、1600円以下なら買い
- セクション1 - 11まであり
  - セクション1: Introduction
  - セクション2: Getting started with PCB design
  - セクション3: A hands-on tour of KiCad with a simple project: Schematic Design
  - セクション4: A hands-on tour of KiCad with a simple project: Layout
  - セクション5: Design principles and basic concepts
  - セクション6: Additional design considerations
  - セクション7: Project 1: Design a simple breadboard power supply PCB
  - セクション8: Project 2: Design a small Raspberry Pi HAT
  - セクション9: Project 3: Arduino clone with build-in 512K EEPROM and clock
  - セクション10: Recipes
  - セクション11: Conclusion

### セクション1: Introduction

- 紹介
- 特記事項なし

### セクション2: Getting started with PCB design

- 8. 0040 - The PCB design process
  - 全体の流れの説明
- 各OSごとのインストール手順など


### セクション3: A hands-on tour of KiCad with a simple project: Schematic Design

- LEDx1, 抵抗x1のシンプルな回路作成のハンズオン
  - かなり丁寧（各項目の使いどころも説明）
- 本セクションの成果物
  - ![sec3_seikabutu](https://user-images.githubusercontent.com/13715724/68531486-f114d800-0355-11ea-9c3e-90aaebb26c2d.PNG)
- 各節のポイント
  - 14. 0060 - Introduction
    - .
  - 15. 0065 - Start Kicad
    - .
  - 16. 0070 - Start Eeschema for the first time
    - .
  - 17. 0085 - Eeschema mouse and hotkeys
    - ショートカットの説明。ここを見ないとあとで詰まる
  - 18. 0095 - Eeschema left toolbar
    - .
  - 19. 0105 - Eeschema right toolbar
    - .
  - 20. 0140 - Eeschema top toolbar
    - .
  - 21. 0150 - Eeschema top toolbar symbol editor and browser
    - .
  - 22. 0152 - Eeschema top toolbar footprint
    - .
  - 23. 0155 - Eeschema top toolbar annotator
    - アノテータにて、各デバイスに識別子を追加する
  - 24. 0160 - Eeschema top toolbar Electrical Rules Check
    - Electrical Rules Checkにて、各接続をチェックする
    - +5V, GNDには、'PWR_FLAG'をいれないとだめらしい↓
      - 回路図上の「Power Flag」の箇所は、「5V」と「GND」は電源である事を明示しています。
      - 「PWR_FLAG」は実際の部品ではなく、電源である事を明示するコンポーネントです。
      - http://www.kicad-de-kiban.net/archives/arduino4.html
  - 25. 0165 - Eeschema top toolbar Symbol and footprint associations
    - 実世界(real world)と紐づけ
    - footprint window経由で、LEDと抵抗を指定する
      - このとき3Dビューアで、実際に搭載される部品をみることができる
  - 26. 0170 - Eeschema top toolbar Netlist file
    - Netlistの出力の仕方について
    - 用語の定義：Netlist
      - ネットリストとは、電子回路における端子間の接続情報のデータのことである。
      - https://www.weblio.jp/content/%E3%83%8D%E3%83%83%E3%83%88%E3%83%AA%E3%82%B9%E3%83%88
    - 用語の定義：Netlist
    - 名前の付け方は、下記のようにしていた
      - スルーホール時は、LED_and_Resistor_board_TH.net
        - TH (Through hole) 
      - 表面実装時は、LED_and_Resistor_board_SMD.net
        - SMT (Surface mount technology) 
  - 27. 0172 - Eeschema top toolbar Bill of materials
    - デバイスとフットプリントとの関連づけの確認
    - BOMデータの掃き出し
      - https://ja.wikipedia.org/wiki/BOM_(%E9%83%A8%E5%93%81%E8%A1%A8)
  - 28. 0175 - Eeschema top toolbar Status bar
    - .
  - 29. 0180 - Eeschema Remaining menu items
    - .
- 所感
  - わかりやすい

### セクション4: A hands-on tour of KiCad with a simple project: Layout

- 概要
- 本セクションの成果物
  - .
- 各節のポイント
  - 30. 0185 - Pcbnew introduction
    - Pcbnewの使い方とか
  - 31. 0190 - The UI and the Layout Sheet
    - Pcbnewのレイアウト
  - 32. 0210 - Left toolbar
    - .
  - 33. 0215 - Top toolbar
    - .
  - 34. 0220 - Import the Netlist
    - ネットリストのインポート(虫アイコンの左)
      - 0170 - Eeschema top toolbar Netlist fileで作成したものをロード
      - インポートすると、LEDと抵抗のフットプリントが配置される
  - 35. 0230 - Design Rules Check
    - DRCコントロールを実行し、確認する(虫アイコン)
      - 実行すると接続されていないとなる
      - →接続されていないから
      - 次の節で接続する
  - 36. 0245 - Right toolbar and wiring
    - つなげたあとに、DRCでエラーが消える
    - どのレイヤーで接続しているか意識すること
      - 別レイヤー時は、Viaをいれる必要がある
      - 今回は、F.Cuでつなぐ
  - 37. 0250 - Standard mode and the Net highlighter
    - Net highlighterにて、どこが接続されているかを強調できる
  - 38. 0260 - Add footprint
    - 電源供給用に部品を追加する
    - ショートカット - oにて、Choose Footprint
      - ブラウザ経由で選択する
      - TerminalBlock - TerminalBlock_bornier-2を選択する
    - はまりどころ
      - TerminalBlockとLEDを接続しようとしてもできない
      - 以下の手順が必要
        - design rule checksをオフ(left barの一番上のアイコン)
        - メニューバー - legacy tool set.を選択する
        - この状態でショートカット - xにて、接続操作を行う
        - 接続後、design rule checksをオン
        - 接続後、mordern ruleをオン
    - ここまでの成果物
      - ![sec4_38_0260_add_footprint_1](https://user-images.githubusercontent.com/13715724/68531903-df81ff00-035a-11ea-8bf0-bcd0d16cd576.PNG)
      - ![sec4_38_0260_add_footprint_2](https://user-images.githubusercontent.com/13715724/68531905-e1e45900-035a-11ea-850b-2615a20e4758.PNG)
  - 39. 0275 - Edge cut
    - 図形ライン追加で、区切る
      - ラインで区切ったところが、成果物の範囲となる（基板小さくできる）
    - 円を追加で、穴をあけることができる
      - マウント用に使いたときに
    - 円弧を追加で、基板のエッジをまるくすることができる
    - ![sec4_39_0275_Edge_cut](https://user-images.githubusercontent.com/13715724/68536348-b716f680-0394-11ea-9569-9b5436bd5f4f.PNG)
  - 40. 0276 - Mounting holes
    - 左側は、円の追加から実施
    - 右側は、フットプリントの追加から実施
   	  - MountingHoleを選択する
   	    - MountingHole_2.5mm_Padを選択
   	    - MountingHole_2.5mm_Padを配置する
   	  - MountingHoleのプロパティを出す
   	    - サイズを5mm -> 2.5mmに変更する
   	    - pad部分の表面エリアがへる
    - 円の追加とフットプリントの追加の比較
   	  - 円は、穴の部分もpadなし
   	  - フットプリントは、穴の部分にpadあり
    - ![sec4_40_0276_Mounting_holes](https://user-images.githubusercontent.com/13715724/68536480-cbf48980-0396-11ea-8111-73fd255b5b53.PNG)
  - 41. 0277 - Copper fill zone
    - 選択できない場合、gridを細かくする
    - 塗りつぶしゾーンを追加を選択する
      - はまりどころ
        - このとき、F.Cuを選択していないと設定できない
        - レイヤーを意識すること
      - LayerをF.cuを選択する
      - +5Vを選択（回路図上の5V wireと同じ）
    - うまくいかない
      - 塗りつぶされない
      - 指定をB.Cuなら塗りつぶされる
      - 時間がかかりそうなので、いったん中断
    - うまくいかない2
      - 塗りつぶされないトリガーが分かった
        - 0260 - Add footprintにて、ruleをoffにして接続する部分があるとだめ
        - この部分がない状態で、fillすると意図した塗りつぶしがされる
    - うまくいかない3
      - 原因わかった - Padに対し、ネットリストの定義を割り当てる必要あり
        - Pad上のプロパティにて、+5V, GNDを設定する
        - これで解決。↓
        - ![sec4_41_027_copper_fill_zone_1](https://user-images.githubusercontent.com/13715724/68592844-5d6b1500-04d7-11ea-9fda-03ea57e400ef.PNG)
        - ![sec4_41_027_copper_fill_zone_2](https://user-images.githubusercontent.com/13715724/68592849-5fcd6f00-04d7-11ea-8e17-92c469403e94.PNG)
  - 42. 0280 - Graphics
    - F.SilkSで表面のシルク、B.SilkSで裏面のシルク
    - FootPrintのところから、ひな形のシルクをいれることができる
  - 43. 0285 - Text
    - テキスト追加から、シルクにテキストを入れることができる
  - 44. 0290 - Status bar
    - ノギスで長さをはかる
    - |<-N->|で長さをみる
  - 45. 0295 - Layers manager
    - Layers managerで必要なところだけの表示
    - 色変えたり
  - 46. 0305 - The File menu
    - .
  - 47. 0310 - The Edit menu
    - .
  - 48. 0315 - The View menu
    - .
  - 49. 0325 - The View menu Design Rules Editor
    - .
  - 50. 0330 - The View menu Layers Setup
    - .
  - 51. 0340 - The Place menu
    - .
  - 52. 0345 - The Route menu and Differential pairs
    - .
  - 53. 0350 - The Route menu and the Interactive Router
    - .
  - 54. 0355 - The Inspect menu and Design Rules Checker
    - .
  - 55. 0360a - Tools menu and Netlist
    - .
  - 56. 0360b - Tools menu and Update PCB from Schematic
    - .
  - 57. 0360c - Tools menu and Update Footprints from Library
    - .
  - 58. 0360d - Tools menu and Set Layer Pairs
    - .
  - 59. 0365 - Preferences menu Environment Variables and Footprint Libraries
    - .
  - 60. 0370 - Preferences menu General Settings, Display Options
    - .
  - 61. 0380 - The Help menu and Documentation
    - .


### セクション5: Design principles and basic concepts

- 日本語できいたほうがはやそうなので、スキップ

### セクション6: Additional design considerations

- 77. 0475 - Schematic design workflow
  - 改めて、回路設計のワークフロー 
- 78. 0520 - PCB layout workflow
  - 改めて、PCB design process
  - DRCは、Design Rules Checkの略
- 79. 0570 - Shape and size
  - マウントできるようにみたいな話
- 80. 0575 - Layers
  - 何層の基盤を作るか？という話
- 81. 0580 - Traces
  - 0.15mm以下だと、マニファクチャでけられる場合あり

### セクション7: Project 1: Design a simple breadboard power supply PCB



### セクション8: Project 2: Design a small Raspberry Pi HAT



### セクション9: Project 3: Arduino clone with build-in 512K EEPROM and clock



### セクション10: Recipes



### セクション11: Conclusion









