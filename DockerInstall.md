# Dockerを使ったインストール
* 参考: [DockerでJupyterを起動するまで - Qiita](https://qiita.com/SaitoTsutomu/items/29414e2d4f30b2bc94ae)
## Dockerを使う理由
* JupyterにRをインストールする際に、各PC(Windows)により、設定する項目が異なるようです。そこで、Dockerという隔離された環境を使うことで、その中では共通の設定で済ませることができます。
* ただし、描画で使用するGraphvizをDockerにインストールする際、手順が複雑なので、今回は、PC側のJupyterを使用することにしました。
* 以下のyoutubeを3本見ると、全体がわかるようにしました。どうぞご覧ください。
---
## youtube
1. [Rの入ったJupyterをDockerで動かす(インストール)](https://youtu.be/FyqLweKts-8)
1. [Rの入ったJupyterをDockerで動かす2(DockerでSEM)](https://youtu.be/KnbGnSmMEbs)
1. [Rの入ったJupyterをDockerで動かす3(PCでGraphviz)](https://youtu.be/yjYGBzXsvds)
---
## 1. Docker Toolbox
* [Docker Toolboxから](https://www.docker.com/products/docker-toolbox)インストーラをダウンロードして、インストールしてください。
---
## 2. Kitematicの起動
* 下記の[tsutomu7/jupyter]ではなく、「jupyter/r-notebook」を入れて、「jupyter/r-notebook」を選び、[CREATE]ボタンを押してください。
![](https://camo.qiitausercontent.com/01fffbb8a686e48cabc2b23237e73ee31c04781e/68747470733a2f2f71696974612d696d6167652d73746f72652e73332e616d617a6f6e6177732e636f6d2f302f31333935352f30616234653834622d316439632d646433352d316638372d6137353561303534396566382e706e67)

### 起動しない場合
* BIOSまたはUEFIで、「Virtualzation」を「enabled」にします。
---
## 3．SEMなどのインストール(DockerのLinux向け)
* [ダウンロード](https://drive.google.com/file/d/0B5WhPtCmRL2EQmNCZFhTV2dvczA/view?usp=sharing)
---
## 4. Graphvizのインストールと描画(PCのWindows向け)
* [ダウンロード](https://drive.google.com/file/d/0B5WhPtCmRL2EOE9zeXFVX0d4U0U/view?usp=sharing)
---
## 5. ノートブックで作成したファイルやフォルダーのダウンロード
* 同じPCでもDockerは隔離されており、別のファイルシステムです。そこで、DockerからPCのファイルシステムにダウンロードすることが必要です。方法は、一度、tarファイルまたはgzipファイルに圧縮してからPCのファイルシステムにダウンロードし、ダウンロードしたファイルを展開します。
```
tar zcvf work.tar.gz work
```
---
## 6. VirtualBoxの停止

---
* ~~[使用データ](https://drive.google.com/file/d/0B5WhPtCmRL2EZHlPSHRrLUM1ODA/view?usp=sharing)~~
* ~~[参照用 SEM_R.ipynb](https://github.com/t-magic/HRDS/blob/master/SEM/SEM_R.ipynb)~~
