# 公開前チェック（最終）: ai-editorial-team-story-09（2026-11-29・リク）

対象: `src/content/blog/ai-editorial-team-story-09.md`（pubDate 2026-11-29）／画像3点／`dist/`（既存ビルドを検査。再ビルドなし）

## 判定: OK（公開ブロッカーなし。任意の指摘のみ）

前回（11/25）の必須指摘「画像3ファイル未作成」は解消済み。

## 1. 画像の表示
| 項目 | 結果 |
|---|---|
| hero `public/images/hero/...-09.jpg` | 実在・1024×576・目視OK（水彩の机上の絵。壊れ・文字混入なし） |
| hero-thumb `public/images/hero-thumb/...-09.jpg` | 実在・480×270・目視OK |
| 本文画像 `public/images/blog/...-09-canva-fail.png` | 実在・840×472・目視OK（白背景に物が横一列。記事の説明と一致。左端PCが切れている点も本文と整合） |
| dist記事ページの hero | `<img src="/images/hero/ai-editorial-team-story-09.jpg">` ／ dist/images に実在 |
| dist記事ページの本文画像 | `/images/blog/...-canva-fail.png` ／ dist/images に実在。altあり |
| `dist/index.html`・`dist/blog/index.html` のカード | どちらも `/images/hero-thumb/ai-editorial-team-story-09.jpg` を参照（dist/images/hero-thumb に実在） |
| OGP | `og:image`・`twitter:image` とも `https://naoki-blog.com/images/hero/ai-editorial-team-story-09.jpg`（正）。og:url・canonical は `https://naoki-blog.com/blog/ai-editorial-team-story-09/`（末尾スラッシュあり） |

## 2. リンク
- 内部リンク（本文・あわせて読みたい）7種すべて末尾スラッシュあり、`dist/` に実在: `/blog/iryouhoken-kaiyaku-nencho-koujo/`、`-02/`、`-05/`、`-06/`、`-08/`、`/blog/ai-editorial-team-story/`。前回任意提案だった第2回・第5回リンクも反映済み。
- 外部リンク12件: すべて `https://` で書式の欠落・括弧崩れなし。本文の出典12件はすべて末尾「参考資料」にも載っている（12件一致、確認日つき）。参考資料は「あわせて読みたい」の直前で規定どおり。
- URLの疎通確認（実際に開けるか）は今回未実施（依頼範囲外）。前回、TechCrunchのみcurlで403（ボット弾きの可能性）。内容の再確認が終わっているなら不要、未確認ならブラウザで1回開くことを推奨。

## 3. title・description
- title: **36字**「画像の「商用OK」を確かめ、最初の1枚を見送った話｜AI編集部の成長記録」。目安25〜37字内（第5回36字、第8回35字と同水準）。前回の36字案から変更あり、問題なし。
- description: **104字**（目安80〜120字内）。「画像生成AI」「ライセンス」を含み、本文変更後も整合。
- 重複: 他記事と title・description の重複なし（`src/content/blog/` 全体で重複検出ゼロ）。

## 4. HTMLコメント・frontmatter
- ソース `.md` のHTMLコメント: 0件（OK）。dist記事ページの `<!--` はサイト共通テンプレート（Google Analytics・検索オーバーレイ等）のもので、記事本文由来ではない。第6回と同数（2件）。
- frontmatter: title・pubDate・category「開発」・description・emoji は必須項目すべてあり。任意の heroImage・series「AI編集部の成長記録」・episode 9 も型に合致。updatedDate なし（新規公開なので正しい）。
- 太字は `<strong>` で記述され、dist上に35箇所出力。本文に `**` の残りなし。

## 5. sitemap
- `dist/sitemap-0.xml` に `https://naoki-blog.com/blog/ai-editorial-team-story-09/` が1件入っている（OK）。

## 任意の改善（公開後で可）
1. 第6回の「あわせて読みたい」末尾に本記事を1行追記（クロール導線。次回更新時で可）。追記時は第6回に `updatedDate` を入れるほどの変更ではない。
2. 公開後、Search Consoleで「インデックス登録をリクエスト」。
3. （SEO面）H2「読者の方へ——画像を載せる前の確認手順3つ」に「画像生成AI」「商用」の語を入れる案は前回から継続（任意）。

## 対象外
モデルのライセンス内容・規約の事実関係は、ミナト／アオイの照合に依存（私は書式・機械的チェックのみ）。外部サイトへのアクセスは行っていない。
