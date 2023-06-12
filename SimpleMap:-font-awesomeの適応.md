
```
# Gemfile
gem 'font-awesome-rails'
```

```
$ app/assets/stylesheets/application.scss
@import "font-awesome";
```


テンプレートに [awesome icon](https://fontawesome.com/v4/icon/map-marker) を追加しましょう。

```
$ vim app/views/articles/show.html.erb

<i class="fa fa-map-marker" aria-hidden="true"></i>
```
