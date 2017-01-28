## インストール

1. open jtalkとその周辺

```
  $ sudo apt-get -y install open-jtalk libhtsengine1 open-jtalk-mecab-naist-jdic hts-voice-nitech-jp-atr503-m001
```

2. 試しに
* USBサウンドカードからの出力だったので、aplayがの設定で少し詰まった。

```
  音声ファイルの作成
  $ echo "こんにちは" | open_jtalk -x /var/lib/mecab/dic/open-jtalk/naist-jdic -m /usr/share/hts-voice/nitech-jp-atr503-m001/nitech_jp_atr503_m001.htsvoice -ow ~/ojtalk.wav

  再生
  $ aplay -D plughw:0,0 ojtalk.wav 
```

## URL

* http://deviceplus.jp/hobby/raspberrypi_entry_020/
* http://qiita.com/lutecia16v/items/8d220885082e40ace252

##音声作れる
* http://open-jtalk.sp.nitech.ac.jp

