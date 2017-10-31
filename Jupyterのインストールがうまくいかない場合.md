1. AnacondaがインストールされているProgramDataが見えない場合
1. Jupyter Kernel Errorの場合
    * [launching jupyter i get kernel error · Issue #2301 · jupyter/notebook · GitHub](https://github.com/jupyter/notebook/issues/2301)
    * [Installing the IPython kernel — IPython 6.2.1 documentation](http://ipython.readthedocs.io/en/stable/install/kernel_install.html#kernels-for-python-2-and-3)
    * 以下で修正できた。
        ```
        python -m pip install ipykernel
        python -m ipykernel install --use
        ```
1. VT-X（(仮想化)がDisabledになっている場合
