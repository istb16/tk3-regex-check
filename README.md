# tk3-regex-check

正規表現をリアルタイムで検証・可視化するWebアプリです。

## 機能

- 正規表現のパース・エラー表示
- テキストに対するマッチ結果のハイライト表示
- 構文ツリーのダイアグラム表示
- マッチ詳細テーブル（名前付きキャプチャグループ対応）
- プリセット一覧からサンプルをロード
- 日本語 / 英語 切替 (i18n)
- ダークモード（端末の設定に合わせて配色を切り替え）
- スマホ対応（幅 768px 未満では、テスト文字列 → マッチの表 → ダイアグラム／プリセットの順に縦に並べ、フラグは正規表現の下の段に置く）

## 配色

色は `src/tk-base.css`（tk3 apps の共通の土台。手を加えない）の `--tk-*` と、`src/app.css` にある構文の色 `--rx-*` から取る。どちらもライトとダークの値を持ち、`src/app.css` で Tailwind の色名（`bg-surface`・`text-muted`・`text-rx-blue` など）に結び付けている。コンポーネントには色の値（16 進数や `slate-500` などの Tailwind の色）を直に書かない。入力欄の枠は `border-line-strong`（地との差 3:1 以上）、区切り線やパネルの枠は `border-line` にする。

## 技術スタック

| カテゴリ | ライブラリ / バージョン |
|---|---|
| UI フレームワーク | Svelte 5 |
| ビルドツール | Vite 8 |
| スタイリング | Tailwind CSS 4 |
| 言語 | TypeScript 7 |
| バックエンド | Firebase 12 |

## セットアップ

```bash
npm install
```

## 開発

```bash
npm run dev
```

## ビルド

```bash
npm run build
```

ビルド結果は `dist/` に出力されます。

## 型チェック

```bash
npm run check
```

### TypeScript 7 での型チェック

TypeScript は 7 系（ネイティブ版の tsc）を使う。`svelte-check`（4.8.0 から）は TypeScript 7.1 以降を試験的に扱い、Svelte ファイルは `tsconfig.app.json` の `contentMappers` に書いた `@sveltejs/ts-content-mapper` を通して型チェックする。この指定を外すと、TypeScript 7 では Svelte ファイルが型チェックされない。

## ビルド成果物のプレビュー

```bash
npm run preview
```
