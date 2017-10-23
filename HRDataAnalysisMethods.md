# HRデータ分析手法
## 1. 観測値の分析
 * 観測変数の平均値、偏差の分析
## 2. 主成分分析(PCA、観測変数の集約)
 * 相関のある多数の変数から相関のない少数で全体のばらつきを最もよく表す主成分と呼ばれる変数を合成する多変量解析の一手法[1]。データの次元を削減するために用いられる。
 * 参考
   * [主成分分析 - Wikipedia](https://ja.wikipedia.org/wiki/主成分分析)
## 3. 因子分析(FA、原因の分析)
* 多変量解析の手法のひとつで、心理学におけるパーソナリティの特性論的研究など、心理尺度の研究手法として使用される。
 * 複数の観測変数に共通した要因である共通因子を推定する。
 * 参考
   * [因子分析 - Wikipedia](https://ja.wikipedia.org/wiki/%E5%9B%A0%E5%AD%90%E5%88%86%E6%9E%90)
## 3.1 構造方程式分析(SEM、共分散分析)
## 3.2 潜在クラス分析(LCA)
---
## 参考
 1. [因子分析の考え方](http://kogolab.chillout.jp/elearn/icecream/chap8/sec1.html)
 1. [因子分析: 20141001summer2.pdf](http://www.u.tsukuba.ac.jp/~hirai.akiyo.ft/forstudents/HP%20title/ibunka2014/20141001summer2.pdf)
 1. [因子分析](http://www.u.tsukuba.ac.jp/~hirai.akiyo.ft/forstudents/eigokyouikugaku7.files/M4_9%28N.K.%29.pdf)
 1. [心理データ解析補足01](http://psy.isc.chubu.ac.jp/~oshiolab/teaching_folder/datakaiseki_folder/add_folder/daad_01.html)
 1. [主成分分析は因子分析ではない！
](http://www.sigmath.es.osaka-u.ac.jp/~kano/research/seminar/30BSJ/kano.pdf)
     * 主成分分析(PCA)と因子分析(FA)の基本的なコンセプト上の違いを再確認した．すなわち，PCAは主成分が結果変数であるのに対し，FA では因子は原因変数である．因子負荷量が大きいときや因子数に比して観測変数が多い場合は，両分析方法による推定結果が類似することがわかっている．このことを利用すれば，分析途中の試行錯誤の段階で PCA 等を用いることは大きな問題にならないだろう．しかし，論文として報告する最終解は，FA を用いるべき状況ではFAの結果を報告すべきである．