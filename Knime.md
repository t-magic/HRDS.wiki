## Rをインストールする
1. [R: The R Project for Statistical Computing](https://www.r-project.org/)から、Rをインストールする。
2. 使用するパッケージをインストールする。
   * 分析で使用するもの
      ```
      install.packages("openxlsx", repos="http://cran.us.r-project.org")
      install.packages("psych", repos = "http://cran.us.r-project.org")
      install.packages("GPArotation", repos = "http://cran.us.r-project.org")
      install.packages("lavaan", repos="http://cran.us.r-project.org")
      ```
   * サーバー機能のために必要なもの
       ```
       install.packages('Rserve')
       # install.packages('Cairo')
       ```

3. Macでは、次のパッケージのインストールも必要かもしれない。
   ```
   ```
---
## Rを立上げるときにすること(作成中)
1. 準備
2. 毎回
   * Rserveを起動する
      ```
      library(Rserve); Rserve(args = "--vanilla")
      ```
   * Rserveを強制終了するには、コマンドプロンプト(Macはターミナル)で
      ```
      $ killall Rserve
      ```
   * 参考
      * [r - How to close Rserve from the command line - Stack Overflow](https://stackoverflow.com/questions/30052985/how-to-close-rserve-from-the-command-line)
