まずは参考になりそうなURLを貼ってみる


# URL
* http://blog.e-photographer.net/raspberry-pi-sc1602-sc2004?lang=ja
* http://blogs.zealot.co.jp/archives/530
* http://nopnop2002.webcrow.jp/GPIO-LCD/GPIO-LCD-1.html

# はんだ付けについて
* 後で書く https://github.com/TochigiRaspberryPICircle/kit/issues/6

# ソースコード
```
import RPi.GPIO as GPIO
import time
from liquidcrystal import LiquidCrystal

GPIO.setwarnings(False)	# Suppress warnings

# lcd = LiquidCrystal( 7, 8, 25, 24, 23, 18 )
lcd = LiquidCrystal( 6, 5, 22, 27, 17, 4 )

lcd.clear()
lcd.setCursor( 0, 0 )
lcd.write( "Hello World!" )

counter = 1
while 1:
	lcd.setCursor( 0, 1 )
	lcd.write( str(counter) )
	counter += 1
	time.sleep(1.0)

```
参考URL<br>
http://www.hiramine.com/physicalcomputing/raspberrypi/rpigpio_lcd.html

### 他にもこういうのもあったよ。
* http://raspi.seesaa.net/archives/201505-1.html
* https://github.com/Depaulicious/python-liquidcrystal