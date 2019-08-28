"はじめに
GCP（Google Cloud Platform）上でコンテナを利用するためのメモ

# インスタンスを作成する
GCP上では、f1-microインスタンスが1個までなら無料で利用できる。そのため、下記設定でインスタンスを作成する
* リージョン　us-central1 （デフォルト）
* マシンタイプ f1-micro
* ブートディスク Container-Optimized OS

Container-Optimized OSは、最初からDockerが入っており、すぐにコンテナを立ち上げられるようにした軽量なOSである。ちょっとコンテナを使いたいような用途ではちょうどよい。


