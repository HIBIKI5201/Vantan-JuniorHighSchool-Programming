# AGENTS.md

バンタン中等部のプログラミング授業(Scratch)資料を公開するAstro製の静的サイト。
元々はNotionで管理していた資料を、この静的サイトに移行している途中。

講師向けの入口(セットアップ・書き方の流れ)は **[README.md](README.md)** にある。
このファイルは開発者・AIエージェント向け。

## このリポジトリで作業する前に

- 授業資料(Markdown)の書き方のルールは **[docs/content-notation.md](docs/content-notation.md)** に
  まとまっている。レッスンのfrontmatter・画像パス・`<aside>`コールアウトの書き方は
  必ずそれに従うこと。
- 本文の言い回し(トーン)は **[docs/writing-voice.md](docs/writing-voice.md)** に、
  既存資料を数えて抜き出してある。新しく書いた文章はこれと突き合わせること。
- Claude Code / Antigravity (Gemini) で書く場合は `.claude/skills/` のスキルを使う
  (Antigravity からは `.agents/skills.json` 経由で自動読み込みされ、ツール読み替えルールは `.agents/rules/claude-skills-compat.md` にある)。
  授業回は `vjp-lesson-writer`、用語ページは `vjp-wiki-term-writer`、
  FireShotに増えるスクショを待ち受けて資料に取り込み続ける時は `vjp-shot-watch`、
  ユーザーから明示的にブラウザ操作でのScratch作成・撮影を頼まれた時は `vjp-browser-shot`。
  mainにPRしてマージする(公開する)時は `vjp-deploy`。
- Notionから新しいコースを取り込む/更新する時は **[scripts/migrate-from-notion.mjs](scripts/migrate-from-notion.mjs)**
  を使う(使い方はスクリプト冒頭のコメントと `docs/content-notation.md` の最後を参照)。

## 開発コマンド

```bash
npm install
npm run write     # 授業資料エディタを開く            :4321
npm run dev       # 書きながら確認(制作中の回も出る)  :4321
npm run release   # 生徒が見る画面を確認(制作中は出ない)  :4322
npm run check     # 記法・用語リンク・スクショの検査
npm run q         # 授業資料の索引(SQLite)を検索。引数なしで用意してある検索の一覧
npm run new-lesson -- <courseSlug> <回数> "<タイトル>"   # 回の雛形を作る
npm run shots -- <courseSlug> <回数>                    # 撮ったスクショを命名規則に並べ替える
npm run mark -- <画像> <x,y,w,h>                        # コード画面のスクショに赤枠を付ける
npm run build     # ./dist に静的ビルド
```

Windowsでは `write.bat` / `dev.bat` / `release.bat` をダブルクリックしても同じことができる。

`main` にpushすると `.github/workflows/deploy.yaml` が自動でビルドし、GitHub Pages
(`https://hibiki5201.github.io/Vantan-JuniorHighSchool-Programming/`) に公開される。

## 授業資料エディタ (`npm run write`)

講師が複数人になったため、Markdownの記法を覚えなくても資料を書けるブロックエディタを
`http://localhost:4321/Vantan-JuniorHighSchool-Programming/editor/` に置いてある。

- `editor/` … 画面側。`md-blocks.js` がMarkdown ⇄ ブロックの変換、`editor.js` が表示と操作。
- `scripts/editor-server.mjs` … 読み書きのAPI。Viteのミドルウェアとして差し込んでいるので、
  **devサーバーの時しか動かず、`npm run build` の成果物には入らない**。
- `src/middleware.ts` … エディタのHTMLだけはAstro側のミドルウェアで返している。
  Astroがdevサーバーで「HTMLを求めるリクエスト」を先に処理してしまい、
  Viteミドルウェアまで届かずAstroの404になるため。
  この都合で、エディタのURLは **base込み**(`/Vantan-JuniorHighSchool-Programming/editor/`)
  でないと開けない。

元に戻す(Ctrl+Z)は、本文とfrontmatterの状態をまるごとJSONにしたスナップショット方式。
contenteditableの標準undoはブロックを描き直した時点で効かなくなり、
「ブロックを消した」「種類を変えた」は最初から対象外なので、自前で持っている。
表示のためだけの値(スクショの実体があるかの`exists`)をスナップショットに混ぜると、
画像の読み込み完了が「変更」と判定されてredoの履歴が消えるので、除外している。

エディタで一番大事なのは **開いて保存しただけで内容が変わらないこと**。
`md-blocks.js` は、docs/content-notation.md に載っている記法だけをブロックとして扱い、
それ以外(表・生HTML・入れ子リストなど)は `raw` ブロックとして行をそのまま持ち回す。
記法を足す時は、既存の全レッスンを「読み込んで書き出す」テストで
差分が出ないことを必ず確認すること(空行の詰め方や用語リンクの表記まで元のまま戻す作りになっている)。

## 授業資料の索引 (`npm run q`)

**Markdownが元データ(製本)で、SQLiteはそこから作る検索用の索引。** 書き込みは必ずMarkdownに対して行い、
索引には書き込まない(書いてもMarkdownには戻らない)。

- `scripts/build-index.mjs` … Markdownを読んで `.index/lessons.db` を作り直す(`npm run index`)。
  テーブル定義はファイル内の `SCHEMA`。`.index/` は `.gitignore` 済み。
- `scripts/query-lessons.mjs` … `npm run q -- <検索の名前> [引数]` か `npm run q -- "SELECT ..."`。
  実行のたびに索引を作り直すので、常に最新のMarkdownが対象になる。よく使う検索は `QUERIES` に足す。
- Node標準の `node:sqlite` を使っているので追加の依存はない(Node 22.13以上)。

「クローンを初めて教えた回は?」「スクショ待ちの枠は?」のような、回を跨いだ質問はまずこれで調べる。

## 技術構成

- Astro (Content Collections: `src/content/courses/`, `src/content/lessons/`)
- レッスン本文中の画像パスは `astro.config.mjs` のremarkプラグインがビルド時にbase pathを
  自動付与する。手書きのMarkdownでは `/lessons/...` のようにbaseなしのルート相対パスで書く。
- `<aside>💡 ...</aside>` はNotionのコールアウト記法をそのまま使い、`src/layouts/Layout.astro`
  のグローバルCSSで見た目を付けている(専用コンポーネント化はしていない)。

## 現状のコンテンツの状態

全9コースを移行済み: 体験授業 / 金曜ゲーム(2026 1~3月, 4~6月, 7~9月) / 火曜ゲーム(2026 1~3月) /
水曜日ゲーム(2026 7~9月) / シューティングゲーム(2025 10~12月) / ブロック崩しゲーム(2025 10~12月) /
Scratch wiki(用語集)。

水曜日ゲーム(2026 7~9月)は現在進行中のコースのため、レッスンは届いている分(#1, #2)のみ。
今後の回が増えたら `_notion-source/` を更新して `scripts/migrate-from-notion.mjs` を再実行する。

**注意:** `_notion-source/` 以下のフォルダ名は要確認。Notionのフォルダ階層が
エクスポートごとに微妙に変わることがある(例: `プライベート、シェア/バンタン中等部/...` の場合と
`プライベート、シェア/バンタン/バンタン中等部/...` の場合がある)。パスを決め打ちで確認して
「中身がない」と判断する前に、`Glob` などワイルドカードを使って実際の階層を確認すること。

`_notion-source/` はNotionエクスポートの生データの一時保管場所(`.gitignore`済み、コミットしない)。
