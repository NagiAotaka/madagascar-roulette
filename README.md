# 🌍 Madagascar Roulette

高速回転する 3D 地球儀をクリックして**マダガスカル**を狙うブラウザゲーム。

🔗 **プレイ**: https://nagiaotaka.github.io/madagascar-roulette/

## 遊び方

1. ページを開くと地球儀が自動でランダム回転を始める
2. 地球儀をクリック → どこをクリックしたか判定
3. マダガスカルに命中 → スコア +1、外れ → 中心からの距離（度）を表示
4. 1.2 秒後に自動で次のラウンドへ
5. **練習モード**: 「マダガスカルをハイライト」チェックで当たり判定エリアを表示
6. ホイール / ピンチでズーム可能

## 技術スタック

| 要素 | 内容 |
|------|------|
| 3D レンダリング | Three.js 0.160（CDN・ビルドなし） |
| 国境線データ | Natural Earth 110m TopoJSON（world-atlas 2） |
| ホスティング | GitHub Pages（GitHub Actions 自動デプロイ） |
| 商用化 | Google AdSense 対応済み（`ads.txt` 配置済み） |

## ローカル開発

```sh
# 簡易サーバで起動（ESM importmap のため必要）
python3 -m http.server 8080
# → http://localhost:8080
```

`index.html` を直接ブラウザで開くと importmap が動作しないため必ずサーバ経由で確認すること。

## デプロイ

`main` へ push すると `.github/workflows/deploy.yml` が自動で GitHub Pages へデプロイ。

**初回セットアップ（一度だけ）:**
1. リポジトリの **Settings → Pages**
2. **Source** を **GitHub Actions** に変更して保存

## AdSense 対応（将来）

1. サイトが安定公開後、Google AdSense に申請
2. 承認後:
   - `ads.txt` を AdSense 発行のコードで書き換え
   - `<head>` に AdSense スクリプトを追加
3. 独自ドメイン化: `CNAME` ファイル追加 + DNS 設定

---

技術的な詳細・開発ガイドは [CLAUDE.md](./CLAUDE.md) を参照。
