# Madagascar Roulette

ぐるぐる高速回転する 3D 地球儀をクリックして、マダガスカルを狙うブラウザゲーム。

- フレームワーク不要・素のHTML+ESM (Three.js を CDN から)
- ホスティング: GitHub Pages (GitHub Actions で自動デプロイ)
- 商用化想定: Google AdSense (`ads.txt` プレースホルダ済み)

## ローカル確認

`index.html` を直接ブラウザで開いても動きますが、ESM の都合で簡易サーバ経由を推奨。

```sh
python3 -m http.server 8080
# → http://localhost:8080
```

## デプロイ

`main` への push で `.github/workflows/deploy.yml` が走り、GitHub Pages へ公開されます。

初回セットアップ (リポジトリ管理者が一度だけ実施):

1. GitHub リポジトリの **Settings → Pages**
2. **Source** を **GitHub Actions** に変更
3. その後、`main` ブランチへ push すれば自動デプロイ

公開URL: `https://<owner>.github.io/madagascar-roulette/`

## ブランチ運用

- 開発: `claude/globe-click-game-*`
- 本番: `main` (ここに merge されると自動デプロイ)

## AdSense (将来)

1. サイトが安定公開されたら AdSense に申請
2. 承認後、ヘッダに AdSense スクリプトを追加 / `ads.txt` を発行された行に書き換え
3. 独自ドメイン化する場合は、`CNAME` ファイルを追加 + DNS で `<owner>.github.io` を CNAME 設定
