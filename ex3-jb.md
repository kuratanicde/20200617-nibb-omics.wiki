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

## Build reference genome 

NCBI Genomes からBuchnera aphidicola のリファレンスゲノムデータを取得する。そのデータを使ってJBrowseでリファレンスゲノムを構築する。

  * Buchnera aphidicola APS strain genome assembly accession#: GCF_000009605.1
  * NCBI Genomes DB: https://www.ncbi.nlm.nih.gov/genome/170

上記 (https://www.ncbi.nlm.nih.gov/genome/170) にアクセスし、最上部の四角で囲われたリファレンス情報の中から、genomeとGFFを取得する。

* GCF_000009605.1_ASM960v1_genomic.gff (genome annotation in GFF3 format)
* GCF_000009605.1_ASM960v1_genomic.fna (genome seq in FASTA format)  

Build reference genome sequence

jb1 ディレクトリ直下で、

```
$ cd jb1
$ bin/prepare-refseqs.pl --fasta ../GCF_000009605.1_ASM960v1_genomic.fna
```
ウェブサーバを起動し、ウェブブラウザでアクセスして確認。

次に、アノテーションgffデータをインポート。
```
$ bin/flatfile-to-json.pl --gff ../GCF_000009605.1_ASM960v1_genomic.gff --trackLabel NCBI_Annot --trackType CanvasFeatures
```
ウェブブラウザでアクセスして確認。

次に、name, id のindexingを行う。これによって、JBrowseから名前で検索が可能になる。

```
$ bin/generate-names.pl -v
```
ウェブブラウザでアクセスして確認。nameやIDで検索してみる。

## Customize annotation track

trackの設定は、data/trackList.json にJSONフォーマットで管理されている。このファイルを編集することで柔軟に設定を変えたり、機能を追加することができる。

### 遺伝子IDからNCBIのページに飛べるようにする。
trackList.jsonを以下のように書き換える。fmtDetailValue_Name...　の挿入

[trackList.json] (v0 => v1)

```diff
<          "urlTemplate" : "tracks/NCBI_Annot/{refseq}/trackData.json"
---
>          "urlTemplate" : "tracks/NCBI_Annot/{refseq}/trackData.json",
> 	 "fmtDetailValue_Name": "function(name) { return '<a href=\"http://www.ncbi.nlm.nih.gov/protein/'+name+'\">'+name+'</a>'; }"
```
### 右クリックのサブメニューから外部サイトへ飛べるようにする。

右クリックでKEGGのデータベースにジャンプできるようにする。

[trackList.json] (v1 => v2)

```diff
29c29,37
< 	 "fmtDetailValue_Name": "function(name) { return '<a href=\"http://www.ncbi.nlm.nih.gov/protein/'+name+'\">'+name+'</a>'; }"
---
> 	 "fmtDetailValue_Name": "function(name) { return '<a href=\"http://www.ncbi.nlm.nih.gov/protein/'+name+'\">'+name+'</a>'; }",
> 	 "menuTemplate": [
>               {
> 		  "label": "KEGG: {name}",
> 		  "iconClass": "dijitIconDatabase",
> 		  "action": "newWindow",
> 		  "url": "https://www.genome.jp/dbget-bin/www_bget?buc:{name}"
>               }
> 	 ]
```

遺伝子名でGooge検索の機能を実装する。

[trackList.json] (v2 > v3)

```diff
36c36,42
<               }
---
>               },
>              {
>                  "label": "Google: {name}",
>                  "iconClass": "dijitIconSearch",
>                  "action": "newWindow",
>                  "url": "https://www.google.com/search?q={name}+Buchnera"
>              }
```
