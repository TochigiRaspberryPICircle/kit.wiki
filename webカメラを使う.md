* USBのカメラをつないだ
* lsusbで確認できる
* ssh だと、カメラからのキャプチャーはできなかった


### プログラムコード

```python:face-detect.py
from SimpleCV import Camera, Display
from time import sleep

capture = Camera(prop_set={'width':320, 'height': 240})
screen = Display(resolution=(320, 240))

while not screen.isDone():
    img = capture.getImage()
    faces = img.findHaarFeatures('face') 
    if faces:
        for face in faces:
            print "Face at: " + str(face.coordinates())
    else:
        print "No faces detected." frame.save(myDisplay)

    sleep(.1)
```