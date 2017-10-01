# Dockerを使ったインストール
* 参考: [DockerでJupyterを起動するまで - Qiita](https://qiita.com/SaitoTsutomu/items/29414e2d4f30b2bc94ae)
## youtube
1. [Rの入ったJupyterをDockerで動かす](https://youtu.be/FyqLweKts-8)
---
## 1. Docker Toolbox
* [Docker Toolboxから](https://www.docker.com/products/docker-toolbox)インストーラをダウンロードして、インストールしてください。
## 2. Kitematicの起動
* 下記の[tsutomu7/jupyter]ではなく、「jupyter/r-notebook」を入れて、「jupyter/r-notebook」を選び、[CREATE]ボタンを押してください。
![](https://camo.qiitausercontent.com/01fffbb8a686e48cabc2b23237e73ee31c04781e/68747470733a2f2f71696974612d696d6167652d73746f72652e73332e616d617a6f6e6177732e636f6d2f302f31333935352f30616234653834622d316439632d646433352d316638372d6137353561303534396566382e706e67)

---

## 3．SEMなどのインストール
* Rのノートブックを作成し、以下を順番に実行します。
```
repos = "https://cran.ism.ac.jp"
install.packages("openxlsx", dependencies= T, repos=repos)
install.packages("psych", dependencies= T, repos = repos)
install.packages("GPArotation", dependencies= T, repos = repos)
install.packages("lavaan", dependencies= T, repos=repos)

# ライブラリーの読み込み
library(openxlsx)
library(psych)
library(GPArotation)
library(lavaan)
#library(semPlot)

getwd()

m1<-read.csv("data/hr_test_data3.csv")
head(m1)

cor(m1)  #アンケート設問間の共分散値を確認する（出力する）

cortest.bartlett(m1) #Bartlettテスト

res2<-fa.parallel(m1, fa="pc") #因子数を算出する
res3<-fa(m1, fm="minres", nfactors=5, rotate="oblimin", scores=TRUE)
print(res3,sort=TRUE,cut=.3)



```
* [使用データ](https://drive.google.com/file/d/0B5WhPtCmRL2EZHlPSHRrLUM1ODA/view?usp=sharing)
* [参照用 SEM_R.ipynb](https://github.com/t-magic/HRDS/blob/master/SEM/SEM_R.ipynb)
---

## 4. ノートブックで作成したファイルやフォルダーのダウンロード
* 同じPCでもDockerは隔離されており、別のファイルシステムです。そこで、DockerからPCのファイルシステムにダウンロードすることが必要です。方法は、一度、tarファイルまたはgzipファイルに圧縮してからPCのファイルシステムにダウンロードし、ダウンロードしたファイルを展開します。
```
tar zcvf work.tar.gz work
```
---
## 5. VirtualBoxの停止
