# Astroブログ設計仕様

**作成日:** 2026-05-02  
**ステータス:** 承認済み・稼働中  
**最終更新:** 2026-12-11（定期の鮮度チェック。ホームのヒーロー・カード・検索・編集方針ページ・転送の仕組み・レスポンシブなどを現状に合わせて修正。前回の総点検は 2026-08-20）

---

## 概要

Astroを使った個人ブログサイト。ポートフォリオ要素（About）とブログを組み合わせ、カラフル・フレンドリーなデザインで日本語コンテンツを発信する。GitHub Pagesで静的ホスティング。

---

## アーキテクチャ

### 技術スタック
- **フレームワーク:** Astro 4系（静的出力 `output: 'static'`）
- **スタイリング:** カスタムCSS + CSS変数（Tailwind・UIフレームワークなし）
- **コンテンツ管理:** Astro Content Collections + Markdownファイル
- **デプロイ:** GitHub Pages（GitHub Actionsで自動デプロイ）

### プロジェクト構成

```
src/
  content/
    config.ts          ← Content Collectionsのスキーマ定義
    blog/
      *.md             ← 記事ファイル（frontmatter付きMarkdown）
  pages/
    index.astro        ← ホームページ
    about.astro        ← Aboutページ
    contact.astro      ← Contactページ
    privacy.astro      ← プライバシーポリシー（後から追加）
    editorial-policy.astro ← 編集方針（2026-10追加）
    blog/
      index.astro      ← ブログ一覧
      [slug].astro     ← 記事詳細（動的ルート）
  layouts/
    BaseLayout.astro   ← 共通HTML/head（OGP・JSON-LD・アクセス解析・AdSense）/ナビ/フッター
    BlogLayout.astro   ← 記事ページ用（アイキャッチ／連載ナビ／筆者情報／メルマガ誘導／前後記事ナビ）
  components/
    Header.astro       ← ナビゲーションバー＋サイト内検索
    Footer.astro       ← フッター（SNS・メルマガ・案内ページへのリンク）
    PostCard.astro     ← 記事一覧用カードコンポーネント（カテゴリ配色もここに集約）。heroImageがあればカード上部に軽量サムネイル（/images/hero-thumb/、幅480px）を表示し、無ければ従来の絵文字バナーにフォールバック（2026-09追加）
    NewsletterCTA.astro ← メルマガ登録の誘導（BlogLayoutに組込・後から追加）
  styles/
    global.css         ← CSS変数・リセット・共通スタイル
  env.d.ts             ← Astroの型定義の読み込み
public/
  images/hero/         ← 記事アイキャッチ（heroImage の実体。記事詳細ページ用）
  images/hero-thumb/   ← カード表示用の軽量サムネイル（幅480px・同名ファイル。PostCard.astroが参照。2026-09追加）
  images/              ← その他の静的画像（トップのバナー title/・記事内の挿絵 blog/ nisa/・運営者アバター naoki-avatar.png）
  CNAME                ← 独自ドメイン設定（GitHub Pages）
  favicon.svg
  ads.txt              ← AdSense用
  robots.txt           ← クロール許可とsitemapの場所
  googlec5bb25e061e9f597.html ← Googleのサイト所有権確認用ファイル
astro.config.mjs
package.json
.github/workflows/deploy.yml ← 自動デプロイ
```

### データフロー

1. `src/content/blog/*.md` に記事を追加
2. `getCollection('blog')` でfrontmatterと本文を型安全に取得
3. ビルド時に全ページを静的HTMLとして出力
4. `main` へのpushでGitHub Actionsがビルド→GitHub Pagesに配信

---

## ページ仕様

### 全ページ共通（`BaseLayout` / `Header` / `Footer`）
- **ヘッダー:** サイト名「Naoki」・About / Blog / Contact へのリンク・検索ボタン。画面上部に固定表示
- **サイト内検索:** 検索ボタンで入力欄を重ねて表示し、記事のタイトル・概要・カテゴリから絞り込む（本文は対象外）。記事データはビルド時にHTMLへ埋め込み、JavaScriptで動かす（サーバー不要）
- **フッター:** GitHub・X・メルマガ・About・お問い合わせ・編集方針・プライバシーポリシーへのリンク
- **`<head>`:** canonical、OGP・X用カード（記事は `heroImage`、画像指定のないページはトップのバナー画像）、Google アナリティクス、AdSense の読み込み

