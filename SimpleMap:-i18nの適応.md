
### Gemfile追加

```
# Gemfile
gem 'rails-i18n', '~> 5.1'
```

### デフォルトのlocaleを設定

```
# config/application.rb

module BoardApp
  class Application < Rails::Application
    config.time_zone = 'Tokyo'
    config.active_record.default_timezone = :local

    #　以下の記述を追記する(設定必須)
    # デフォルトのlocaleを日本語(:ja)にする
    config.i18n.default_locale = :ja

    config.i18n.load_path += Dir[Rails.root.join('config', 'locales', '**', '*.{rb,yml}').to_s]

  end
end
```

### 辞書の取得

```
$ wget -O config/locales/ja.bootstrap.yml https://raw.githubusercontent.com/heartrails/rails4-example/master/config/locales/ja.bootstrap.yml
```