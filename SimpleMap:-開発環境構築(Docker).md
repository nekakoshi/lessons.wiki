## 目標

このページではDockerを利用してRailsが起動できることを目ざいます。

## 前提

以下の環境で実行しています。

- OSX(Mac)
- Docker
- Rails 5.2.1
- Ruby
- MySQL
- GoogleMapAPIKey(全体の部分記載する。)

## 手順


作業場所を作成します。

```
$ mkdir simplemap
$ cd simplemap
```

必要な空ファイルを作成します。

```
$ touch Dockerfile Gemfile Gemfile.lock docker-compose.yml
```


念の為、構成を確認します。
```
$ tree .
  ├ ─ ─  Dockerfile
  ├ ─ ─  Gemfile
  ├ ─ ─  Gemfile.lock
  └ ─ ─  docker-compose.yml
```

```
$ cat Docker

FROM ruby:2.7.0
RUN apt-get update -qq && apt-get install -y build-essential nodejs
RUN mkdir /app
WORKDIR /app
COPY Gemfile /app/Gemfile
COPY Gemfile.lock /app/Gemfile.lock
RUN bundle install
COPY . /app

```


GemfileはRailsのバージョンを指定します。
後に実行する `bundle install` にて
デフォルトで必要なGemパッケージ群が上書きされます。

```
$ cat Gemfile

source 'https://rubygems.org'
gem 'rails', '5.2.1'
```

docker compose ファイルを記載します。
今回は必要な最小構成で記載します。

```
$ cat docker-compose.yml

version: '3'
services:
  web:
    build: .
    command: bundle exec rails s -p 3000 -b '0.0.0.0'
    volumes:
      - .:/app
    ports:
      - 3000:3000
    depends_on:
      - db
    tty: true
    stdin_open: true
  db:
    image: mysql:5.7
    volumes:
      - db-volume:/var/lib/mysql
    environment:
      MYSQL_ROOT_PASSWORD: password
volumes:
  db-volume:
```

Railsを初期化します。

※既に実行している場合はエラーが表示されます。

```
$ docker-compose run web rails new . --force --database=mysql
```

```
$ cat config/database.yml

default: &default
  adapter: mysql2
  encoding: utf8
  pool: <%= ENV.fetch("RAILS_MAX_THREADS") { 5 } %>
  username: root
  password: password # 追加
  host: db # 変更
```

データベース(DB)を作成します。
```
$ docker-compose run web bundle exec rails db:create
```

docker composeを起動してアプリケーションサーバを実行します。
```
$ docker-compose up
```

ブラウザにてアプリケーションサーバが起動したことを確認します。
```
$ open localhost:3000
```

docker composeを停止させます。
```
$ docker-compose down
```

以上です。