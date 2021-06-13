# 内容

RailsとGoogleMapsAPIを利用したサイトを通じて
地図サービスの作成手順を書いていきます。

# 準備

- Rails5
- cloud9
- GoogleMapApiKey取得方法

```
$ rails -v
Rails 5.0.0
```

```
$ ruby -v
ruby 2.6.3p62 (2019-04-16 revision 67580) [x86_64-linux]
```

```
$ git version
git version 2.23.3
```

```
 $ cat /etc/system-release
Amazon Linux release 2 (Karoo)
```

```
$ uname -a
Linux ip-172-31-2-59.ap-northeast-1.compute.internal 4.14.203-156.332.amzn2.x86_64 #1 SMP Fri Oct 30 19:19:33 UTC 2020 x86_64 x86_64 x86_64 GNU/Linux
```

```
$ df -h
Filesystem      Size  Used Avail Use% Mounted on
devtmpfs        474M     0  474M   0% /dev
tmpfs           492M     0  492M   0% /dev/shm
tmpfs           492M  456K  492M   1% /run
tmpfs           492M     0  492M   0% /sys/fs/cgroup
/dev/xvda1       10G  8.5G  1.6G  85% /
tmpfs            99M     0   99M   0% /run/user/1000
```

```
$ free -m
              total        used        free      shared  buff/cache   available
Mem:            983         264         342           0         376         543
Swap:           488           4         484
```

- [SimpleMap: プロジェクト新規作成](https://github.com/nekakoshi/lessons/wiki/SimpleMap:-%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E6%96%B0%E8%A6%8F%E4%BD%9C%E6%88%90)
- [SimpleMap: Articleモデルの作成](https://github.com/nekakoshi/lessons/wiki/SimpleMap:-Article%E3%83%A2%E3%83%87%E3%83%AB%E3%81%AE%E4%BD%9C%E6%88%90)
- [SimpleMap: TwitterBootstrapの適応](https://github.com/nekakoshi/lessons/wiki/SimpleMap:-TwitterBootstrap%E3%81%AE%E9%81%A9%E5%BF%9C)
- [SimpleMap: font awesomeの適応](https://github.com/nekakoshi/lessons/wiki/SimpleMap:-font-awesome%E3%81%AE%E9%81%A9%E5%BF%9C)
- [SimpleMap: i18nの適応](https://github.com/nekakoshi/lessons/wiki/SimpleMap:-GoogleMap%E3%81%AE%E8%BF%BD%E5%8A%A0)
- [SimpleMap: GoogleMapの追加](https://github.com/nekakoshi/lessons/wiki/SimpleMap:-GoogleMap%E3%81%AE%E8%BF%BD%E5%8A%A0)
- [SimpleMap: 初期ファイル](https://github.com/nekakoshi/lessons/wiki/SimpleMap:-%E5%88%9D%E6%9C%9F%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB)