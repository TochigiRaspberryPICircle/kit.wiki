# Pico + MPU-6050 ドローン制御実験（LED版）

## checklist
- [ ] mameさんのコード https://gist.github.com/mame-n/001ce4f8efb16e9953563a3c39e8e51a
- [ ] MPU-6050配線確認
- [ ] I2C通信確認
- [ ] 加速度値取得
- [ ] Pitch/Roll計算
- [ ] LED制御
- [ ] ジャイロ追加
- [ ] PID導入
- [ ] ESC接続
- [ ] モーターテスト

## 目的

* MPU-6050から姿勢情報が取得できる
* 傾きを計算できる
* 傾きに応じて制御値を出せる
* 後でLEDをモーター制御へ置き換えられる

今回は実際のモーターではなく、4つのLEDをモーター代わりとして使用する。

------------------------------------------------------------------------

## 完成イメージ

Picoを傾けると、傾いた方向のLEDが明るくなる。

* 前に傾ける → 前LED
* 後ろに傾ける → 後LED
* 左に傾ける → 左LED
* 右に傾ける → 右LED

LED → ESC → モーターへ発展予定

------------------------------------------------------------------------

# Step1 MPU-6050を接続する

## MPU-6050配線

```
  MPU-6050   Pico
  ---------- ------
  VCC        3V3
  GND        GND
  SDA        GP4
  SCL        GP5
```

## LED配線

```
  LED   Pico
  ----- ------
  前    GP10
  右    GP11
  後    GP12
  左    GP13
```

各LEDには220〜330Ω程度の抵抗を入れる。

------------------------------------------------------------------------

# Step2 I2C通信確認

``` python
from machine import Pin, I2C

i2c = I2C(
    0,
    sda=Pin(4),
    scl=Pin(5),
    freq=400000
)

print(i2c.scan())
```

期待値:

``` text
[104]
```

104 = 0x68

------------------------------------------------------------------------

# Step3 MPU-6050のデータ取得

``` python
from machine import Pin,I2C
import time

MPU=0x68

i2c=I2C(
    0,
    sda=Pin(4),
    scl=Pin(5),
    freq=400000
)

i2c.writeto_mem(MPU,0x6B,b'\x00')

def read_word(reg):
    data=i2c.readfrom_mem(MPU,reg,2)
    value=(data[0]<<8)|data[1]

    if value>=32768:
        value-=65536

    return value

while True:
    ax=read_word(0x3B)
    ay=read_word(0x3D)
    az=read_word(0x3F)

    print(ax,ay,az)

    time.sleep(0.2)
```

------------------------------------------------------------------------

# Step4 傾き計算

``` python
import math

roll=math.atan2(
    ay,
    az
)*180/math.pi

pitch=math.atan2(
    -ax,
    (ay*ay+az*az)**0.5
)*180/math.pi
```

------------------------------------------------------------------------

# Step5 LED制御

加速度・姿勢値からPWM出力してLEDをモーター代わりにする。

今後:

* Phase2: LED → ESC → モーター
* Phase3: ジャイロ追加
* Phase4: PID制御
* Phase5: プロペラ無しで実機テスト

## 注意

必ず次の順番で実験する:

``` text
プロペラなし
↓
LED
↓
モーターのみ
↓
プロペラ
```

### LEDで実験

```
from machine import Pin,I2C,PWM
import math
import time

MPU=0x68

i2c=I2C(
    0,
    sda=Pin(4),
    scl=Pin(5),
    freq=400000
)

i2c.writeto_mem(MPU,0x6B,b'\x00')

front=PWM(Pin(10))
right=PWM(Pin(11))
back=PWM(Pin(12))
left=PWM(Pin(13))

for led in [front,right,back,left]:
    led.freq(1000)

def set_led(pwm,value):

    value=max(0,min(value,1))

    pwm.duty_u16(
        int(value*65535)
    )

def read_word(reg):

    data=i2c.readfrom_mem(MPU,reg,2)

    value=(data[0]<<8)|data[1]

    if value>=32768:
        value-=65536

    return value

while True:

    ax=read_word(0x3B)/16384
    ay=read_word(0x3D)/16384
    az=read_word(0x3F)/16384

    roll=math.atan2(
        ay,
        az
    )*180/math.pi

    pitch=math.atan2(
        -ax,
        (ay*ay+az*az)**0.5
    )*180/math.pi

    scale=30

    set_led(
        front,
        max(0,pitch/scale)
    )

    set_led(
        back,
        max(0,-pitch/scale)
    )

    set_led(
        right,
        max(0,roll/scale)
    )

    set_led(
        left,
        max(0,-roll/scale)
    )

    time.sleep(0.05)

```

