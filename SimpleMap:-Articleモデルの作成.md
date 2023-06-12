ArticleをScafflodを利用して作成します。

```
$ docker-compose run web rails g scaffold article title address:string latitude:float longitude:float
$ docker-compose run web rake db:migrate
```

Scafflod実行時に以下のようなファイルが作成されます。

```
[+] Building 0.0s (0/0)
[+] Creating 1/0
 ✔ Container rails-docker-db-1  Running                                                                                                                                                                0.0s
[+] Building 0.0s (0/0)
Running via Spring preloader in process 21
      invoke  active_record
      create    db/migrate/20230612141249_create_articles.rb
      create    app/models/article.rb
      invoke    test_unit
      create      test/models/article_test.rb
      create      test/fixtures/articles.yml
      invoke  resource_route
       route    resources :articles
      invoke  scaffold_controller
      create    app/controllers/articles_controller.rb
      invoke    erb
      create      app/views/articles
      create      app/views/articles/index.html.erb
      create      app/views/articles/edit.html.erb
      create      app/views/articles/show.html.erb
      create      app/views/articles/new.html.erb
      create      app/views/articles/_form.html.erb
      invoke    test_unit
      create      test/controllers/articles_controller_test.rb
      create      test/system/articles_test.rb
      invoke    helper
      create      app/helpers/articles_helper.rb
      invoke      test_unit
      invoke    jbuilder
      create      app/views/articles/index.json.jbuilder
      create      app/views/articles/show.json.jbuilder
      create      app/views/articles/_article.json.jbuilder
      invoke  assets
      invoke    coffee
      create      app/assets/javascripts/articles.coffee
      invoke    scss
      create      app/assets/stylesheets/articles.scss
      invoke  scss
   identical    app/assets/stylesheets/scaffolds.scss
```

アクセスすると以下のような画面が表示されます。
CRUDが利用できることを確認します。

### 一覧ページ

```
$ open http://localhost:3000/articles
```

<img width="1170" alt="image" src="https://github.com/nekakoshi/lessons/assets/18080622/190149fb-3991-4736-a17b-10510a0f35aa">


### 作成ページ

```
$ open http://localhost:3000/articles/new
```

<img width="1170" alt="image" src="https://github.com/nekakoshi/lessons/assets/18080622/ad27b191-76d2-4270-a2dd-d34d1381b25a">


### 詳細ページ

ID：1 が異なる可能性があります。

```
$ open http://localhost:3000/articles/1
```

<img width="1176" alt="image" src="https://github.com/nekakoshi/lessons/assets/18080622/18d32ab2-f19e-433c-81f3-1cbb8e789dc5">

### 編集ページ

```
$ open http://localhost:3000/articles/1/edit
```

<img width="1183" alt="スクリーンショット 2023-06-12 23 06 14" src="https://github.com/nekakoshi/lessons/assets/18080622/4ad2ac2e-85c3-4c49-a3a4-85b51095acb8">

### 削除

「削除」ボタンをクリックすると削除されます。