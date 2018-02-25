# WebOPIとは？
- WEBのインターフェースを介して、ラズパイを制御できるライブラリ
- これを使うことで、インターネットを使って、GPIOを制御できる
- 詳しくはここ http://webiopi.trouch.com

# インストール
- まずはバイナリをダウンロード
- 最後の更新は2015/02/10の"0.7.1"
- Terminalを起動して、適当なフォルダに移動して、以下のコマンドを実行

```
wget https://sourceforge.net/projects/webiopi/files/WebIOPi-0.7.1.tar.gz
```
- ダウンロードができたら、次はファイル解凍

```
tar xvzf WebIOPi-0.7.1.tar.gz
```

- フォルダーができているので移動して、移動後、修正パッチがあるのでダウンロードします

```
cd WebIOPi-0.7.1/
wget https://raw.githubusercontent.com/doublebind/raspi/master/webiopi-pi2bplus.patch
```

- パッチをダウンロードできたら、パッチの適用と、WebOPIのインストールを行う
```
patch -p1 -i webiopi-pi2bplus.patch
sudo ./setup.sh
```

- 最後に質問がくるがyしか、ないよなぁ...
```
Do you want to access WebIOPi over Internet ? [y/n]
```

# 設定と確認


# 参考ページ
- http://www.hiramine.com/physicalcomputing/rctank_raspi3_wifi/07_implementation.html