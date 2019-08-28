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

redmineで利用できるmysqlは最新版ではなく、5.7なので、あらかじめ当該Dockerイメージをpullしておく。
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
docker run -d --name mysql --network bridge --restart=always -e MYSQL_DATABASE=redmine \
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
UTF8に文字コードを設定したので、下記コマンドで確認ができる。
```
> docker exec <コンテナID> -it bash
> root@71bbaeb623e8:/# mysql -u root -p
Enter password:
mysql> show variables like "chara%";

+--------------------------+----------------------------+
| Variable_name            | Value                      |
+--------------------------+----------------------------+
| character_set_client     | utf8                       |
| character_set_connection | utf8                       |
| character_set_database   | utf8                       |
| character_set_filesystem | binary                     |
| character_set_results    | utf8                       |
| character_set_server     | utf8                       |
| character_set_system     | utf8                       |
| character_sets_dir       | /usr/share/mysql/charsets/ |
+--------------------------+----------------------------+
8 rows in set (0.04 sec)
```

## redmineコンテナの作成
永続化のためのデータボリュームを先に作成しておく。永続化するデータは、以下の通り。redmineのテーマも永続化の対象にした。

* redmine files(/usr/src/redmine/files)
* redmine plugins(/usr/src/redmine/plugins)
* redmine vendor/plugins(/usr/src/redmine/vendor/plugins)
* redmine public/themes(/usr/src/redmine/public/themes)

これらのpvcを作成するために、下記コマンドを実行する。

```
docker volume create main-redmine-files
docker volume create main-redmine-plugins
docker volume create main-redmine-vplugins
docker volume create main-redmine-themes
```

作成したPVCの一覧は下記コマンドで確認できる。
```
> docker volume ls
DRIVER              VOLUME NAME
local               main-mysql-config
local               main-redmine-db
local               main-redmine-files
local               main-redmine-plugins
local               main-redmine-themes
local               main-redmine-vplugins
```

redmineのコンテナイメージをあらかじめpullしておく。
```
> docker pull redmine
Using default tag: latest
latest: Pulling from library/redmine
1ab2bdfe9778: Pull complete
99a8cced404d: Pull complete
cbdb421da845: Pull complete
4c74d75d085a: Pull complete
70558c94bd82: Pull complete
a86ee8c1b1b3: Pull complete
e046e795a0c2: Pull complete
b22f494cac6d: Pull complete
feca1b8480fa: Pull complete
3d7edba067b5: Pull complete
b466d51f504a: Pull complete
ff6762b81170: Pull complete
68bd2c9ce26f: Pull complete
Digest: sha256:7d8e788bc1a0bf10a7d99037d2c23b9853811e4defab767d1cee0a9d02e553d4
Status: Downloaded newer image for redmine:latest
```

```
docker run -d --name redmine -p 80:3000 --restart=always --link=mysql:mysql --network bridge \
-e REDMINE_DB_MYSQL=mysql -e REDMINE_DB_USERNAME=mysql -e REDMINE_DB_PASSWORD=mysql \
-e REDMINE_DB_DATABASE=redmine -e TZ=Asia/Tokyo -v main-redmine-files:/usr/redmine/files \
-v main-redmine-plugins:/usr/src/redmine/plugins \
-v main-redmine-vplugins:/usr/src/redmine/vendor/plugins \
-v main-redmine-themes:/usr/src/redmine/public/themes redmine
```

