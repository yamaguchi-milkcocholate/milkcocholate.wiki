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
### 環境設定ファイルを使わない方法

- [kubectl for Docker Users => docker run](https://kubernetes.io/docs/reference/kubectl/docker-cli-to-kubectl/#docker-run)
- [Exposing an External IP Address to Access an Application in a Cluster => Creating a service for an application running in five pods => 4.](https://kubernetes.io/docs/tutorials/stateless-application/expose-external-ip-address/)

```console
cd milkcocholate

kubectl run --image=milkchocolate22/bitbank:latest bitbank --port=10080
kubectl expose deployment bitbank --type=LoadBalancer --port=10080 --name=bitbank-http

kubectl run --image=milkchocolate22/jupyter:latest jupyter --port=8888
kubectl expose deployment jupyter --type=LoadBalancer --port=8888 --name=jupyter-http

kubectl run --image=milkchocolate22/flask_web_app:latest flask_web_app --port=5000
kubectl expose deployment flask_web_app --type=LoadBalancer --port=5000 --name=flask_web_app-http

```
### 環境ファイルを使う方法
- [Connecting Applications with Services](https://kubernetes.io/docs/concepts/services-networking/connect-applications-service/)


ポッドはコマンドで作成した後,GCPでYAMLを表示。それをコピペした。
その後Volumesを設定してファイル書き込みを試してみる
 [kubernetes => Volumes](https://kubernetes.io/docs/concepts/storage/volumes/)

[Kunernetes Volumesを使って書き込みたい](https://github.com/yamaguchi-milkcocholate/milkcocholate/wiki/Kunernetes-Volumes%E3%82%92%E4%BD%BF%E3%81%A3%E3%81%A6%E6%9B%B8%E3%81%8D%E8%BE%BC%E3%81%BF%E3%81%9F%E3%81%84)

```console
cd BitBank
kubectl create -f deployment-bitbank.yaml
kubectl create -f service-bitbank.yaml

cd Jupyter
kubectl create -f deployment-jupyter.yaml
kubectl create -f service-jupyter.yaml

cd Flask_Web_App
kubectl create -f deployment-flask-web-app.yaml
kubectl create -f service-flask-web-app.yaml

```
なお、現在https通信には対応していない。

### その他

- CrashLoopBackOff
コンテナのプロセスが終了していて、再起動を繰り返している状態。
ほとんどの場合、コンテナのプロセスが不正終了しているのが原因。

- サービスで使うネットワークを確認する


GCP: [VPCネットワーク 外部IPアドレス](https://console.cloud.google.com/networking/addresses/list?folder=true&hl=ja&organizationId=true&project=invertible-star-216603&supportedpurview=project)


[Qiita kubernetes : kubectlコマンド一覧](https://qiita.com/suzukihi724/items/241f7241d297a2d4a55c)
- コンテナのログを確認する

```console
kubectl -c (container-name) logs (pod-name)
```

- サービスを確認する

```console
kubectl get service
kubectl describe service (service-name)
```

- ポッドを確認する

```console
kubectl get pods
kubectl describe pod (pod-name)
```

- サービスを削除する

```console
kubectl delete service[svc] (service-name) 
```

- CPUとメモリの使用量を確認する

```console
kubectl top pod
```

