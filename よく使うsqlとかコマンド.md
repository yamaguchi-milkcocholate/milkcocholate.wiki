##### いらない実験のデータを全て消去したい
実験を削除
```sql
delete from `experiments` where `id` in (1, 2, 3, ...)
```

実験がないpopulationを削除
```sql
delete from `populations` where `experiment_id` not in (select `id` from `experiments`)
```

populationがないログを削除
```sql
delete from `experiment_logs` where `population_id` not in (select `id` from `populations`)
```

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
mysqldump --single-transaction -u milkcocholate -p milkcocholate > /var/tmp/dump/milkcocholate.dump
```

##### dumpファイルをインポートしたい
```console
docker exec -it milkchocolate22/mariadb /bin/bash
```

```mysql
mysql -u milkcocholate -p milkcocholate < /var/tmp/dump/milkcocholate.dump
```

##### コマンドラインでpickleファイルを読む
```console
python -m pickle hoge.pkl
```

#### gitのキャッシュを削除
```console
git rm -r --cached . //ファイル全体キャッシュ削除
```

#### dockerコンテナのDBへバックアップと復元
[GitHub](https://gist.github.com/spalladino/6d981f7b33f6e0afe6bb)

