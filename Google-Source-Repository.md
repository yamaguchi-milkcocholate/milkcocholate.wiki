# やりたいこと
GithubのリポジトリにあるソースコードをGoogleSourceRepositoryにも置きたい。

このために、プロジェクトmilkcocholate(ID=invertible-star-216603)を媒介にし、CloudShellを操作することでGithub→GSRの橋渡しをする。

# 手順
プロジェクト領域にGithubのローカルリポジトリを作成。リモートリポジトリを指定する。
```console
git clone https://github.com/yamaguchi-milkcocholate/milkcocholate.git
cd milkcocholate
git remote add origin https://github.com/yamaguchi-milkcocholate/milkcocholate.git
```

GSRのリモートリポジトリを作成。リポジトリへプッシュ。
```console
gcloud alpha source repos create milkcocholate
git remote add google https://source.developers.google.com/p/invertible-star-216603/r/milkcocholate
git push google master
```

その後、Github上でmasterを更新して、GCPにもその更新を反映させたいとき
```console
cd milkcocholate
git pull origin master
git push google master
```