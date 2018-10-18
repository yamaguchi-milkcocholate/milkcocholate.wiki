##### AUTO_INCREMENTを初期化したい
```sql
ALTER TABLE table_name AUTO_INCREMENT = 1
```

##### dumpファイルをエクスポートしたい
mariadbコンテナに接続
```console
docker exec -it milkchocolate22/mariadb /bin/bash
```

```mysql
mysqldump --single-transsaction -u milkcocholate -p milkcocholate > /var/tmp/dump/bar_dump.dump
```

##### dumpファイルをインポートしたい
```console
docker exec -it milkchocolate22/mariadb /bin/bash
```

```mysql
mysql -u milkcocholate -p milkcocholate < /var/tmp/dump/hoge_dump.dump
```

##### コマンドラインでpickleファイルを読む
```console
python -m pickle hoge.pkl
```

#### gitのキャッシュを削除
```console
git rm -r --cached . //ファイル全体キャッシュ削除
```
