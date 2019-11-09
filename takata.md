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



### セクション5: Design principles and basic concepts



### セクション6: Additional design considerations



### セクション7: Project 1: Design a simple breadboard power supply PCB



### セクション8: Project 2: Design a small Raspberry Pi HAT



### セクション9: Project 3: Arduino clone with build-in 512K EEPROM and clock



### セクション10: Recipes



### セクション11: Conclusion









