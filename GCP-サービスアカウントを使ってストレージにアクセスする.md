# やりたいこと
pythonを使ってGCP ストレージにファイルをアップロードやダウンロードしたい

# 手順
1. ライブラリをインストール
2. サービスアカウントを作成
3. ライブラリとサービスアカウントを使ってアクセス

#### 1.ライブラリをインストール
google-cloudのライブラリを使う。
今回はストレージのみなので以下のコマンド
GitHub : https://github.com/googleapis/google-cloud-python/tree/master/storage
ソースを直接見ると引数や仕組みがよくわかる

```console
pip install google-cloud-storage
```

#### 2.サービスアカウントを作成
プログラムがGCPのAPIを操作するときはサービスアカウントでログインして認証を得る必要がある
[Qiita: API Client Libraryを用いてGoogle Cloud APIを利用する](https://qiita.com/j-un/items/dc46b3b766a7afb4080c)

```GCP > APIとサービス > 認証``` よりjsonファイルを作成

#### 3.ライブラリとサービスアカウントを使ってアクセス
このAPIにアクセスするのは```modules.datamanager.storagegateway.StorageGateway```が担う

jsonファイルで環境変数を設定する必要がある。

jsonファイルをリポジトリに含めるわけにはいかない。

標準入力して仮のjsonファイルを作成し、読み込む。(読み込み後削除)

```サービスアカウント(プロジェクトを特定) + バケット名``` で動作するようなので、引数はバケット名だけでよい

- [note.nkmk.me : Pythonで環境変数を取得・追加・上書き・削除](https://note.nkmk.me/python-os-environ-getenv/)
- [PythonでJSONの読み込みと書き込みをする => JSONの書き込み](http://www.bokupy.com/detail/76#write-json)
- [Qiita : 新約:標準入力の受け取りその1(Python3対応版)](https://qiita.com/clarinet758/items/33bed8bb2907c68b5242)
