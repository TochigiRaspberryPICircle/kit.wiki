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
> sudo diskutil unmountDisk /dev/{SDカードのdisk}
```

* rasbianをダウンロード
   * https://www.raspberrypi.org/downloads/raspbian/

* SDカードに書込み

```
> sudo dd bs=1m if=2018-03-13-raspbian-stretch.img of=/dev/{SDカードのdisk}
```
