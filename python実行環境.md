pycharmのTerminalやコマンドプロンプト、jupyter-notebookなどでpythonスクリプトを実行するときの環境について考えてみます。

1. ```pycharmのターミナルとコマンドプロンプトはホストマシンの環境```
2. ```jupyter-notebookはDockerコンテナの環境```

で実行されます。

pycharmを使うことを前提にしています。

## ホストマシン環境
まず、今使っているpycharmが何をもとに実行しているか(どの翻訳機を使っているか)を調べる方法です。

```settings > Project: (プロジェクト名) > Project Interpreter```から見ることができます。

※ settingsのショートカットキーは ```Ctrl + Alt + S```。 (mac OSは ```command + ,```)

同時にここでパッケージを入れる事が出来ます。

さらに、Anacondaやvirtualenvなどで仮想環境で実行することもできます。

Anacondaが便利なので紹介します。

なお、```activate```コマンドが使えない場合はパスが通っていないのが原因かもしれません。

```~/Anaconda3/Script/activate```, ```~/Anaconda3/Script/activate.bat```があることが確認出来たら、```環境変数の設定```から```~/Anaconda3/Script```にパスを通してみてください。

仮想環境一覧を見る
```console
conda info -e
```

仮想環境に入る
```console
source activate (仮想環境名)

または
activate (仮想環境名)
```

仮想環境内でパッケージをインストール
```console
pip install (パッケージ名)
```

仮想環境から出る
```console
source deactivate

または
deactivate
```

## Dockerコンテナ
Dockerコンテナーはイメージを作成するときに、pythonや他のパッケージをインストールしています。

クラウドではイメージを元にして環境を立ち上げるので、

**新たにパッケージを追加したい場合は、Dockerfileに追加したいパッケージを書きこむ**必要があります。

また、pycharmにはコンテナの環境をもとに実行できる機能があります。(リモートインタプリタ)

これも、```settings > Project: (プロジェクト名) > Project Interpreter```から追加できます。


## まとめ
一番簡単なのはAnacondaなどに全てのコンテナのパッケージを入れることだと思います。いちいち切り替えるのも面倒なので...。

要らなくなった環境は削除すればいいので楽です。

同時にホスト環境に直接入れると管理が大変なのでオススメしません。

