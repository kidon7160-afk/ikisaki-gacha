# いきさきガチャ

ごはんやカフェの行き先を、ガチャで決めるWebアプリです。

https://kidon7160-afk.github.io/ikisaki-gacha/

## できること

- 地図を丸で囲む、場所の名前で検索する、現在地を使う、のどれかで範囲を決める
- 目的、予算、気分、好みで中身を絞ってガチャをまわす
- お店の営業時間、電話、住所、支払い方法などをアプリの中で見る（登録がある項目だけ）
- アプリの中で、徒歩か自転車の道案内を見る
- 行ったお店の写真を、コレクション棚に飾る

写真、メモ、設定は、使っている端末のブラウザの中にだけ保存されます。

## しくみ

`index.html` と `lib` フォルダで動きます。ビルドは要りません。

- お店データ: © OpenStreetMap contributors（Overpass API）
- 地図: OpenFreeMap © OpenMapTiles Data from OpenStreetMap（配色は `lib/map-style.json`）。使えない環境ではOpenStreetMapの標準タイル
- 場所の検索: Nominatim、国土地理院 地名検索
- 予算と写真（任意）: ホットペッパーグルメ Webサービス。APIキーは画面の「条件を絞る」から各自で入力します
- 道順: Valhalla（FOSSGIS の公開サーバー）。道案内のときだけ現在地を送ります
- 地図ライブラリ: Leaflet 1.9.4、MapLibre GL JS 5.24.2、maplibre-gl-leaflet 0.1.4（ライセンスは `LICENSE-leaflet.txt` と `lib` の中）
