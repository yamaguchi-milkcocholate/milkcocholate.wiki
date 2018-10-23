## ダメな例
pymysqlでホストを指定する時に、localhostではデータベースに接続できない。
(ホストマシンからでは、localhostでも接続できる)
コンテナ同士はdockerのnetworkを介して通信する必要がある。

## 成功した例
まず、docker-composeで全てのコンテナを立ち上げる。
MariaDBを使うコンテナではlinksでmariadbを指定する

pymysqlではホストにコンテナ名を指定すると接続する。
この場合、mariadb

## 参考にした記事
[Docker Composerではコンテナ間通信はコンテナ名を指定する](https://qiita.com/Quantum/items/7e6e3e7a3bdf605c306a)