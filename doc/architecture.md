# coastline-10000y-asmr アーキテクチャ

## ディレクトリ構成

```text
coastline-10000y-asmr/
├── PROMPT.md
├── README.md
├── CONVERSATION.md
├── Dockerfile
├── docker-compose.yml
├── nginx.conf
├── .gitignore
├── doc/
│   └── architecture.md
└── src/
    ├── assets/
    │   ├── japan_land_50m.geojson
    │   ├── japan_coastline_50m.geojson
    │   ├── ne_50m_admin_0_countries.geojson
    │   ├── ne_50m_coastline.geojson
    │   ├── tokyo_bay_ancient_proxy.geojson
    │   ├── tokyo_bay_water_osm.geojson
    │   └── tokyo_bay_modern_osm.geojson
    ├── index.html
    ├── summary.html
    └── narration-script.json
```

## 使用ライブラリ

| ライブラリ / 技術 | バージョン | 用途 |
|---|---:|---|
| HTML5 Canvas 2D API | ブラウザ標準 | 海岸線、潮流粒子、発光、残像描画 |
| Vanilla JavaScript | ES2020 相当 | GeoJSON 読み込み、投影、タイムライン制御 |
| Natural Earth admin-0 countries | 50m | 日本の国境ポリゴンから抽出した現在地形 |
| OpenStreetMap / Nominatim GeoJSON | ODbL | 現代東京湾の湾面・湾輪郭、現代埋立地、人工島、海ほたる、東京湾アクアライン |
| Local Tokyo Bay GeoJSON / vectors | 手動定義 | 古東京湾奥GeoJSON、江戸埋立の復元・代理表示 |
| nginx | alpine | 静的ファイル配信 |
| Docker Compose | v2 | ローカル開発起動 |

## コンテナレベルのデータフロー

```mermaid
graph LR
    Browser[ブラウザ<br/>localhost:8887] --> Nginx[nginx コンテナ<br/>port 80]
    Nginx --> Index[src/index.html]
    Nginx --> Summary[src/summary.html]
    Nginx --> Narration[src/narration-script.json]
    Nginx --> Land[src/assets/japan_land_50m.geojson]
    Nginx --> Coastline[src/assets/japan_coastline_50m.geojson]
    Nginx --> AncientBay[src/assets/tokyo_bay_ancient_proxy.geojson]
    Nginx --> ModernBay[src/assets/tokyo_bay_water_osm.geojson]
    Nginx --> ModernLayers[src/assets/tokyo_bay_modern_osm.geojson]
```

## モジュールレベルのデータフロー

```mermaid
graph TB
    GeoJSON[Natural Earth GeoJSON] --> Parser[LineString Parser]
    ModernGeoJSON[OSM / Nominatim GeoJSON] --> FeatureParser[Feature Layer Parser]
    ProxyGeoJSON[Ancient Bay Proxy GeoJSON] --> FeatureParser
    Parser --> Projection[Tokyo Bay View Projection]
    FeatureParser --> Projection
    Projection --> CoastPaths[Reference Paths]
    Timeline[Era Timeline] --> Layers[Layer Visibility]
    Input[Pause / Surge / Reset / Tap] --> Timeline
    CoastPaths --> Renderer[Canvas Renderer]
    Layers --> Renderer
    Particles[Tide Particle Field] --> Renderer
    Renderer --> HUD[HUD Counters / CTA]
```

## データ出典

- Natural Earth 50m Admin-0 Countries GeoJSON via geojson.xyz CDN: `https://d2ad6b4ur7yvpq.cloudfront.net/naturalearth-3.3.0/ne_50m_admin_0_countries.geojson`
- Natural Earth は地図製作用の公開データセットで、国境ポリゴンや海岸線などの物理ベクターデータを提供している。
- 現代地形は `admin=Japan` の国境ポリゴンを参照する。
- 関東の現在地形は `src/assets/japan_land_50m.geojson`、現在海岸線は `src/assets/japan_coastline_50m.geojson` を背景参照として描画する。
- 古東京湾奥は `src/assets/tokyo_bay_ancient_proxy.geojson` の GeoJSON として読み込む。これは視覚化用の復元代理レイヤーであり、測量済みの古海岸線ではない。
- 現代の東京湾湾面・湾輪郭は OpenStreetMap/Nominatim 由来の `src/assets/tokyo_bay_water_osm.geojson` を使用する。ただし、このポリゴンは羽田などの人工海岸線を含む現代輪郭なので、古代・江戸フェーズのベースには使わない。
- 現代の埋立地・人工島・アクアラインは OpenStreetMap/Nominatim 由来の `src/assets/tokyo_bay_modern_osm.geojson` を使用する。
- 古東京湾奥と江戸埋立は復元・代理表現としてローカルレイヤーで定義し、現代OSM輪郭とは分離している。

## シミュレーション設計

- タイムラインは関東の現在海岸線、古東京湾奥、江戸の埋立、現代の埋立地、海ほたる/アクアライン、全体比較を 18 秒ループで巡回する。
- OSMの現代東京湾輪郭は現代埋立地と同じタイミングで表示し、冒頭から人工的な凹凸が見えないようにする。
- カメラは東京湾全体、江戸前の海、現代埋立地、海ほたる、東京湾全体の順に自動ズームする。
- 羽田空港、お台場、豊洲・有明、浦安/TDR、幕張/千葉港、京浜工業地帯を橙の面で表示する。
- 海ほたるは点、東京湾アクアラインは点線で表示する。
- 背景波線と Canvas グローは使わない。

## UI 設計

- 0秒目から日本地図、巨大テロップ、年カウンター、潮位ゲージを表示する。
- 右端・下端の YouTube UI に隠れやすい領域を避け、主要テキストを左寄りか中央寄りに配置する。
- 明るい海岸線と深い黒背景を使い、地図の輪郭がサムネイルでも識別できるようにする。
