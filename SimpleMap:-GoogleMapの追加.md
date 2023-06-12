```
# Gemfile

gem "gmaps4rails"

gem "geocoder"

gem "geokit-rails"

gem 'dotenv-rails'
```

https://developers.google.com/maps/premium/apikey/geocoding-apikey?hl=ja

```
$ bundle install
```

```
### ファイルを追加
$ wget -O app/assets/javascripts/underscore-min.js http://underscorejs.org/underscore-min.js
```

```
# app/assets/javascripts/application.js
//= require underscore-min
//= require gmaps/google
```

### 環境変数に値を設定する。

```
# .env
GOOGLE_MAP_APIKEY=
```

### 緯度経度検索を追加

```
# app/controllers/articles_controller.rb
def index
  ### 基準点の場所
  article =  Article.first

  ### 検索範囲の数値、単位はKM
  ### 単位はKM
  ### デフォルトは10
  distance_km = params[:distance] || 10

  ### 緯度経度の検索
  ### 基準点からの検索距離内を条件として検索
  ### 緯度経度を保持しているデータを対象とする
  @articles = Article.within(distance_km, origin: article.location)
    .by_distance(origin: article.location)
    .where.not(id: article.location)

  ### 表示マーカーのフォーマットを整形する
  @location_markers = Gmaps4rails.build_markers @articles do |article, marker|
    ### マーカーに緯度経度のデータを追加する。
    marker.lat article.latitude
    marker.lng article.longitude
    ### クリック時の表示情報を追加する。(HTMLタグ利用可能)
    marker.infowindow "<strong>#{article.title}</strong>"
    ### 表示時のアイコンを指定する。
    marker.picture({
      #url: ActionController::Base.helpers.asset_path('aed.png'),
      width: 32,
      height: 32
    })
    marker.json({id: article.id, icon: ''})
  end
end
```

### viewの設定

```
# app/views/articles/index.html.erb

  <div id="map" style='width: 100%; height: 500px;'></div>
  <br>
  <div class="row">
    <%= form_for(Article.new, url: articles_path, method: :get,  class: "form-horizontal") do |f| %>
      <div class="col-sm-3">
        <%= f.select :distance, [['1km', 1], ['2km', 2], ['3km', 3], ['5km', 5], ['10km', 10], ['20km', 20]], { include_blank: false, selected: params[:distance] }, {name: 'distance',class: "form-control" } %>
      </div>
      <div class="col-sm-3"></div>
      <div class="col-sm-4"></div>
      <div class="col-sm-2">
        <input type="submit" name="commit" value="検索する" class="btn btn-primary" data-disable-with="検索する" />
      </div>
    <% end %>
  </div>

[snip]

<script src="//maps.google.com/maps/api/js?key=<%= ENV.fetch("GOOGLE_MAP_APIKEY") %>"></script>
<script src="//cdn.rawgit.com/mahnunchik/markerclustererplus/master/dist/markerclusterer.min.js"></script>

<script type="text/javascript">
  handler = Gmaps.build('Google');
  handler.buildMap({ provider: {}, internal: {id: 'map'}}, function(){
    markers = handler.addMarkers(<%=raw @location_markers.to_json %>);
    handler.bounds.extendWith(markers);
    handler.fitMapToBounds();
    handler.getMap().setZoom(13);
  });
</script>
```

### モデルの修正

```
# app/models/article.rb
class Article < ApplicationRecord
  acts_as_mappable default_units: :kms,
    default_formula: :sphere,
    distance_field_name: :distance,
    lat_column_name: :latitude,
    lng_column_name: :longitude

  def location
    [self.latitude, self.longitude]
  end
end
```

<img width="817" alt="image" src="https://github.com/nekakoshi/lessons/assets/18080622/cf4a334b-e42e-4aa6-9a7f-3960d32fa423">
