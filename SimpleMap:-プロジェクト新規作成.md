以下は実装話

## 教材となる環境を取得する。

以下の手順でサンプルを取得します。

```
$ git clone https://github.com/nekakoshi/lessons.git
$ cd lessons/simple-map
```

```
$ bundle install 
```

```
$ bundle exec rails db:create
Created database 'db/development.sqlite3'
Created database 'db/test.sqlite3
```

```
$ bundle exec rails db:migrate
```

```
$ bundle exec rake db:seed
```

```
$ bundle exec rails s
```

サーバが起動している状態で、別ターミナルなどでサイトを表示する。
```
$ open http://localhost:3000
```

![image](https://user-images.githubusercontent.com/18080622/120203144-5d219e80-c262-11eb-9586-4cc2a6778239.png)


学習する内容のゴールは以下の地図サービスを作ります。

```
http://localhost:3000/articles
```

![image](https://user-images.githubusercontent.com/18080622/120203635-e3d67b80-c262-11eb-8bf5-e98db4e1b260.png)


## 開発環境の調整

必要な場合は以下のような手順で調整してください。

```
git config --global core.editor vim
```

```
$ git init
Initialized empty Git repository in /home/ec2-user/environment/sample/.git/
```

```
$ git add .
```

```
$ git commit . -m 'my first commit'
```