# Vue 3 + GitHub Actions + GitHub Pages CI/CD ガイド

## 全体の流れ

```
ローカルで編集
  ↓
git push (main ブランチ)
  ↓
GitHub Actions が自動起動
  ↓
① build ジョブ: npm run build → dist/ フォルダを生成
② deploy ジョブ: dist/ の中身を GitHub Pages に公開
  ↓
https://<ユーザー名>.github.io/<リポジトリ名>/ でアクセス可能
```

---

## 必要なファイル構成

```
プロジェクトルート/
├── .github/
│   └── workflows/
│       └── deploy.yml   ← GitHub Actions の設定
├── src/
├── vite.config.js        ← base パスの設定が必要
└── package.json
```

---

## 設定ファイルの解説

### 1. vite.config.js

```js
export default defineConfig({
  plugins: [vue()],
  base: '/vue-cicd/',  // リポジトリ名に合わせる
})
```

**なぜ必要か**
GitHub Pages はリポジトリ名のサブパスでホストされる（例: `/vue-cicd/`）。
`base` を設定しないと CSS や画像などのパスが `/assets/...` になってしまい、
実際のパス `/vue-cicd/assets/...` と一致せず表示が崩れる。

---

### 2. .github/workflows/deploy.yml

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [main]      # main への push で自動実行
```

#### permissions（権限設定）

```yaml
permissions:
  contents: read   # コードを読む
  pages: write     # GitHub Pages に書き込む
  id-token: write  # OIDC トークン（セキュアな認証に必要）
```

GitHub Pages へのデプロイには `pages: write` と `id-token: write` が必須。

#### concurrency（同時実行の制御）

```yaml
concurrency:
  group: pages
  cancel-in-progress: true
```

連続して push したとき、前のデプロイを自動でキャンセルして最新だけ実行する。

#### build ジョブ

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4         # コードをチェックアウト

      - uses: actions/setup-node@v4       # Node.js のセットアップ
        with:
          node-version: 20
          cache: npm                      # node_modules をキャッシュして高速化

      - run: npm ci                       # package-lock.json に従って厳密にインストール
      - run: npm run build                # Vite でビルド → dist/ が生成される

      - uses: actions/upload-pages-artifact@v3
        with:
          path: dist                      # dist/ フォルダをアーティファクトとして保存
```

`npm install` ではなく `npm ci` を使う理由:
CI 環境では `package-lock.json` を厳密に再現するために `npm ci` が推奨。

#### deploy ジョブ

```yaml
  deploy:
    needs: build           # build ジョブが成功してから実行
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}   # デプロイ先URLをActions画面に表示
    steps:
      - uses: actions/deploy-pages@v4
        id: deployment
```

`needs: build` により build → deploy の順序が保証される。

---

## GitHub 側の設定

リポジトリの **Settings > Pages > Source** を `GitHub Actions` に変更する。

デフォルトの `Deploy from a branch` のままだと Actions からのデプロイ権限が与えられずエラーになる。

---

## デプロイの確認方法

GitHub リポジトリの **Actions タブ**で実行状況をリアルタイムで確認できる。

| ステータス | 意味 |
|---|---|
| `in_progress` | 実行中 |
| `success` | 成功・デプロイ完了 |
| `failure` | エラーあり（ログで原因を確認） |

---

## 新しいリポジトリに適用する手順

1. `vite.config.js` の `base` をリポジトリ名に変更する
2. `.github/workflows/deploy.yml` をコピーする
3. GitHub リポジトリを作成して push する
4. Settings > Pages > Source を `GitHub Actions` に変更する
5. Actions タブで `success` になれば完了
