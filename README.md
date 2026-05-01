# my-init06

静的 HTML + SCSS を使ったフロントエンド開発のスターターテンプレートです。
Prettier・Stylelint・ESLint によるコード品質管理と、npm scripts による SCSS コンパイル環境を備えています。

## 使用技術

| ツール | 用途 |
|---|---|
| Sass | SCSS → CSS コンパイル |
| PostCSS / autoprefixer | ベンダープレフィックス自動付与 |
| jQuery 3.7.1 | フロントエンド JS（CDN） |
| Prettier | コードフォーマッター |
| Stylelint | CSS / SCSS リンター（SMACSS 順序） |
| ESLint | JavaScript リンター |

## 必要環境

- Node.js 18 以上
- VS Code（推奨拡張機能: Prettier, Stylelint, ESLint）

## セットアップ

```bash
npm install
```

## npm scripts

### SCSS コンパイル

| スクリプト | 内容 |
|---|---|
| `npm run sass` | 1回コンパイル・展開形式・ソースマップなし・autoprefixer適用 |
| `npm run sass:dev` | 監視・展開形式・ソースマップあり（autoprefixer未適用） |
| `npm run sass:map` | 1回コンパイル・展開形式・ソースマップあり・autoprefixer適用 |
| `npm run sass:build` | 1回コンパイル・展開形式・ソースマップなし・autoprefixer適用 |
| `npm run sass:prod` | 1回コンパイル・minify・ソースマップなし・autoprefixer適用 |

### リント・フォーマット

| スクリプト | 内容 |
|---|---|
| `npm run lint` | ESLint チェック |
| `npm run lint:fix` | ESLint 自動修正 |
| `npm run lint:css` | Stylelint チェック |
| `npm run lint:css:fix` | Stylelint 自動修正 |
| `npm run format` | Prettier 書き込み（JS/CSS/SCSS/HTML/JSON） |
| `npm run format:check` | Prettier チェックのみ |

## ディレクトリ構成

```
my-init06/
├── index.html                 # エントリーポイント
├── development/
│   ├── css/
│   │   ├── style.scss         # スタイルシート（編集用）
│   │   └── style.css          # コンパイル済み CSS（自動生成・編集禁止）
│   ├── js/
│   │   └── common.js          # JavaScript（編集用）
│   └── img/
├── .prettierrc                # Prettier 設定
├── stylelint.config.js        # Stylelint 設定
├── eslint.config.js           # ESLint 設定
├── postcss.config.js          # PostCSS 設定（autoprefixer）
└── package.json
```

> `development/css/style.css` は Sass + PostCSS が自動生成するため直接編集しない。

## 開発フロー

1. `npm run sass:dev` を実行すると `style.scss` の変更が `style.css` に自動反映されます（監視モード）。
2. 本番向けには `npm run sass:prod`、ソースマップ付きには `npm run sass:map` を使用します。
3. ファイル保存時に Prettier によるフォーマットと Stylelint / ESLint による自動修正が実行されます。

## コーディング規約

詳細は [.github/copilot-instructions.md](.github/copilot-instructions.md) を参照してください。
