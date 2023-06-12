ArticleをScafflodを利用して作成します。

```
$ rails g scaffold article title address:string latitude:float longitude:float
$ rake db:migrate
$ rails s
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

<img width="1170" alt="image" src="https://github.com/nekakoshi/lessons/assets/18080622/9878ed32-32ed-4922-9105-f7603c9eb6bb">

### 編集ページ

```
$ open http://localhost:3000/articles/1/edit
```

<img width="1183" alt="スクリーンショット 2023-06-12 23 06 14" src="https://github.com/nekakoshi/lessons/assets/18080622/4ad2ac2e-85c3-4c49-a3a4-85b51095acb8">

### 削除

「削除」ボタンをクリックすると削除されます。