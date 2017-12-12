# Knime 3.4.2の場合
* Knime 3.5は仕様が変更されているので、まだSEMの準備ができていません。
## Graphvizをインストールする
* https://graphviz.gitlab.io/download/
## Rをインストールする
1. [R: The R Project for Statistical Computing](https://www.r-project.org/)から、Rをインストールする。
1. Knimeで、File -> Preferences -> RのPath to R homeを設定する。
      * 例(Windows): C:\Program Files\R\R-3.4.3
1. Knimeで、File -> Preferences -> Python (Labs)のPath to Python 3 executablesを設定する。
      * 例(Windows): C:\ProgramData\Anaconda3\python.exe
1. Rを「管理者として実行」で起動する。
1. 使用するパッケージをインストールする。
   * 分析で使用するもの
      ```
      install.packages("openxlsx", dependencies=TRUE, repos="http://cran.us.r-project.org")
      install.packages("psych", dependencies=TRUE, repos = "http://cran.us.r-project.org")
      install.packages("GPArotation", dependencies=TRUE, repos = "http://cran.us.r-project.org")
      install.packages("lavaan", dependencies=TRUE, repos="http://cran.us.r-project.org")
      ```
   * サーバー機能のために必要なもの
       ```
       install.packages('Rserve', dependencies=TRUE, repos="http://cran.us.r-project.org")
       # install.packages('Cairo')
       ```
---
## Rを立上げるときにすること
1. 毎回
   * ライブラリーを読み込む
      ```
      library(openxlsx)
      library(psych)
      library(GPArotation)
      library(lavaan)
      ```
   * Rserveを起動する
      ```
      library(Rserve); Rserve(args = "--vanilla")
      ```
   * Rserveを強制終了するには、タスクマネージャーでRserveを終了させる。Macの場合はターミナルで
      ```
      $ killall Rserve
      ```
   * 参考
      * [r - How to close Rserve from the command line - Stack Overflow](https://stackoverflow.com/questions/30052985/how-to-close-rserve-from-the-command-line)
---
## SEM分析2
* ダウンロード
   * [SEM分析2](https://github.com/t-magic/SEM/blob/master/knime/SEM分析2.knar.knwf)
* 実装ノート
   * SEM分析は、RのServer(Rserve)を立上げて行う方法でだけ動作した。ただしこの方法では、画像が表示されるようにはできない。そこで、Rserveを使わない方法で画像を表示している。