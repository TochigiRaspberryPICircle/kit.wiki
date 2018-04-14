* 参考ページ
   * https://qiita.com/onlyindreams/items/acc70807b69b43e176bf

# macから
* SDカードをさす
* terminalを起動して、SDカードがあるdiskを確認しておく

```
> diskutil list
```

* Unmountする
```
> sudo diskutil unmountDisk /dev/{SDカードが刺さっているdisk}
```

* rasbianをダウンロード
   * https://www.raspberrypi.org/downloads/raspbian/

