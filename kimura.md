## 2018-02-25

* [Google AIY Voice Kit](https://www.switch-science.com/catalog/3550/)を紹介した 👍 
* ScratchDayでやりたいことを考えよう

### やること

- [ ] [aiy.assistant PYTHON API REFERENCE](https://aiyprojects.withgoogle.com/voice#makers-guide-1-2--python-api-reference)のサンプルを作る
  - [ ] [aiy.voicehat 🔘 ](https://github.com/google/aiyprojects-raspbian/blob/aiyprojects/src/aiy/voicehat.py)
  - [ ] [aiy.audio 🔉 ](https://github.com/google/aiyprojects-raspbian/blob/aiyprojects/src/aiy/audio.py)
  - [ ] [aiy.cloudspeech 💬 ](https://github.com/google/aiyprojects-raspbian/blob/aiyprojects/src/aiy/audio.py)

###  aiy.voicehat

ボタンとLEDの制御

#### aiy.voicehat.get_button()

呼び出し側でイベントのループを作り忘れないこと。

```py3
from __future__ import print_function
import aiy.voicehat as voicehat

def _on_button_pressed():
    print("Pushed")

button = voicehat.get_button()

if __name__ == "__main__":
    button.on_press(_on_button_pressed)
    while True:
        pass
```

* aiy.voicehat.get_led()

---
