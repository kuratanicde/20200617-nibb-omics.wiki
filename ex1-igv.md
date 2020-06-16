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