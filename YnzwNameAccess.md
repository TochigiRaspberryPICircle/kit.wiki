# 同一ネットワークなら名前でアクセスしたいー

## 参考
* http://dounokouno.com/2014/03/02/raspberry-pi-airplay02/

## 前提
* sshが設定済み

## やったこと
1.avahi-daemonのインストール

```
   sudo apt-get install avahi-daemon
``` 

2.host名つける

``` 
   $ sudo vi /etc/hostname
   hogehoge #好きな名前
``` 

3./etc/hostsを編集

```
   $ sudo vi /etc/hosts
   127.0.0.1  hogehoge #hostnameでつけた名前
```

4.avahiサービスを作成(これはやらなくてもよくなったみたい)

```
   $ sudo cp /etc/avahi/services/udisks.service /etc/avahi/services/ssh.service
   $ sudo vi /etc/avahi/services/ssh.service
   <?xml version="1.0" standalone='no'?><!--*-nxml-*-->
   <!DOCTYPE service-group SYSTEM "avahi-service.dtd"> 
                                                       
   <!-- This file is part of udisks -->                
                                                       
   <service-group>                                     
     <name replace-wildcards="yes">%h</name>           
                 
     <service>                                         
       <type>_ssh._tcp</type>                          
       <port>22</port> 
     </service>       
   </service-group>   
```

5.avahi-daemon再起動（これも同様やらなくていいみたい）

```
    sudo /etc/init.d/avahi-daemon restart
```

5.1. avahi-daemonが起動しているか確認する
```
    service --status-all | grep avahi
```

6. 再起動

```
    sudo reboot
```

7.完成

```
    ssh -X -p 22 pi@hogehoge.local
```