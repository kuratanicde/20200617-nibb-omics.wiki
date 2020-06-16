# ex1

シロイヌナズナ　Arabidopsis thaliana のRNA-seqを題材に、IGVでトランスクリプトームデータを可視化する。

RNA-seqライブラリは2D sample (2days dark conditionで生育させた黄色芽生え)と2D2L sample (その後さらに2days light conditionで生育させた緑化芽生え）の２種類。実際は、biological replicatesを３つとった実験であるが、ここでは練習のためにそれぞれの条件のライブラリから１つずつ、Illumina MiSeqでシーケンスしたデータを用意した。得られたFASTQフォーマットのシーケンスデータをArabidopsis thaliana TAIR10のリファレンスゲノムにHiSat2を使ってアライメントした。その結果はSAMフォーマットで出力された。さらに、samtoolsで、BAMフォーマットへ変換、座標でソート、インデクシングまで行った結果がここに用意してある。

課題

1. 2D_rep1, 2D_rep2, 2D_rep3, 2D2L_rep1, 2D2L_rep2, 2D2L_rep3のbamファイルをIGVに取り込み描画せよ。
    * リファレンスとしてデフォルトで登録されているA.thaliana tair10を選択。
    * （PCメモリー等のスペックによりメモリー不足、時間がかかる場合は一部データのみで可）
1. アラビドプシスのsplice viriant geneとして知られているAT1G02840 geneのlocusを拡大し、sashimi_protを表示させ、splice variantを確認せよ。

## Data

Input reads

(ファイルは、*****　にある)

* 2D2L_rep1.sorted.bam
* 2D2L_rep1.sorted.bam.bai
* 2D_rep1.sorted.bam
* 2D_rep1.sorted.bam.bai


## Software

* (samtools)
* IGV

## IGVのインストール

## IGVでの描画

1. PCにIGVをインストールして起動を確認。

2. 左上のrefrence指定ボックス右の下矢印をクリックし、More > A.thaliana(TAIR10)を選択

![](https://github.com/kyamaguc-nibb/200601_1/blob/master/WA000236.BMP)


3. File > Load from File ... で作製した.sort.bamを読み込む
適当にズームアップする。

　View > PreferencesのalignmetsタブのVisibility range threshold(kb)を上げると広いlocusの描画が可能。

PCのメモリー量や処理速度に応じて増やすと良い

また例えばwindows版の場合、起動時のbatファイル(igv.bat)でjavaのヒープメモリー最大値を設定できる(-Xmx 16gとすれば16g割り当て)。メモリー不足の警告が出てメモリーの余裕があるなら、ここを増やす。

## Sashimi-Plot

Sashimi-Plotを描画してみる。

https://software.broadinstitute.org/software/igv/Sashimi

Sashimi-Plotはゲノム座標とgtf情報に沿ったアライメントデータから、複数のサンプルのスプライスジャンクションを視覚化できる。
サンプルごとのスプライスバリアントの可視化に適する。

ここではsplice variantが知られている、splicing factor SRP34(AT1G02840)のgene locusのSashimi-Plotを見てみる。

1.tool barのsearch boxにAT1G02840と入力してリターンすると、そのローカスが表示される。

![](https://github.com/kyamaguc-nibb/200601_1/blob/master/WA000237.BMP)


2.junction trackを右クリックし、ポップアップからSashimi-Plotを選択する。

![](https://github.com/kyamaguc-nibb/200601_1/blob/master/WA000238.BMP)


エキソン連結数などが表示された結果が得られることを確認。

![](https://github.com/kyamaguc-nibb/200601_1/blob/master/WA000240.BMP)


今回のデータはデータ量不足で結果が不明瞭だが、gtf情報にないエキソンが存在していることを伺わせる結果となっているだろう。

