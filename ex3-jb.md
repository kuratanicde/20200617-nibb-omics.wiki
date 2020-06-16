# Build genome browser with JBrowse

## References

* https://jbrowse.org/ – JBrowse Home
* https://jbrowse.org/docs/installation.html – JBrowse Documents

## 開発環境の準備

UNIX環境。

テスト用の簡易ウェブサーバ。ここでは、以下の短いRuby scriptを使う。
* https://github.com/kuratanicde/20200617-nibb-omics/blob/master/webserver.rb


## Set up JBrowse software

JBrowse開発者のHPから最新版のJBrowseソフトウェアをダウンロードする。

* visit https://jbrowse.org/
* ダウンロードするファイル（minified release）：　https://github.com/GMOD/jbrowse/releases/download/1.16.9-release/JBrowse-1.16.9.zip

```
$ wget https://github.com/GMOD/jbrowse/releases/download/1.16.9-release/JBrowse-1.16.9.zip
$ unzip JBrowse-1.16.9.zip
$ mv JBrowse-1.16.9 jb1
$ ./setup.sh
```
web server を立ち上げ、インストールが正常に行われたかどうか確認。volvoxのテストデータが表示されればOK。

```
$ ruby webserver.rb
```
お好みのウェブブラウザで http://[IP_address]:8000 へアクセス。

