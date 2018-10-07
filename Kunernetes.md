# 手順
1. CloudShellにソースコードをpullする
2. DockerイメージをDockerHubにpushする
3. クラスタを作成
4. デプロイ。DockerHubのリポジトリからイメージをpullする

***

##### 1
[Google Source Registory](https://github.com/yamaguchi-milkcocholate/milkcocholate/wiki/Google-Source-Repository)の途中まで

##### 2
```console
docker login
(username)
(password)

cd Flask_Web_App
docker build -t milkchocolate22/flask_web_app:latest .
cd Jupyter
docker build -t milkchocolate22/jupyter:latest .
cd BitBank
docker build -t milkchocolate22/bitbank:latest .

docker push milkchocolate22/flask_web_app:latest
docker push milkchocolate22/jupyter:latest
docker push milkchocolate22/bitbank:latest
```
##### 3
クラスタはGCPのUIで作成
CloudShellからクラスタの環境設定
```console
gcloud container clusters get-credentials (cluster-name) --zone=(cluster-zone)
kubectl get nodes
```

##### 4
環境設定ファイルから実行するだけ

```console
cd milkcocholate

kubectl apply -f config/deployment-bitbank.yaml
kubectl apply -f config/deployment-jupyter.yaml
kubectl apply -f config/deployment-flask-web-app.yaml

kubectl apply -f config/service-bitbank.yaml
kubectl apply -f config/service-jupyter.yaml
kubectl apply -f config/service-flask-web-app.yaml

kubectl get nodes
kubectl describe pod (pod-id)

```

### その他
- CrashLoopBackOff
コンテナのプロセスが終了していて、再起動を繰り返している状態。
ほとんどの場合、コンテナのプロセスが不正終了しているのが原因。
- コンテナのログを確認する
```console
kubectl -c (container-name) logs (pod-name)
```