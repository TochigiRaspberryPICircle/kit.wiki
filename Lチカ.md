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