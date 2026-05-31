# Coastline 10000y ASMR

東京湾に注目し、古代の湾奥、江戸の埋立、現代の埋立地・人工島・海ほたるを重ねて見せる縦長ビジュアルです。

## Features

- 東京湾だけにフォーカスし、他地域には遷移しない構成
- 関東の現在地形と海岸線を Natural Earth GeoJSON で背景表示
- 古東京湾奥の青い面を `src/assets/tokyo_bay_ancient_proxy.geojson` として読み込み
- 現代の東京湾湾面・湾輪郭は OpenStreetMap/Nominatim 由来の GeoJSON を使用し、現代フェーズ以降だけ表示
- 古代の海・湿地、江戸の埋立、現代の埋立地を別レイヤーで表示
- 羽田空港、お台場、豊洲・有明、浦安/TDR、幕張/千葉港、京浜工業地帯を橙で表示
- 海ほたると東京湾アクアラインを点線と点で表示
- 海岸線の呼吸風アニメーションを使わず、比較対象の輪郭を安定表示
- 背景波線とグローを使わず、初期輪郭を全編で参照線として表示
- 現代埋立地・人工島・アクアラインは OpenStreetMap/Nominatim 由来の GeoJSON を使用
- 古東京湾奥と江戸埋立は復元・代理表現として扱い、現代OSM輪郭とは分離
- 発光する海岸線、潮流粒子、残像、HUD カウンター
- YouTube ショート用 9:16 レイアウト
- Docker / nginx による静的配信

## Quick Start

```bash
docker compose up -d
```

ブラウザで `http://localhost:8887` を開きます。

## Controls

- `Pause`: アニメーション停止 / 再開
- `Surge`: 一時的に潮位変化と粒子を強調
- `Reset`: タイムラインを初期化
- `Tap / Click`: 画面タップでも Surge を発火

## Technology

- HTML / CSS / JavaScript
- Canvas 2D API
- Natural Earth Admin-0 Countries GeoJSON
- OpenStreetMap / Nominatim GeoJSON
- nginx on Docker
