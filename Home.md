背景
***

情報学と数理科学は近年の計算機の発展もあって、結びつきを深めている。
さらには、機械学習・深層学習のビジネス・研究開発の場への貢献もあり、社会的な結びつきも深くなってきている。
産業界、学術領域、ビジネス領域における専門の方がそれぞれの専門領域を遺憾なく発揮し、
相互理解のもとで協力する状況が、今後の社会発展のために重要になってくると考えた。
そこで、産業界で技術に献身する者として、この相互理解の促進のためにも
産業界、学術領域、ビジネス領域の方々がどのような視点で、どのような興味を持って、情報学・数理科学の融合領域を見ているのか整理していきたい。
![領域 001](https://user-images.githubusercontent.com/47204412/61014323-dc353180-a3c1-11e9-85a7-83f44332ca85.jpeg)

<h2>1.Information Intelligence & Mathematic Science & Engineering </h2> 

* [Machine Learning](#Machine_Learning)



* [Statistic](#Statistic)  

 
<h2>2.Information Intelligence & Mathematic Science</h2>

* Information Geometry
 
* Optimization

* Cryptography

* Inverse Problem

<h2> 3.Information Intelligence & Engineering </h2>


* Algorithm and Data Structure


<h2> 4. Mathematic Science & Engineering </h2>


* numerical experiment(Montecarlo etc.)


* System Control


<h2> 5.Information Intelligence</h2>


* Information theory


<h2> 6.Functional Analysis  </h2>


* Probability Theory


* Topology


* Model Construction(Physics)


<h2> 7. Engineering </h2>


* Python developing


* R developing


* Lisp


* Marketing


## Machine_Learning

機械学習という技術領域について考える前に定義などを確認しておく.


(橋本et al) サミュエルによる機械学習の古い定義は『明示的なプログラムをすることなく機械が学習できる能力を持つようにする。』としている.現代的な言い方であれば, 『経験だけから、その背後の構造を抽出し未知の状況にも適用できる能力を機械に自動的に獲得させる』こと。


(加藤) データから自動的に学んで予測・分類などを行う仕組み. 機械学習は, 人工知能システムを実現するための一つの手段。


[技術背景](Business Perspective)：機械学習が、注目せれるきっかけとなったと考えられるアプリケーションをあげてみる. 歴史背景については[技術動向](#技術動向)

* スパムメールの分類器

## 技術動向
![image](https://user-images.githubusercontent.com/47204412/61092500-76a87a00-a481-11e9-9670-46011f2f30c3.png)

![image](https://user-images.githubusercontent.com/47204412/61092653-19f98f00-a482-11e9-8cd0-61eb83603f31.png)


以上がMachine Learningの大雑把な技術背景となる。以下では、技術的側面に注目して、Machine Learningを考えていきたい。

Machine Learning の手法は、大きく3つの手法に分けられる.

# <h2> Machine Learning の分類</h2>
- [教師あり学習](#教師あり学習):ラベル付けされたトレーニングデータからモデルを学習し、未知のデータや将来のデータを予測できるようにすることである. 教師ありとは望ましい出力信号がすでに判明しているサンプルの集合を指している。
- [教師なし学習](#教師なし学習):アルゴリズムには入力データのみが与えられ、データから知識を抽出することである。特徴としては、正解が与えられていない。データから似たような特徴を持つものを抽出したり、データの圧縮に用いられる.
- [強化学習](#強化学習)

## 教師あり学習


教師あり学習の過程は次のようになる.

<img width="1067" alt="教師あり" src="https://user-images.githubusercontent.com/47204412/61421817-bcfb4e80-a943-11e9-9235-b21e8e9479da.png">

## 教師なし学習

**背景**


教師なし学習が実現する技術にクラスター分析が挙げられる. クラスター分析は、そもそもアナログ情報の伝送が発端である。アナログ情報の伝送では、標本化(Sampling)および量子化(領域の分割化のこと)を用いて連続情報を離散情報として送る. この量子化の際にクラスター分析が用いられるのである. クラスター分析の主要な方法に, [k平均法](#k平均法)やLearning Vector Quantizationがある. 

# <h1>Where are the  Interesting points in this technique ? </h1>
- [For Business](#business)
- [For Research](#Research)
- [For Research and Developing](#Research)

## k平均法

k平均ほのメリットは他のクラスタリングアルゴリズムと比べ、計算効率が良いことである。一方でk-mean法では分類できないデータセットや、局所解への収束が保証される一方で、大域的な解への収束が保証されない点にある.


## Statistic

統計学は、
その重要な問題の一つに統計的推測という課題がある。統計的推測とは、誤差に埋もれたデータから系統的な意味のある情報を引き出す科学的なプロセスのことである。
