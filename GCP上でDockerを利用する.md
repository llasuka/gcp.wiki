# はじめに
GCP（Google Cloud Platform）上でコンテナを利用するためのメモ

# インスタンスを作成する
GCP上では、f1-microインスタンスが1個までなら無料で利用できる。そのため、下記設定でインスタンスを作成する
* リージョン　us-central1 （デフォルト）
* マシンタイプ f1-micro
* ブートディスク Container-Optimized OS

Container-Optimized OSは、最初からDockerが入っており、すぐにコンテナを立ち上げられるようにした軽量なOSである。ちょっとコンテナを使いたいような用途ではちょうどよい。

# Dockerのコマンドでコンテナを作成する
今回は、同一VM上にMySQLのコンテナとredmineのコンテナを立てて、redmineを利用できるようにすることを想定する。

## mysqlコンテナの作成
まずは、mysqlで利用するpvcを作成する。
``` 
> docker volume create main-redmine-db
> docker volume create main-mysql-config
```

続いて、dockerのpvcの作成先である`/var/lib/docker/volumes/main-mysql-config/_data/`配下に、下記記述をしたファイル(custom.cnf)を作成する。このファイルをmysqlコンテナの`/etc/mysql/conf.d/`にマウントすることで、任意のMySQLの設定を入れ込むことが可能になる。今回は、文字コードをUTF8に変更するためにこのファイルを利用する。

```
[mysql]
default-character-set=utf8

[mysqld]
character-set-server=utf8
```

redmineで利用できるmysqlは最新版ではなく、5.7なので、あらかじめ当該Dockerイメージをpushしておく。
```
> docker pull mysql:5.7
5.7: Pulling from library/mysql
9fc222b64b0a: Pull complete
291e388076f0: Pull complete
d6634415290b: Pull complete
1f1e7d852ad4: Pull complete
125fc05f36e0: Pull complete
2aed16e5b02f: Pull complete
5fa9342b7235: Pull complete
a1e72cc32505: Pull complete
81225f74ecbe: Pull complete
b9a45d065520: Pull complete
a3e7b2fe9950: Pull complete
Digest: sha256:2bd4665d9c5ecad61f7ceff82f82e6470c4686b9ec0fd986b84012861506c722
Status: Downloaded newer image for mysql:5.7

```

コンテナ起動の準備が整ったので、下記コマンドでコンテナを起動する。
```
docker run -d --name mysql --network bridge -e MYSQL_DATABASE=redmine \
-e MYSQL_PASSWORD=mysql -e MYSQL_ROOT_PASSWORD=mysql -e MYSQL_USER=mysql \
-v main-redmine-db:/var/lib/mysql -v main-mysql-config:/etc/mysql/conf.d/ mysql:5.7
```

コンテナ起動時のログは下記コマンドで確認できる。
```
> docker logs -f <コンテナID＞
```

コンテナが起動していればpsコマンドで確認できる。
```
> docker ps 
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                 NAMES
71bbaeb623e8        mysql:5.7           "docker-entrypoint.s…"   53 seconds ago      Up 52 seconds       3306/tcp, 33060/tcp   mysql
```
