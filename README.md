# Vue CI/CD サンプル

Vue 3 + Vite で作成したフロントエンドアプリに、GitHub Actions による CI/CD パイプラインを構成したサンプルプロジェクトです。

## 公開 URL

https://ffqwe.github.io/vue-cicd/

## 技術スタック

| カテゴリ | 採用技術 |
|---|---|
| フレームワーク | Vue 3 (`<script setup>` SFC) |
| ビルドツール | Vite 8 |
| CI/CD | GitHub Actions |
| ホスティング | GitHub Pages |

## ディレクトリ構成

```
.
├── .github/
│   └── workflows/
│       └── deploy.yml      # GitHub Actions ワークフロー
├── src/
│   ├── assets/             # 画像・SVG
│   ├── components/
│   │   └── HelloWorld.vue  # メインコンポーネント
│   ├── App.vue
│   ├── main.js
│   └── style.css
├── public/                 # 静的ファイル
├── package.json
└── vite.config.js
```

## CI/CD フロー

```
git push (main ブランチ)
  └─► GitHub Actions
        ├─ npm ci
        ├─ npm run build  → dist/
        └─ GitHub Pages へデプロイ
```

`main` ブランチへの push を契機に自動でビルド・デプロイが走ります。

## ローカル開発

```bash
npm install
npm run dev      # 開発サーバー起動 (http://localhost:5173)
npm run build    # 本番ビルド → dist/
npm run preview  # ビルド結果をローカルでプレビュー
```

## 動作確認環境

- Node.js 20
- npm 10
