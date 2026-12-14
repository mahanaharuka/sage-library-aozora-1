# 大図書館の青空文庫棚

VRChat ワールド「大図書館 / Grand Library」で使う縦書きの配信データです。青空文庫で公開されている作品から4,388点を収録しています。配信データの更新とワールド本体の更新には時間差があります。館内で読める範囲は[大図書館の案内](https://noattilabo.com/worlds/grand-library/#collections)をご覧ください。

## 出典と組版

- 作品の出典は各作品の図書カードと巻末に記載しています。[青空文庫の作家別作品一覧拡充版](https://www.aozora.gr.jp/index_pages/person_all.html)の書誌データを選別し、館内の番号、見開き、読みなどの情報を付けて目録にしています。
- 書誌データの提供元は青空文庫です。書誌データには[クリエイティブ・コモンズ 表示 4.0 国際](https://creativecommons.org/licenses/by/4.0/)が適用されます。[収録ファイルの取り扱い規準](https://www.aozora.gr.jp/guide/kijyunn.html)には、作品ファイルと書誌データの扱いがそれぞれ記載されています。
- 作品を館内の縦書きに合わせて改行・改ページし、ルビや注記の記号を外しました。書体にない字は近い字や字形の説明に置き換えています。作品ごとの底本、入力や校正の記録は巻末をご覧ください。
- 青空文庫が運営に関わっているわけではありません。[選定と取り扱い](https://noattilabo.com/worlds/grand-library/aozora/)

## ファイル

- `books/v1/catalog.tsv` は作品の目録です。通番と行の位置を保つため、対象外の行には管理用の番号とページ数・文字数のゼロだけを残しています。掲載点数には空き枠を含めません。
- `books/v1/index.bin` は本文ファイルごとの版と収録点数を示します。
- `books/v1/bNNNN.bin` は最大20作品の縦書き本文を文字表で圧縮したファイルです。対象外の位置には本文や題名を入れていません。

## English

This collection holds 4,388 selections from [Aozora Bunko](https://www.aozora.gr.jp/) for the Grand Library world in VRChat. The published world and this data set update separately. The [visitor guide](https://noattilabo.com/en/worlds/grand-library/#collections) describes availability in the world.

We filtered and reorganized the bibliographic data from Aozora Bunko’s [extended catalog](https://www.aozora.gr.jp/index_pages/person_all.html), available under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See Aozora Bunko’s [guidelines](https://www.aozora.gr.jp/guide/kijyunn.html) for the separate terms covering the works. Aozora Bunko has no role in operating this project.

For vertical reading, we adjusted line and page breaks, removed ruby and annotation markup, and substituted similar glyphs or descriptions where the typeface lacked a character. Each catalog entry links to the source record. The books retain their source and contributor credits. Catalog rows retain their original slot positions. Empty slots contain only the location numbers and zero page and character counts.
