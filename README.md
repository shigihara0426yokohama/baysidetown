# baysidetown ゲームデータ

ベイサイドタウンが実行時に読むデータ置き場です。ゲームは `catalog.json` を見てファイルを探します。
ファイルを足す・名前を変えるときは、作る側の道具 (`tools/make_repo.mjs`) で `catalog.json` も作り直してください。

## フォルダ

| フォルダ | 中身 | 頭の文字 |
|---|---|---|
| wear/basic/ | ふだんの服（wb_001 は最初から着られる1着） | wb_ |
| wear/uniform/ | お仕事ユニフォーム・チャイナ | wu_ |
| wear/cos/ | コスプレ | wc_ |
| wear/cute/ | かわいい服・ふだん着 | wf_ |
| wear/kigurumi/ | 着ぐるみ | wk_ |
| wear/yoroi/ | 甲冑（国の甲冑、10種） | wy_ |
| wear/shogun/ | 白鷺の軽装鎧（将軍甲冑、10種） | ws_ |
| wear/under/ | 下着（ふんどし・さらし） | wn_ |
| weapons/hand/ | 手持ち武器 | wp_ |
| weapons/ascend/ | ASCEND 武器（絵をまとめた1枚＋一覧） | as_ |
| animals/ | どうぶつ glb 22種（12階のどうぶつ保護区・ふわもこで全部使う、lp2.js が読む）。詳しくは animals/README.md | — |

wear/kacchu/・wear/shirasagi/ は部位ごとの元ファイル（ポーズ一覧が読む）。ゲームは wy_・ws_・wn_ のまとめたファイルを読みます。

ファイル名は `頭の文字_3けた番号_ローマ字名.glb`（例 `wc_001_maid.glb`）。
日本語名は URL で文字化けしやすいので、名前・説明は catalog.json と CMS（BsItems）に入れます。

## 番号のルール
- 番号は一度つけたら変えない（セーブ・CMS がこの番号で持ち物を覚えます）。
- 消すときは番号を空き番にし、使い回さない。新しいものは最後の番号の次。

## 更新のしかた
1. GitHub の `baysidetown` リポジトリ（公開）の一番上に、このフォルダの中身をそのまま置く。
2. Web からなら1回100ファイルまで。フォルダごとに分けて上げると楽です。
3. ファイルを差しかえると catalog.json の `v`（指紋）が変わり、プレイヤーの端末は次回その1着だけ読み直します。
