# safetabi-data

SafeTabi が使う防災データ（GeoJSON）です。GitHub Actions が自動で更新します。手で編集しないでください。
いまの対象は東京都だけです。

## 出典

公開されているデータを加工して作成しました。加工の内容は、必要な項目の選択、区域の結合、約 1 km 四方の区画での分割、座標の丸めなどです。

| フォルダ | 出典 | 利用条件 |
|---|---|---|
| `shelter/` | [国土地理院 指定緊急避難場所データ](https://hinanmap.gsi.go.jp/hinanjocp/hinanbasho/koukaidate.html) | 国土地理院コンテンツ利用規約（PDL1.0） |
| `hazard/flood/` | [国土数値情報（洪水浸水想定区域データ）](https://nlftp.mlit.go.jp/ksj/gml/datalist/KsjTmplt-A31a-2025.html)（国土交通省） | CC BY 4.0 |
| `hazard/landslide/` | [国土数値情報（土砂災害警戒区域データ）](https://nlftp.mlit.go.jp/ksj/gml/datalist/KsjTmplt-A33-2025.html)（国土交通省） | CC BY 4.0 |
| `hazard/tsunami/` | [国土数値情報（津波浸水想定データ）](https://nlftp.mlit.go.jp/ksj/gml/datalist/KsjTmplt-A40-2023.html)（国土交通省） | CC BY 4.0 |
| `area/` | [国土数値情報（行政区域データ）](https://nlftp.mlit.go.jp/ksj/gml/datalist/KsjTmplt-N03-2026.html)（国土交通省）、[市区町村別メッシュ・コード一覧](https://www.stat.go.jp/data/mesh/m_itiran.html)（総務省統計局） | CC BY 4.0、公共データ利用規約（PDL1.0） |

各データの基準日は `manifest.json` の `source_date` にあります。

## 英語名と訳

`shelter/` の英語名（`name_en`）・施設の種類（`facility_type`）・備考の訳（`note_i18n`）は、SafeTabi が独自に加えたものです。
**英語名の多くは公式の名称ではなく**、読みが誤っている可能性があります。正しい名称は日本語名（`name`）と備考の原文（`note`）で確認してください。

## 注意

- 最新の情報ではないことがあります。災害のときは、必ず市区町村の情報を確認してください
- 指定緊急避難場所は、災害の危険から命を守るために緊急に避難する場所で、避難生活を送る指定避難所とは違います
- 避難場所は災害の種類ごとに指定されています。`disaster_types` にない種類の災害では使えません
- 避難場所の情報は随時更新されます。最新の状況は市区町村に確認してください
