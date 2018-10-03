# やりたいこと
DockerHubのイメージをGoogleContainerRegistryにもおきたい。

このために、プロジェクトmilkcocholate(ID=invertible-star-216603)を媒介にし、CloudShellを操作することでGithub→GSRの橋渡しをする。

# 手順
cloud shellの容量は有限なので、一つずつイメージをpushする。
```console
docker pull milkchocolate22/bitbank:latest
docker tag milkchocolate22/bitbank gcr.io/invertible-star-216603/bitbank
gcloud docker -- push gcr.io/invertible-star-216603/bitbank
```

# おわりに
Jupyterイメージの容量が大きすぎて失敗。
CloudBuilderAPIを使うことに

