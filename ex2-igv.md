# ex2 

IGVに用意されていないゲノムは、リファレンスゲノムの構築からやってみよう。例としてアブラムシ共生細菌Buchnera aphidicola のゲノムリシーケンスの結果を可視化する。



課題

1. Buchnera aphidicola (Tokyo strain) のゲノムシーケンスとアノテーションをIGVにインポートする。
2. Buchnera aphidicolaのApL(札幌系統)とLSR(ニューヨーク州系統)のリシーケンスのマッピングデータをロードしてSNPを可視化する。
3. GC含量のplotをIGVで可視化する。

## Data

(ファイルは、*****　にある)

Reference genome

* buc.genome.fasta
* buc.gtf

NGS data

* illumina_ex_B2_Read_bowtie2.mate.sort.bam
* illumina_ex_B2_Read_bowtie2.mate.sort.bam.bai
* illumina_ex_B4_Read_bowtie2.mate.sort.bam
* illumina_ex_B4_Read_bowtie2.mate.sort.bam.bai

Pre-calculated genomic data

* buc_cg.wig -- %GC plot (50bp window)

## Software

* (samtools)
* IGV

## IGVのインストール

開発者HPからダウンロード。

* http://software.broadinstitute.org/software/igv/download -- download page

自分のマシンに合わせて、IGV Mac Appもしくは、 IGV for Windows を選択。インストーラーの指示に従ってインストール。

## TAIR10のゲノムデータをロード。

1. IGVを起動。

2. リファレンスゲノムのロード：左上のrefrence指定ボックス右の下矢印をクリックし、More > A.thaliana(TAIR10)を選択

![](https://github.com/kyamaguc-nibb/200601_1/blob/master/WA000236.BMP)

## RNA-seqデータの可視化

3. File > Load from File ... で作製した.sort.bamを読み込む
適当にズームアップする。

ここではsplice variantが知られている、splicing factor SRP34(AT1G02840)のgene locusを見てみる。tool barのsearch boxにAT1G02840と入力してリターンすると、そのローカスが表示される。

![](https://github.com/kyamaguc-nibb/200601_1/blob/master/WA000237.BMP)

alignmentトラックの他に、自動で計算される、coverageトラックやjunctionトラックも確認しよう。表示されていない場合は、右クリックでpop-upするメニューで表示させる。

## Sashimi-Plot

Sashimi-Plotを描画してみる。

https://software.broadinstitute.org/software/igv/Sashimi

Sashimi-Plotはゲノム座標とgtf情報に沿ったアライメントデータから、複数のサンプルのスプライスジャンクションを視覚化できる。サンプルごとのスプライスバリアントの可視化に適している

ここではsplice variantが知られている、splicing factor SRP34(AT1G02840)のgene locusのSashimi-Plotを見てみる。


![](https://github.com/kyamaguc-nibb/200601_1/blob/master/WA000237.BMP)


junction trackを右クリックし、ポップアップからSashimi-Plotを選択する。

![](https://github.com/kyamaguc-nibb/200601_1/blob/master/WA000238.BMP)

エキソン連結数などが表示された結果が得られることを確認。

![](https://github.com/kyamaguc-nibb/200601_1/blob/master/WA000240.BMP)

イントロン-エクソンの関係が一目瞭然である。それだけでなく、（今回のデータだけではデータ量不足で確定的なことは言えないが）TAIR10にアノテーションされていないエキソンが存在してそうなこともわかる。

Tips
> View > PreferencesのalignmetsタブのVisibility range threshold(kb)を上げると広い領域でアライメントの描画が可能。

Tips
>データ量が大きくなると、メモリー不足の警告が出ることがある。その場合はメモリの割り当てを増やすと良い。Windows版の場合、起動時のbatファイル(igv.bat)でjavaのヒープメモリー最大値を設定できる(-Xmx 16gとすれば16g割り当て)。Mac版の場合は、IGV_2.7.2.app/Contents/MacOS/IGV　にjavaの起動オプションが記載してある。