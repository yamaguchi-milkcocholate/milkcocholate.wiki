## 最初に
カレントディレクトリをmilkcocholateにする
```console
cd /hoge/foo/bar/path/to/milkcocholate
```

## flask_web_app
#### Dockerイメージをダウンロード
1. Dockerfileからイメージをつくる

```console
docker build -t milkchocolate22/flask_web_app:latest ./Flask_Web_App
```

2. DockerHubからイメージをpullする

```console
docker pull milkchocolate22/flask_web_app:latest
```

#### DockerイメージからDockerコンテナを立ち上げる
```console
docker run -d -v $PWD/Flask_Web_App:/home/app -p 5000:5000 --restart=always --name "flask_web_app" milkchocolate22/flask_web_app
```

## jupyter
#### Dockerイメージをダウンロード
1. Dockerfileからイメージをつくる

```console
docker build -t milkchocolate22/jupyter:latest ./Jupyter
```

2. DockerHubからイメージをpullする

```console
docker pull milkchocolate22/jupyter:latest
```

#### DockerイメージからDockerコンテナを立ち上げる
```console
docker run -d --rm -v $PWD/Jupyter/work:/home/jovyan/work -p 8888:8888 --name "jupyter" milkchocolate22/jupyter
```

## bitbank
#### Dockerイメージをダウンロード
1. Dockerfileからイメージをつくる

```console
docker build -t milkchocolate22/bitbank:latest ./BitBank
```

2. DockerHubからイメージをpullする

```console
docker pull milkchocolate22/bitbank:latest
```

#### DockerイメージからDockerコンテナを立ち上げる
```console
docker run -d -v $PWD/BitBank:/home/bitbank -p 10080:10080 --restart=always --name "bitbank" milkchocolate22/bitbank
```

## DB

#### DB📁へ
```console
cd DB
```

#### Dockerイメージをダウンロード
1. docker-compose.ymlからイメージをつくる

```console
docker-compose build
```

2. DockerHubからイメージをpullする

```console
docker pull milkchocolate22/phpmyadmin:latest
docker pull milkchocolate22/mariadb:latest
```

#### DockerイメージからDockerコンテナを立ち上げる
```console
docker-compose up -d
```

#### 一発でコンテナを立ち上げる(不要なイメージが残るので要削除)
```console
docker-compose up --build -d
```