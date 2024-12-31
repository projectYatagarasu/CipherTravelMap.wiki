ごちゃまぜページ

* 目標
  + 旅人サイファのお出かけブログで利用する、旅人サイファのお出かけマップを作成する
    - github pages とか？

* そもそも、お出かけマップとは
  + 旅人サイファのお出かけマップで紹介されたグルメや場所をまとめるサイト

* 機能
  + 場所検索機能
    - ピン打ち
      + 現在地から XXX m 以内とか 
    - マップに対応したサイト URL を添付
    - 全選択、一部選択
      + 最初は日本地図があるだけ
      + チェックボックスで対応
      + チェックしたところをアウトプットしてもおもしろいかも
  + 経路表示機能
    - 現在地から
    - 経路を google map で開くみたいなリンクがあってもいいかもしれない
  + カテゴリ検索機能
    - グルメ
    - 観光
    - 絶景

* 実装方法
  + google map api
    - 月額 200ドルまで
  + openstreetmap
    - 無料
    - クレジットをつける必要あり（重要）
  + google my map
    - 最有力候補だった
    - レイヤーを追加できるのだが、10個まで
    - 各レイヤーにつき、場所は 2000 箇所まで
  + uMap
    - https://umap.openstreetmap.fr/ja/
    - ライセンス（http://dohokugeo.blogspot.com/2014/12/umap_99.html）
    - umapを使ったフリーマイマップの作り方（https://www.slideshare.net/slideshow/umap-71621343/71621343）
    - あなたのお勧めマップ作ってみよう！ OpenStreetMap活用編 uMap（https://www.slideshare.net/slideshow/openstreetmap-umap/122661064）

制限に行き次第別の検討をしなくてはならない  
場所の検索（緯度経度がしっかりしていれば、別の方法でも問題ない）  
そもそも、2000も行くのか？行く可能性は十分ある

* 参考
  + オープンストリートマップでオリジナル地図を作成しよう | mLAB
    - https://mukai-lab.info/pages/tech/leaflet/leaflet/