# とはなにか？
* ボタンを押すことで絶縁のON/OFFができる装置みたいなの？
* 子供の電池を使うようなおもちゃに後付けして使える
* 知育や、発達障がいなどで使われている

# URL
* キットがある
* https://www.escor.co.jp/products/products_item_E_kit_BD_adapter13.html

# 2021.08.22 ラズパイ会

## 要件メモ

- 授業で使うことを想定している
- 10台程度準備できれば良い
- 持ち運びできるもの
- 電池駆動できること
  - コンセント接続はNG
  - モバイルバッテリーはOK
  - 毎日充電するのはOK
  - １単元あたり２０分程度（とりあえず５時間持つこと）
- 起動について
  - 最初の起動に時間がかかるのはok
- ターゲット（おもちゃ）との接続方法
  - 有線・無線可
  - わかりやすさとして有線が良いと考える
- 入力部は購入済み
  - BDアダプタ用スイッチ
  - USB接続用スイッチ
- ターゲット
  - 使用するおもちゃは決めた方が良い
    - モノによって改造するのは大変
  - 黄色いくまのおもちゃ
    - 電源のON/OFFで動作するので簡単
    - この系のおもちゃが良い
  - ダンシングキャット
    - 有名なおもちゃとのこと

## 事前にやった方がいいことメモ

- ラズパイ関連
  - スイッチング回路の作成
    - NCHパワーMOSFET
    - 抵抗
  - USBデバイスのイベントの取り方
    - デバドラから取れるようにする
    - USBデバイスの型名がわかれば調べる
  - 電池動作の確認
  - 起動確認
- インターフェース関連
  - BDアダプタの自作
  - コネクタの検討
  - スイッチデバイスの検討
    - モーメンタリとか

### スイッチング回路メモ

![](https://i.gyazo.com/d0326000049561ca0389fa96f497c391.png)


# 2021.09.26 ラズパイ会

## メモ

- USBスイッチ
  - https://www.at-mall.com/products/usb-switch
- Tinkercad - 回路シミュレータ
  - スイッチング回路のシミュレーションは可能かも


## 次回

- USBスイッチを経由し、LEDの点灯

## 参考メモ

```python
import sys

DEVICE = """/dev/input/by-id/usb-413d_2107-event-mouse"""
dev = InputDevice(DEVICE)
dic = my_dev_dict[detect_key]["dic"]

while True:

    # wait for keypad command
    r, w, x = select([dev], [], [])

    # read keypad        
    for event in dev.read():
        if event.type==1 and event.value==1:
            print(event)
```
改造後のコード
```python
from evdev import InputDevice
import sys

DEVICE = """/dev/input/by-id/usb-SEM_USB_Keyboard-event-kbd"""
dev = InputDevice(DEVICE)

while True:

    # wait for keypad command
    for event in dev.read_loop():
        print("Hello")
        if event.type==1 and event.value==1:
            print(event)
```

連動バージョン
```python
from evdev import InputDevice
import sys
from gpiozero import LED
from gpiozero.pins.pigpio import PiGPIOFactory

DEVICE = """/dev/input/by-id/usb-SEM_USB_Keyboard-event-kbd"""
dev = InputDevice(DEVICE)

# 各ピンをLED設定
PIN_LED = 20

factory = PiGPIOFactory()
led = LED(PIN_LED, pin_factory=PiGPIOFactory())

while True:

    # wait for keypad command
    for event in dev.read_loop():
        # print("Hello")
        if event.type==1 and event.value==1:
            print(event)
            if event.code == 30:
                # power on
                led.on()
            elif event.code == 31:
                # power off
                led.off()
```


=== MOSFET
- https://www.shindengen.co.jp/products/semi/column/basic/mosfet/mosfet.html
- https://www.alldatasheet.com/view.jsp?Searchword=20N06