### ホーム（`/`）
- **ヒーローセクション:** 横幅いっぱいのバナー画像（紹介文1行を重ねて表示）と、その下に中央寄せのCTAボタン「記事を読む →」（`/blog/` へ）
- **最新記事セクション:** `PostCard` コンポーネントを2列グリッドで最新2件表示（2026-08時点。当初は4件だったが、下のカテゴリタブと合わせて総露出を増やす形に変更）
- **カテゴリタブ（2026-08追加）:** 「すべて／お金／セキュリティ／AI・開発」の4タブ。JavaScriptを使わず、隠しラジオボタン＋CSSだけで切り替える（全タブ分の記事カードをビルド時にHTML出力済みなので検索エンジンからも見える）。各タブの記事は新しい順に最大6件、`PostCard` の2列グリッドで表示。「AI・開発」はタブ表示名のみで、記事の`category`データは既存の「開発」のまま変更していない
- タブの下に「すべての記事を見る →」リンク（`/blog/` へ）
- **「このブログについて」（2026-08追加）:** フッター手前の最下部に運営者のアバター・簡単な紹介・About へのリンクを表示（誰が書いているサイトかをトップでも示す信頼性対策）。狭い画面では縦積みに切り替わる

### About（`/about/`）
- 1カラムレイアウトで、プロフィール（アバター・経歴）／「自分でやってみた」実体験／お金まわりの学び（資格・分野のタグ）／ブログの方針（AIとの分担を含む）／運営者情報／リンクを縦に並べる

### ブログ一覧（`/blog/`）
- `PostCard` を2列グリッドで全記事を新しい順に表示（絞り込み・ページ送りなし）
- カードはアイキャッチのサムネイル（`heroImage` が無い記事は絵文字バナー）・カテゴリバッジ・タイトル・概要・公開日で構成

### 記事詳細（`/blog/[slug]/`）
- `BlogLayout` を使用。上から順に、アイキャッチ → カテゴリ・日付 → 連載ラベル → タイトル → 本文 → 連載の全話リスト → 筆者情報ボックス → メルマガ誘導 → 前後記事ナビ
- `heroImage` があればページの一番上にアイキャッチ画像を表示
- メタ行にカテゴリ・公開日を表示。`updatedDate` がある記事だけ「更新日 YYYY年M月D日」も表示（2026-10追加）
- 本文（連載記事は全話リスト）の下に**筆者情報ボックス**（アバター画像・名前・簡単な紹介・記事の作り方の一文・「プロフィールを見る」「編集方針を見る（`/editorial-policy/`）」リンク）を全記事に自動表示（E-E-A-T対策）
- `<head>` に `article:published_time`（＋`updatedDate` があれば `article:modified_time`）と、JSON-LD（schema.org `BlogPosting`。author/publisher は Person「Naoki」）を出力（`BaseLayout` の `type="article"` のときだけ。JSON-LD と `article:modified_time` は2026-10追加）
- Markdownを本文としてレンダリング。Markdownから作られた要素にはAstroの範囲限定スタイルの目印が付かないため、本文用のスタイルは `BlogLayout.astro` の `.post-content :global(要素名)` で当てる（2026-12-11修正）。余白は h4＝上24・下8px、引用＝上下28・左24px、区切り線＝上下40px。本文中のリンクだけ基調色（`--color-dev`）に黒を2割混ぜた色＋下線
- 筆者情報ボックスの下に `NewsletterCTA`（Substackの購読ページへ誘導。埋め込みフォームは使わない）
- `series` があればタイトルの上に「📖 連載〈連載名〉第N回」ラベル、本文の下に同じ連載の**全話リストを自動生成**（`episode` 昇順・現在の記事に「▶ この記事」表示。話が増えても手作業不要）
- ページ下部に前後記事へのナビゲーション（全記事を公開日順に並べた前＝古い記事／次＝新しい記事）

### Contact（`/contact/`）
- SNSリンク（GitHub・X）＋メールリンクをカード形式で表示
- その下にメルマガ（Substack）の案内と購読ページへのリンク
- フォームなし（静的サイトのため）

### 編集方針（`/editorial-policy/`）（2026-10追加）
- AIの役割と限界・体験談の扱い・数字の裏取り・公開の判断・誤りの訂正などを説明する文章ページ。体制やルールを変えたらこのページも直す

### プライバシーポリシー（`/privacy/`）
- Cookie・アクセス解析・広告／アフィリエイト・メルマガ・免責などを説明する文章ページ

---

## コンテンツスキーマ

記事frontmatterの定義（`src/content/config.ts`）：

```ts
{
  title: string        // 記事タイトル
  pubDate: Date        // 公開日
  updatedDate?: Date   // 更新日（任意）。内容を更新したときだけ入れる。記事ページの表示・modified_time・JSON-LDの dateModified に使う
  category: string     // カテゴリ（使用中は「お金」「セキュリティ」「開発」。「日常」「デザイン」は配色の登録のみで記事0本）
  description: string  // 記事概要（一覧カード・検索結果・metaタグに使う）
  emoji: string        // heroImage が無い記事のカードバナーと、検索結果に使う絵文字（必須）
  heroImage?: string   // アイキャッチ画像のパス（任意）。例 "/images/hero/<slug>.jpg"。実体は public/images/hero/、カード用の縮小版を public/images/hero-thumb/ に同名で置く。OGP画像にも使う
  series?: string      // 連載名（任意）。例 "AI編集部の成長記録"。設定時のみ連載ラベル＋全話リストを表示
  episode?: number     // 連載の何話目か（任意）。全話リストはこの昇順で並ぶ
}
```

