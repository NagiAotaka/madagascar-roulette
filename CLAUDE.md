# CLAUDE.md — Madagascar Roulette

## プロジェクト概要

高速回転する Three.js 3D 地球儀をクリックしてマダガスカルを狙うブラウザゲーム。  
**ビルドステップなし・バンドラなし**の単一 HTML ファイル構成。依存ライブラリはすべて CDN importmap 経由。

## ファイル構成

```
index.html              — ゲーム本体（HTML + CSS + JS 全部入り）
ads.txt                 — Google AdSense 用プレースホルダ
README.md               — ユーザー / 運用向けドキュメント
CLAUDE.md               — このファイル（Claude Code セッション用コンテキスト）
.github/
  workflows/
    deploy.yml          — main への push → GitHub Pages 自動デプロイ
```

## 開発ワークフロー

**main へ直接プッシュ**する。GitHub Actions が自動デプロイ。PR 不要。

```sh
git add <files>
git commit -m "..."
git push origin main
```

ローカル確認: `python3 -m http.server 8080` → http://localhost:8080  
（ESM import map を使うため、ファイル直接開き不可）

## index.html 主要コード位置

| 内容 | 目印 |
|------|------|
| マダガスカル当たり判定ボックス | `const MADAGASCAR` |
| 国境線非同期ローダー | `loadCountryBorders()` |
| ゲーム状態オブジェクト | `const game = { state, pauseEnd, axis, ... }` |
| 回転軸の指数補間 | `animate()` 内 `game.axis.lerp(...)` |
| クリックハンドラ | `handleClick(e)` |
| レイキャスト | `raycaster.intersectObject(globe, false)` |

## 座標系

`latLngToVec3(latDeg, lngDeg, r)` で地理座標 → Three.js ローカル座標に変換。  
`earth_atmos_2048.jpg` の正距円筒図法 UV に合わせた実装。  
`vec3ToLatLng(v)` で逆変換（クリック判定に使用）。

## 重要な制約・注意事項

1. **`raycaster.intersectObject(globe, false)` の `false` は必須**  
   省略（default `true`）にすると Three.js の Line raycast threshold=1 が原因で  
   クリック位置が国境線に吸い付くバグが再発する。

2. **国境線は非同期ロード** — 初回レンダリング後に追加される。  
   CDN 失敗時は `console.warn` のみでゲーム動作継続（graceful degrade）。

3. **回転には `rotateOnWorldAxis` を使用** — `rotation.y += ...` ではなく  
   ワールド軸で回転させることで多軸回転がクォータニオン表現で正しく動く。

## ゲームロジック

```
状態遷移: 'spin' → [クリック] → 'paused' (1200ms) → 'spin'

spin:
  - 回転速度: 3.5 rad/sec × dt（フレームレート非依存）
  - 回転軸: ターゲット軸へ指数補間 (AXIS_LERP_RATE=0.4/sec)
  - ターゲット軸: 3〜6 秒ごとにランダム更新 (Y 軸バイアス +0.4)

paused:
  - globe 停止・マーカー表示・結果テキスト表示
  - 1200ms 経過後 → spin (マーカー非表示)
```

## 当たり判定エリア

現在は Madagascar のみ、単純な矩形バウンディングボックス:

```js
const MADAGASCAR = { latMin: -27, latMax: -11, lngMin: 42.5, lngMax: 52.5 };
```

**他国追加時の推奨方針:**
- 小国（コモロなど）を先にチェック、後にマダガスカルでキャッチ（優先度リスト）
- または TopoJSON ポリゴン判定（国境線データを流用）
- 追加のたびにこのファイルのエリア定義も更新すること

## CDN 依存関係

| ライブラリ | CDN | 用途 |
|-----------|-----|------|
| Three.js 0.160 | unpkg.com | 3D レンダリング |
| OrbitControls | unpkg.com/three/addons | ズームのみ（rotate/pan 無効） |
| topojson-client 3 | esm.sh（dynamic import） | TopoJSON デコード |
| world-atlas 2 | jsdelivr.net | countries-110m.json 国境線データ |
| Earth texture | threejs.org | earth_atmos_2048.jpg |

## AdSense 対応メモ

- `ads.txt`: AdSense 承認後に `google.com, pub-XXXXXXXX, DIRECT, f08c47fec0942fa0` へ書き換え
- `<head>` に AdSense 非同期スクリプトを追加
- 広告ユニット配置候補: `#ui` 下部 or canvas 下部バナー
- 独自ドメイン化する場合: `CNAME` ファイル追加 + DNS で `nagiaotaka.github.io` を CNAME 設定

## 公開 URL

https://nagiaotaka.github.io/madagascar-roulette/
