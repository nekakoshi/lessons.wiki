
## Gemfileに追加する

```
# Gemfile
gem 'font-awesome-rails'
```

### scssに追加する

```
$ app/assets/stylesheets/application.scss
@import "font-awesome";
```

### テンプレートに追加する

テンプレートに [awesome icon](https://fontawesome.com/v4/icon/map-marker) を追加しましょう。

`fa-map-marker` がついた `i` タグを追加すると以下のように表示されます。

```
$ vim app/views/articles/show.html.erb

<%- model_class = Article -%>
<div class="page-header">
<h1>
  <i class="fa fa-map-marker" aria-hidden="true"></i>
  <%=t '.title', :default => model_class.model_name.human.titleize %>
  </h1>
</div>
```


<img width="1184" alt="image" src="https://github.com/nekakoshi/lessons/assets/18080622/b40834ef-fca3-415c-8807-b6b7c6cb1fda">

