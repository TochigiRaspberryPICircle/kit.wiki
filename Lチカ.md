# ラズパイピン表記

```
pi@raspberrypi:~$ gpio readall
 +-----+-----+---------+------+---+---Pi 3B+-+---+------+---------+-----+-----+
 | BCM | wPi |   Name  | Mode | V | Physical | V | Mode | Name    | wPi | BCM |
 +-----+-----+---------+------+---+----++----+---+------+---------+-----+-----+
 |     |     |    3.3v |      |   |  1 || 2  |   |      | 5v      |     |     |
 |   2 |   8 |   SDA.1 | ALT0 | 1 |  3 || 4  |   |      | 5v      |     |     |
 |   3 |   9 |   SCL.1 | ALT0 | 1 |  5 || 6  |   |      | 0v      |     |     |
 |   4 |   7 | GPIO. 7 |   IN | 1 |  7 || 8  | 1 | ALT5 | TxD     | 15  | 14  |
 |     |     |      0v |      |   |  9 || 10 | 1 | ALT5 | RxD     | 16  | 15  |
 |  17 |   0 | GPIO. 0 |   IN | 0 | 11 || 12 | 0 | IN   | GPIO. 1 | 1   | 18  |
 |  27 |   2 | GPIO. 2 |   IN | 0 | 13 || 14 |   |      | 0v      |     |     |
 |  22 |   3 | GPIO. 3 |   IN | 0 | 15 || 16 | 0 | IN   | GPIO. 4 | 4   | 23  |
 |     |     |    3.3v |      |   | 17 || 18 | 0 | IN   | GPIO. 5 | 5   | 24  |
 |  10 |  12 |    MOSI | ALT0 | 0 | 19 || 20 |   |      | 0v      |     |     |
 |   9 |  13 |    MISO | ALT0 | 0 | 21 || 22 | 0 | IN   | GPIO. 6 | 6   | 25  |
 |  11 |  14 |    SCLK | ALT0 | 0 | 23 || 24 | 1 | OUT  | CE0     | 10  | 8   |
 |     |     |      0v |      |   | 25 || 26 | 1 | OUT  | CE1     | 11  | 7   |
 |   0 |  30 |   SDA.0 |   IN | 1 | 27 || 28 | 1 | IN   | SCL.0   | 31  | 1   |
 |   5 |  21 | GPIO.21 |   IN | 1 | 29 || 30 |   |      | 0v      |     |     |
 |   6 |  22 | GPIO.22 |   IN | 1 | 31 || 32 | 0 | IN   | GPIO.26 | 26  | 12  |
 |  13 |  23 | GPIO.23 |   IN | 0 | 33 || 34 |   |      | 0v      |     |     |
 |  19 |  24 | GPIO.24 |   IN | 0 | 35 || 36 | 0 | IN   | GPIO.27 | 27  | 16  |
 |  26 |  25 | GPIO.25 |   IN | 0 | 37 || 38 | 0 | IN   | GPIO.28 | 28  | 20  |
 |     |     |      0v |      |   | 39 || 40 | 0 | IN   | GPIO.29 | 29  | 21  |
 +-----+-----+---------+------+---+----++----+---+------+---------+-----+-----+
 | BCM | wPi |   Name  | Mode | V | Physical | V | Mode | Name    | wPi | BCM |
 +-----+-----+---------+------+---+---Pi 3B+-+---+------+---------+-----+-----+
```



# Lチカ

```
import RPi.GPIO as GPIO
import time

# pin settings
PIN_RED_LED = 16
PIN_GREEN_LED = 20
PIN_BLUE_LED = 21

LED_DICT = {
    "red" : PIN_RED_LED,
    "green" : PIN_GREEN_LED,
    "blue" : PIN_BLUE_LED,
}


def main():
    # pin -> out
    GPIO.setmode(GPIO.BCM)  
    for key in LED_DICT:
        GPIO.setup(LED_DICT[key], GPIO.OUT)

    try:
        for _ in range(100):
            for key in LED_DICT:
                GPIO.output(LED_DICT[key], GPIO.HIGH)
                print("LED ON - ", key)
                time.sleep(0.5)
                GPIO.output(LED_DICT[key],GPIO.LOW)
                print("LED OFF - ", key)
                time.sleep(0.5)
    except KeyboardInterrupt:
      GPIO.cleanup()
      print("stop")

if __name__ == "__main__":
    main()


```


# LED - pwm

```
import RPi.GPIO as GPIO
import time

# pin settings
PIN_RED_LED = 16
PIN_GREEN_LED = 20
PIN_BLUE_LED = 21

LED_DICT = {
    "red" : PIN_RED_LED,
    "green" : PIN_GREEN_LED,
    "blue" : PIN_BLUE_LED,
}

def main():
    # pin -> out
    GPIO.setmode(GPIO.BCM)  
    GPIO.setup(LED_DICT["blue"], GPIO.OUT)
    pig = GPIO.PWM(LED_DICT["blue"], 50)

    pig.start(7.25)

    pig.ChangeDutyCycle(2.5)
    time.sleep(1)
    pig.ChangeDutyCycle(7.25)
    time.sleep(1)
    pig.ChangeDutyCycle(12)
    time.sleep(1)

    pig.stop()
    GPIO.cleanup()


if __name__ == "__main__":
    main()
```

# ブザー

## pigpioのインストール

```
$ sudo apt update
$ sudo apt upgrade
$ sudo apt install pigpio python3-pigpio
$ sudo systemctl enable pigpiod.service    # ラズパイ再起動時に pigpiod を自動的に起動させます
$ sudo systemctl start pigpiod             # いますぐ pigpiod を起動
```


https://github.com/kotaproj/supportPiJig/wiki/020_%E3%82%B5%E3%83%B3%E3%83%97%E3%83%AB%E3%83%97%E3%83%AD%E3%82%B0%E3%83%A9%E3%83%A0#anchor_beep
