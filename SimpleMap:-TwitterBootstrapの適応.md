## 目的

WEBサイトを運営するためにデザインは非常に重要です。
しかしデザインを1から作ると時間がかかります。

そこで Bootstrapを利用して整ったデザインを手軽に利用します。

ここでは追加方法を記述します。

## 手順

### Gemfile

bootstrap関連のGemfileを追加します。

```
# Gemfile

gem 'bootstrap-sass'

gem 'twitter-bootstrap-rails'
```

```
$ bundle install
```

### lessの適応

```
$ rails g bootstrap:install less
     insert  app/assets/javascripts/application.js
     create  app/assets/javascripts/bootstrap.js.coffee
     create  app/assets/stylesheets/bootstrap_and_overrides.css.less
     create  config/locales/en.bootstrap.yml
       gsub  app/assets/stylesheets/application.css
```

### layoutの変更

```
$ rails g bootstrap:layout
   conflict  app/views/layouts/application.html.erb
Overwrite /home/ec2-user/environment/sample/app/views/layouts/application.html.erb? (enter "h" for help) [Ynaqdhm]
   force  app/views/layouts/application.html.erb
```

```
$ rails g bootstrap:layout apprication fluid
      create  app/views/layouts/apprication.html.erb
```

### デザインの変更

既にScaffoldで作成されたテンプレートをBootstrapに変更します。

```
$ rails g bootstrap:themed Articles -f
    force  app/views/articles/index.html.erb
    force  app/views/articles/new.html.erb
    force  app/views/articles/edit.html.erb
    force  app/views/articles/_form.html.erb
    force  app/views/articles/show.html.erb
```


### 新規ファイルを作成する

```
$ app/assets/stylesheets/application.scss
@import "bootstrap-sprockets";
@import "bootstrap";
```

不要ファイルを削除する

```
$ rm app/assets/stylesheets/application.css
```