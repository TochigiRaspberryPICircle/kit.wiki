# ラズパイのオリジナルHAT作り

## 手順
1. まずはラズパイでモータードライバーを動かす
2. CADの使い方を勉強する
3. 電子回路を設計する 
4. 電子回路を発注する
5. ためしてみる


## 必要なモノ
* [はんだごて](https://www.amazon.co.jp/はんだごて-ICONNTECHS-はんだごてセット-温度調節可能（220-450℃）精密半田ごて-電子DIY用/dp/B07PB15KDB/ref=sr_1_4_sspa?__mk_ja_JP=カタカナ&dchild=1&keywords=はんだごてセット&qid=1601190073&sr=8-4-spons&psc=1&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUEyUlhZSDRJM0xVTDA5JmVuY3J5cHRlZElkPUEwMDc4MTkxRTdIRTJDQ0g1WjZTJmVuY3J5cHRlZEFkSWQ9QTFIOFVVRDA0RFdTUE4md2lkZ2V0TmFtZT1zcF9hdGYmYWN0aW9uPWNsaWNrUmVkaXJlY3QmZG9Ob3RMb2dDbGljaz10cnVl)

* モータードライバーを動かすモノ（下のうちどちらか）
  * [アームクローラー](https://www.amazon.co.jp/タミヤ-楽しい工作シリーズ-No-228-アームクローラー工作セット-2chリモコンタイプ/dp/B0765XH643/ref=sr_1_1?__mk_ja_JP=カタカナ&crid=145FHNQVKP9YY&dchild=1&keywords=タミヤ+アームクローラー&qid=1601189532&sprefix=tamiya+アーム%2Caps%2C331&sr=8-1)
  * [カムプログラムロボット](https://www.amazon.co.jp/タミヤ-楽しい工作シリーズ-No-227-カムプログラムロボット-工作セット/dp/B073S47B11/ref=sr_1_12?__mk_ja_JP=カタカナ&dchild=1&keywords=Tamiya+ロボ&qid=1601196542&sr=8-12)

* [モータードライバーAE-DRV8835-S](https://akizukidenshi.com/catalog/g/gK-09848/)
* ラズパイ3B+ 以上


## インストールしておくもの
* KiCad(https://kicad-pcb.org/download/)
* freerouting(https://github.com/freerouting/freerouting/releases)

## HATに組み込むもの
* LED
* モータードライバー

## ハンズオン
* https://github.com/kotaproj/-Hands-on_ElectronicWork/wiki/KiCadハンズオン資料

## のせたいもの
### 必要なモノ
* モータードライバー
* モーター用の電源コネクタ
* モーター用の信号コネクタ 
* GPIOコネクタ

### それ以外
* ディスプレイ（I2C）
* I2C（センサー用）
* サーボモーターのコネクタ
* タクトスイッチを２個
* LEDを2個（抵抗）
* カメラ用の穴
* 圧電素子（音）

## 参照
* kotaproj
  * https://github.com/kotaproj/supportPiMotor/wiki
  * https://github.com/kotaproj/supportPiMotor/wiki/015_部品表
* NSカムロボ部 | https://na-s.jp/camrobo.html