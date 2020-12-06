gem 'bootstrap-sass'
gem 'twitter-bootstrap-rails'

$ bundle install

$ rails g bootstrap:install less
  ¦ ¦ insert  app/assets/javascripts/application.js
  ¦ ¦ create  app/assets/javascripts/bootstrap.js.coffee
  ¦ ¦ create  app/assets/stylesheets/bootstrap_and_overrides.css.less
  ¦ ¦ create  config/locales/en.bootstrap.yml
  ¦ ¦ ¦ gsub  app/assets/stylesheets/application.css

$ rails g bootstrap:layout
  ¦ conflict  app/views/layouts/application.html.erb
Overwrite /home/ec2-user/environment/sample/app/views/layouts/application.html.erb? (enter "h" for help) [Ynaqdhm]
  ¦ ¦ ¦force  app/views/layouts/application.html.erb

$ rails g bootstrap:layout apprication fluid
  ¦ ¦ create  app/views/layouts/apprication.html.erb

$ rails g bootstrap:themed Articles -f
  ¦ ¦ ¦force  app/views/articles/index.html.erb
  ¦ ¦ ¦force  app/views/articles/new.html.erb
  ¦ ¦ ¦force  app/views/articles/edit.html.erb
  ¦ ¦ ¦force  app/views/articles/_form.html.erb
  ¦ ¦ ¦force  app/views/articles/show.html.erb


### 新規ファイルを作成する
$ app/assets/stylesheets/application.scss
@import "bootstrap-sprockets";
@import "bootstrap";

$ rm app/assets/stylesheets/application.css

$ rails s

$ open https://a0814aeeedf84461ac3f0cbf36b5a3dc.vfs.cloud9.ap-northeast-1.amazonaws.com/articles