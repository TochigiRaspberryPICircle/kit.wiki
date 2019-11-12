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
- 82. 0610 - Introduction
  - .
- 83. 0615 - Project introduction
  - .
- 84. Did you download your free ebook?
  - .
- 85. 0620 - Project 1 parts
  - .
- 86. 0625 - Project 1 Schematic
  - .
- 87. 0627 - What you will learn
  - .
- 88. 0630 - Project 1 repository
  - .
- 89. 0635 - Schematic design with Eeschema
  - .
- 90. 0640 - Schematic design step 1 - Setup
  - ページ設定とgrid幅
    - grid幅は、UIが異なるため、設定できず
- 91. 0645 - Schematic design step 2 - Symbols
  - 必要な部品を追加
- 92. 0650a - Schematic design Step 3 - Arrange, Annotate
  - 回路図に合わせて配置し、annotate。
- 93. 0650b - Schematic design Step 3 - Associate
  - 部品を寸法および3D上で確認する
    - 部品を選択し、プロパティ
    - フットプリントのところをクリック
    - アイコンをクリック
    - ライブラリブラウザ起動
    - 寸法、3Dビューアで確認
  - フットプリントがない場合（Barrtl_Jack_Switch)
    - ライブラリブラウザ起動
    - Connector_BarreJack->BarreJack CUI_PJ-102AH_Horizontal
    - ダブルクリックで選択し、定数が変わることを確認
    - ライブラリブラウザ起動
  - 回路図シンボルへPCBフットプリントを関連を選択（虫の右のアイコン）
    - 各部品のフットプリントのアサインを確認
    - Capacitorを選ぶ
      - C1 -> Capacitor_THT : No70
      - ![sec7_93_0650b_Schematic_design_step3_1](https://user-images.githubusercontent.com/13715724/68673135-6242ce00-0596-11ea-9114-cc29a51e1a01.PNG)
    - その他の部品も選択する
    - digikeyのみ注意
      - digikeyのデバイスは、githubより取ってくる必要あり
        - https://github.com/Digi-Key/digikey-kicad-library
        - importの仕方は、下記を参照のこと
          - https://forum.digikey.com/t/importing-the-digi-key-kicad-library-into-kicad-5-0-0/4075
    - ![sec7_93_0650b_Schematic_design_step3_2](https://user-images.githubusercontent.com/13715724/68679369-15192900-05a3-11ea-9297-4a41a776dd83.PNG)
- 94. 0655 - Schematic design Step 4 - Wiring
  - 基本的につなぐだけ
  - ネットを同じにすれば、物理的につながっていなくても大丈夫
- 95. 0660 - Schematic design Step 5 and 6 - Nets and Electrical Rules Check
  - 詰まるとこなし
- 96. 0670 - Schematic design Step 7 - Comments
  - 詰まるとこなし
- 97. 0675 - Schematic design Step 8 - Netlist
  - 詰まるとこなし
- 98. 0685 - Layout design Step 1 - Setup
  - .
- 99. 0690 - Layout design Step 2 - Outline and constraints
  - .
- 100. 0695 - Layout design Step 3 - Place components
  - .
- 101. 0700 - Layout design Step 4 - Route
  - .
- 102. 0705 - Layout design Step 5 - Copper fills
  - .
- 103. 0710 - Layout design Step 6 - Silkscreen
  - .
- 104. 0715 - Layout design Step 7 - Design Rules Check
  - .
- 105. 0720 - Layout design Step 8 - Manufacture
  - .

### セクション8: Project 2: Design a small Raspberry Pi HAT


- 106. 0730 - Introduction
  - .
- 107. 0735 - List of parts
  - .
- 108. 0740 - Learning outcomes
  - .
- 109. 0745 - Project repository
  - .
- 110. 0755 - Schematic design Step 1 - Setup
  - .
- 111. 0760 - Schematic design Step 2 - Symbols
  - .
- 112. 0765 - Schematic design Step 3 - Arrange Annotate Associate
  - .
- 113. 0770 - Schematic design Step 4 - Wiring
  - .
- 114. 0775 - Schematic design Step 5 & 6 - Nets & ERC
  - .
- 115. 0785 - Schematic design Step 7 & 8 - Comments & Netlist
  - .
- 116. 0800 - Layout design Step 1 - Setup
  - .
- 117. 0805a - Layout design Step 2 & 3 - Outline and placement Part 1
  - .
- 118. 0805b - Layout design Step 2 & 3 - Outline and placement Part 2
  - .
- 119. 0815a - Layout design Step 4 - Routing
  - .
- 120. 0815b - Layout design Step 4 - Wiring
  - .
- 121. 0820 - Layout design Step 5 - Copper fills
  - .
- 122. 0825a - Layout design Step 6 & 7 - Silkscreen and DRC
  - .
- 123. 0825b - Layout design Step 6 & 7 - Correct the header error
  - .
- 124. 0825c - Layout design Step 6 & 7 - Complete silkscreen
  - .
- 125. 0835 - Layout design Step 8 - Manufacturing
  - .

### セクション9: Project 3: Arduino clone with build-in 512K EEPROM and clock

- 126. 0840 - Introduction
  - .
- 127. 0850 - Git repository
  - .
- 128. 0860 - Schematic design Step 1 - Setup
  - .
- 129. 0865a - Schematic design Step 2 - Root sheet symbols
  - .
- 130. 0865b - Schematic design Step 2 - Connector sheet symbols
  - .
- 131. 0865c - Schematic design Step 2 - Import a schematic symbol library
  - .
- 132. 0865d - Schematic design Step 2 - Create custom symbol
  - .
- 133. 0865e - Schematic design Step 2 - Added missing crystals
  - .
- 134. 0870a - Schematic design Step 3 - Arrange and Annotate
  - .
- 135. 0870b - Schematic design Step 3 - Associate
  - .
- 136. 0870c - Schematic design Step 3 - Component values
  - .
- 137. 0875a - Schematic design Step 4 - Hierarchical labels and pins
  - .
- 138. 0875b - Schematic design Step 4 - Wiring the connectors sheet
  - .
- 139. 0875c - Schematic design Step 4 - Wiring the root sheet
  - .
- 140. 0885 - Schematic design Step 5 - Comments
  - .
- 141. 0890 - Schematic design Step 8 - Netlist
  - .
- 142. 0892 - Git checkout example
  - .
- 143. 0900 - Pcbnew setup
  - .
- 144. 0905a - Steps 2 and 3 - 1st version of placement
  - .
- 145. 0905b - Steps 2 and 3 - 2nd version of placement
  - .
- 146. 0907 - Install FreeRouting
  - .
- 147. 0915 - Routing in 2 layers
  - .
- 148. 0920 - Routing in 4 layers
  - .
- 149. 0930 - Copper fill
  - .
- 150. 0935 - Silkscreen
  - .
- 151. 0945 - Manufacture
  - .

### セクション10: Recipes

- 152. 0955a - How to install a third party symbol library
  - .
- 153. 0955b - How to install a third party footprint library
  - .
- 154. 1005 - How to create a custom graphic
  - .
- 155. 1045a - How to create a custom footprint Introduction
  - .
- 156. 1045b - How to create a custom footprint Step 1 Fabrication Layer
  - .
- 157. 1045c - How to create a custom footprint Step 2 Pads
  - .
- 158. 1045d - How to create a custom footprint Step 3 Courtyard
  - .
- 159. 1045e - How to create a custom footprint Step 4 Silkscreen & conclusion
  - .
- 160. 1135 - How to install 3D shapes
  - .

### セクション11: Conclusion

- 161. Congratulations!
  - .
- 162. KiCad Like a Pro 2e (ebook) and other courses from - Tech Explorations
  - .







