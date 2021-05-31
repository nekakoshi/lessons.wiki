以下は実装話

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