# sage-library-aozora-1

VRChat ワールド「大図書館 Grand Library」の「青空文庫の棚」で読む本のデータです。
Book data for the "Aozora Bunko shelf" in the VRChat world "Grand Library".

## どの本を置いているか / Selection
- 青空文庫（https://www.aozora.gr.jp/）で公開されている作品のうち、日本とアメリカの両方で著作権が切れた作品だけを置いています（第 1 弾 300 作）。
  Only works in the public domain in both Japan and the United States (300 works in batch 1), taken from Aozora Bunko.
- 選び方と置けない本の一覧 / Rules and the list of works we do not include:
  https://noattilabo.com/worlds/grand-library/aozora/

## 変えた所 / Changes
- ワールドの縦書きのページに分け、ルビなどの記号を外しました。本文は変えていません。
  Paginated for vertical reading in the world; ruby and visual markup removed. The text itself is unchanged.
- 書体にない字は近い字に替え、表せない字は「※〔字の形の説明〕」で示しました。
  Characters missing from the font are replaced with close forms; unrepresentable ones are shown as "※〔description〕".
- 各作品の最後のページに、底本と、入力・校正をした方のお名前、青空文庫の表示をそのまま残しています。
  Each work keeps Aozora Bunko's colophon (source edition, input and proofreading volunteers) on its last page.

## お断り / Note
- 出所として青空文庫の名前を書いていますが、青空文庫がこの棚に関わっているわけではありません。
  Aozora Bunko is credited as the source; it is not involved in this shelf.
- AI で書き下ろした大図書館のほかの本とは、別の置き場所にしています。
  Kept separate from the library's AI-written books.

## 中身 / Layout
- `books/v1/index.bin` — 束の目録 / bundle index
- `books/v1/b<NNNN>.bin` — 縦書きのページの束（1 束 20 作まで）/ vertical-text bundles (up to 20 works each)
- `books/v1/catalog.tsv` — 作品の一覧（作品名・著者・ページ数・図書カードの URL）/ catalog
