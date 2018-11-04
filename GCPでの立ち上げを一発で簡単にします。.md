# 背景
Dockerイメージの更新。yamlファイルの管理が全くされていないため、立ち上げにストレスがある。

# やりたいこと
ファイルを一つ、または数個にまとめて一発で立ち上げられるようにする。

Persistent Volumesを使ってポッド内のファイルを書き込めるようにする。

同時にDockerイメージでソースをコピーするのをやめる。


# 操作
### クラスタ作成
作成するだけ

### Dockerイメージを更新
```console
docker login
(username)
(password)

docker push ...
```

### ソースを更新
```console
git pull origin master
```

一応
```console
git push google master
```

### クラスタを初期化

```console
gcloud container clusters get-credentials (cluster-name) --zone=(cluster-zone)
```

### ファイルからポッドを作成する
- deployment.yaml
- service.yaml
- persistent-volumes.yaml
- persistent-volumes-claim.yaml
- secrets.yaml

```console
kubectl create -f secrets.yaml

kubectl create -f persistent-volumes.yaml

kubectl create -f persistent-volumes-claim.yaml

kubectl create -f deployment.yaml

kubectl create -f service.yaml

```

