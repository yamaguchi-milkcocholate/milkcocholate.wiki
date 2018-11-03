## Persistent Volumesを作成
ホストパスでPersistent Volumesをつくる。
```console
pwd 
$ milkcocholate

kubectl create -f DB/MariaDB/deployment/db-pv-hostpath.yaml

kubectl get pv

kubectl describe pv/mariadb-hostpath-pv
```

## ユーザーやルートのパスワードをSecretsで渡す

```console
kubectl create -f DB/MariaDB/deployment/db-secrets.yaml

kubectl get secrets

kubectl describe secret/dbsecret
```

## 立ち上げ
```console
kubectl create -f DB/MariaDB/deployment/db-deployment.yaml
```

```console
kubectl create -f DB/phpMyAdmin/deployment/deployment.yaml
```

### base64でエンコード
```console
echo -n "hogehoge"
```

作成したアカウントに権限がない。
まず、root権限でサーバーにログインして、データベースを作成。
作成したアカウントに権限委譲。
作成したアカウントでログイン。データベース操作が可能になった。

## phpMyAdminを作成
Externam IPが発生しない例だったので、typeをLoadBalancerに変更。


## バックアップ
phpMyAdminが使えるようになったので、phpMyAdminから直接ホストマシンにsqlファイルでバックアップを取れるようになった。


## 参考にした記事
[KubernetesでWeb-AP-DBの3層アプリケーションが動くまで](https://qiita.com/hhiroshell/items/5e81cac3e9c059029837)
[Oracle® Container Services for use with Kubernetes](https://docs.oracle.com/cd/E52668_01/E88884/html/kubectl-pod-yaml-deployments.html)