> 実装は `src/content/config.ts`。`heroImage` / `series` / `episode` / `updatedDate` は運用開始後に追加した任意項目（未設定の既存記事はこれまで通り表示される）。

---

## スタイル設計

### カラーパレット

- **ヒーロー共通グラデーション**は `global.css` の CSS変数 `--gradient-hero` で定義（サイト名・各ページの見出し・ボタン等で使用）。
- **カテゴリ別の配色**は `src/components/PostCard.astro` の `categoryStyles` オブジェクトに集約（当初は global.css の CSS変数だったが、カテゴリ追加のたびに触るのが1か所で済むよう移行）。新カテゴリを追加するときはここに1行足す。未登録カテゴリは水色→ピンクの淡いグラデーションにフォールバック。トップのカテゴリタブにも出すなら `src/pages/index.astro` の `tabs` とタブ用CSSにも足す。

```ts
// PostCard.astro の categoryStyles（抜粋）
'お金':        { gradient: '…#f7971e→#ffd200', color: '#f7971e' },
'セキュリティ': { gradient: '…#11998e→#38ef7d', color: '#11998e' },
'開発' / '日常' / 'デザイン': …（初期からの3カテゴリ）
```

```css
/* global.css に残す共通変数（抜粋。ほかに文字色・背景・枠線・角丸・影・最大幅800px） */
--gradient-hero: linear-gradient(135deg, #667eea, #f093fb);  /* ヒーロー共通 */
--color-dev: #667eea;                                         /* 連載リストの「▶ この記事」の色 */
```

### レスポンシブ
- モバイル（〜640px）: カード1列、トップの「このブログについて」は縦積み
- タブレット以上（641px〜）: カード2列
- 520px以下: ヘッダーの検索ボタンはアイコンのみ／480px以下: メルマガ誘導のボタンを横幅いっぱいに
- ヒーローは画面幅によらず縦並び（バナー画像の下にボタン）

---

## デプロイ設定

### `astro.config.mjs`（現状：独自ドメインで運用中）
```js
export default defineConfig({
  output: 'static',
  site: 'https://naoki-blog.com',   // 独自ドメイン（public/CNAME とセット）
  trailingSlash: 'always',          // 全URL末尾スラッシュ必須。内部リンクは /blog/xxx/ で書く
  integrations: [sitemap()],        // @astrojs/sitemap で sitemap を自動生成
  redirects: { … },                 // 統廃合で非公開にした旧記事URL→現行記事など へ転送（2026-12-11時点で12件）
})
```

- **`base` は未設定**（独自ドメインなのでサブパス不要。開発サーバーも `/` で開く）。当初計画の `github.io` + `base:/<repo>` から移行済み。
- **redirects**：静的サイトなので、サーバーの301ではなく「すぐ転送する小さなHTML」（meta refresh）がビルド時に作られる。Astroはこの転送用HTMLに自動で `noindex` を付け、sitemapには載らない。Search Consoleの「noindexで除外」が転送件数ぶん増えるのは正常。

### GitHub Actions（`.github/workflows/deploy.yml`）
- トリガー: `main` ブランチへのpush（GitHub画面からの手動実行も可）
- ステップ: checkout → Node.js 20 セットアップ → `npm ci` → `npm run build` → GitHub Pagesにデプロイ

---

## 非対応事項（スコープ外・現在も未実装）

- コメント機能
- ダークモード
- タグ、ブログ一覧でのカテゴリ絞り込み（トップのカテゴリタブのみ実装済み）
- お問い合わせフォーム（サーバー不要のため）
- 多言語対応（日本語のみ）

## 運用開始後に追加した機能（初期スコープ外だったが実装済み）

- サイト内検索（`Header.astro`。2026-05）
- アクセス解析（Google アナリティクス）・AdSense・OGP（`BaseLayout.astro`）
- アイキャッチ画像（`heroImage`）とカード用サムネイル（`hero-thumb/`。2026-09）
- トップのカテゴリタブ・「このブログについて」（2026-08）
- 筆者情報ボックス（`BlogLayout.astro`）
- 連載機能（`series` / `episode` と全話ナビ）
- メルマガ登録CTA（`NewsletterCTA`）
- sitemap 自動生成（`@astrojs/sitemap`）
- 旧記事の転送（`redirects`。仕組みは「デプロイ設定」を参照）
- プライバシーポリシーページ（`privacy.astro`）
- 更新日（`updatedDate`）と記事の構造化データ（JSON-LD `BlogPosting`）（2026-10）
- 編集方針ページ（`editorial-policy.astro`）と、フッターの About・お問い合わせ・編集方針へのリンク（2026-10）
- カテゴリ「お金」「セキュリティ」の追加
