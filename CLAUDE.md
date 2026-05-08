# CLAUDE.md — Madagascar Roulette

## プロジェクト概要

高速回転する Three.js 3D 地球儀をクリックして遊ぶブラウザ地理ゲーム。  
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

## ゲームモード

ロビー画面（起動時）からモード選択。今後さらに追加予定（プレースホルダ枠あり）。

### 🎯 一点集中☆マダガスカル
- 開始時、地球儀の正面はマダガスカル**反対側**（北米北西～太平洋）
- 回転速度 **2 倍**（`SPIN_RAD_PER_SEC_FAST = 7.0` rad/s）
- タイマー開始 → クリック1発で判定
- マダガスカル命中 → クリアタイム表示・ローカルベスト更新
- それ以外 → 即ゲームオーバー
- LocalStorage に `bestMs` を保存

### 🌐 まだ助かる☆ルーレット
- 通常スピン（`SPIN_RAD_PER_SEC_NORMAL = 3.5` rad/s）
- クリック判定:
  - **マダガスカル** → 即時 `+500 × 倍率`、claim 不要・繰返し可（クイックズーム演出）
  - **海** → ゲームオーバー
  - **既 claim 国** → ゲームオーバー
  - **新規他国** → ズームイン → 4択クイズ
    - 正解 → `+100 × 倍率`、claim、ズームアウトして再スピン
    - 不正解 → 正解国を表示してゲームオーバー
- 倍率: `1 + floor(claimed国数 / 10) × 0.5` → 1.0× / 1.5× / 2.0× / …
- ゲームオーバー時 claim 済み国を**緑半透明**、ミス国/海点を**赤**で地球儀に表示

## index.html 構造

論理セクションをコメントヘッダで明示:

```
// ===== Shared: Three.js setup =====   renderer / scene / stars / camera / OrbitControls / globe
// ===== Shared: Coords / Raycast =====  latLngToVec3 / vec3ToLatLng / pickGlobePoint
// ===== Madagascar special hitbox =====  MADAGASCAR_BBOX (海岸線フォールバック用)
// ===== Shared: Country data =====      COUNTRY_NAMES_JA / COUNTRIES Map / loadCountries / PIP
// ===== Marker =====
// ===== Constants =====                 SPIN/ZOOM/AXIS_LERP_RATE …
// ===== Session =====                   現在のモード状態を持つ単一オブジェクト
// ===== Local storage =====             scores schema v1
// ===== UI elements =====               els.* DOM参照 + 共通ユーティリティ
// ===== Click router =====              pointerup → routeClick → modeClick
// ===== Mode: ittenshuchu =====
// ===== Mode: madatasukaru =====
// ===== Quiz =====
// ===== Zoom animation =====
// ===== Game-over overlays =====
// ===== Session lifecycle =====         exitGameSession / returnToLobby
// ===== Wire UI =====
// ===== Animation loop =====
```

## 主要コード位置 / 約束事

| 内容 | 目印 |
|------|------|
| マダガスカル当たり判定 BBOX フォールバック | `const MADAGASCAR_BBOX` |
| 国データ非同期ロード | `loadCountries()` |
| 国 ID → 日本語名 | `const COUNTRY_NAMES_JA` |
| 国データ Map | `const COUNTRIES = new Map()` |
| クリックヒットテスト | `findCountryAt(lat, lng)` |
| クイズ選択肢生成 | `pickQuizChoices(answer)` |
| ズーム向き合わせ | `computeOrientQuat(clickLocalUnit)` |
| セッション状態 | `const session = { mode, state, axis, ... }` |
| 終了片付け | `exitGameSession()` |
| クリックハンドラ | `routeClick(e)` → `ittenClick` / `madaClick` |
| レイキャスト | `raycaster.intersectObject(globe, false)` |

## 座標系

`latLngToVec3(latDeg, lngDeg, r)` で地理座標 → Three.js ローカル座標に変換。  
`earth_atmos_2048.jpg` の正距円筒図法 UV に合わせた実装。  
`vec3ToLatLng(v)` で逆変換（クリック判定に使用）。

## 国データ仕様（COUNTRIES Map）

| キー | 値 |
|------|-----|
| `id` | ISO 3166-1 numeric を文字列化（例 `'450'` = マダガスカル） |
| `name` | `COUNTRY_NAMES_JA[id]` の日本語名（フォールバック: `feat.properties.name` or `国 (${id})`） |
| `centroid` | 全頂点ベクトル平均（unit Vec3）。クイズダミー候補の球面距離計算用 |
| `rings` | `[lng, lat]` の閉じたリング配列。経度 ±180° 境界をまたぐリングは分割済み |
| `bbox` | `{ latMin, latMax, lngMin, lngMax }` 高速リジェクト用 |

`extractRings(geometry)`: Polygon / MultiPolygon → flat ring 配列。  
`splitAntimeridianRing(ring)`: 隣接点 |Δlng| > 180° で分割し、各セグメントを閉じる。  
`pointInRing(lng, lat, ring)`: 経度方向 ray casting（XOR 累積）。  
`pointInCountry(country, lng, lat)`: bbox 早期リジェクト→各 ring 順次テスト。  
**holes は ring 単位で XOR されないため、110m 解像度で問題ない簡易判定**。

## マダガスカル特別扱い

110m 解像度では海岸線が粗いため、`findCountryAt` 内で:
1. まず `MADAGASCAR_BBOX` に含まれるかチェック → 入っていれば `COUNTRIES.get('450')` を返す
2. 入っていなければ全国を順次 PIP

この BBOX OR 結合により、海岸ギリギリのクリックも一点集中モードで命中扱いになる。

## 重要な制約・注意事項

1. **`raycaster.intersectObject(globe, false)` の `false` は必須**  
   省略（default `true`）にすると Three.js の Line raycast threshold=1 が原因で  
   クリック位置が国境線に吸い付くバグが再発する。

2. **国境線・国データは非同期ロード** — `countriesReady` フラグで管理。  
   ロビーのモードボタンは `countriesReady` まで disabled。  
   CDN 失敗時はロビーでエラー表示（ゲーム開始不可）。

3. **回転には `rotateOnWorldAxis` を使用** — ワールド軸で回転させることで多軸回転がクォータニオン表現で正しく動く。

4. **ズーム向き合わせの quaternion 計算**  
   `computeOrientQuat(clickLocalUnit)`:
   - `q1 = quaternionFromTo(clickLocalUnit, +Z)` — クリック点を正面に
   - `q1` 適用後の北極 (0,1,0) を XY 平面に投影し、+Y に揃える roll `q2`
   - `targetQuat = q2 ∘ q1`
   - **退化対応**: `quaternionFromTo` で dot > 0.999999 → identity / dot < -0.999999 → 任意垂直軸 π 回転

5. **ズーム中は `globe.quaternion` を直接補間** — `rotateOnWorldAxis` は spin 時のみ呼ぶ。  
   `startZoomIn` 開始時に `globe.quaternion` をスナップショットし、毎フレーム slerp。

6. **OrbitControls との共存**  
   - `enableRotate=false`, `enablePan=false`（ズームのみ）
   - 自前ズームで `camera.position.z` を直接変更しても、OrbitControls.update() は spherical を読み戻すだけなので干渉しない

## 状態機械

### 一点集中☆マダガスカル
```
LOBBY → SPIN(orient to far-side, 2x speed, +timer)
        ↓ click
        ├─ Madagascar → DONE(time)  → GAME_OVER panel (CLEAR)
        └─ それ以外    → DONE(miss) → GAME_OVER panel (FAIL)
```

### まだ助かる☆ルーレット
```
LOBBY → SPIN
        ↓ click
        ├─ Madagascar → ZOOM_IN → FEEDBACK(+500×mult) → ZOOM_OUT → SPIN
        ├─ Ocean → DONE → GAME_OVER
        ├─ Already claimed → DONE → GAME_OVER
        └─ New country → ZOOM_IN → QUIZ
                                   ├─ Correct → FEEDBACK(+100×mult) → ZOOM_OUT → SPIN
                                   └─ Wrong → DONE → GAME_OVER
```

ZOOM_IN/QUIZ/FEEDBACK 中の追加クリックは `state !== SPIN` で無視。

## LocalStorage スキーマ (v1)

```json
{
  "version": 1,
  "clientId": "<uuid>",
  "ittenshuchu": { "bestMs": 12345, "submitted": false },
  "madatasukaru": { "bestScore": 4500, "claimed": 12, "submitted": false }
}
```

- `version`: マイグレーション用。スキーマ変更時にインクリメント
- `clientId`: 将来のフェーズBで匿名 UID と紐付け
- `submitted`: フェーズB（Firebase）でランキング送信済みかどうか

## CDN 依存関係

| ライブラリ | CDN | 用途 |
|-----------|-----|------|
| Three.js 0.160 | unpkg.com | 3D レンダリング |
| OrbitControls | unpkg.com/three/addons | ズームのみ（rotate/pan 無効） |
| topojson-client 3 | esm.sh（dynamic import） | TopoJSON デコード |
| world-atlas 2 | jsdelivr.net | countries-110m.json 国境線データ |
| Earth texture | threejs.org | earth_atmos_2048.jpg |

## 他モード追加時の方針

新モードは:
1. ロビーの placeholder ボタン（`disabled` mode-btn）を `data-mode="<name>"` で実モード化
2. `start<Name>()` 関数を作って `exitGameSession()` を呼んで初期化
3. モード固有 state 定数（`'<name>_<phase>'` 形式）
4. クリックハンドラ `<name>Click(e)` を実装し `routeClick` から分岐
5. HUD パネルを追加（`#hud-<name>`）
6. animate ループの spin/timer 条件を更新
7. CLAUDE.md にモード仕様を追記

## AdSense 対応メモ

- `ads.txt`: AdSense 承認後に `google.com, pub-XXXXXXXX, DIRECT, f08c47fec0942fa0` へ書き換え
- `<head>` に AdSense 非同期スクリプトを追加
- 広告ユニット配置候補: ロビー下部 or canvas 下部バナー（ゲーム中は HUD と被らない位置）
- 独自ドメイン化する場合: `CNAME` ファイル追加 + DNS で `nagiaotaka.github.io` を CNAME 設定

## フェーズ B（後日: グローバルランキング）

未実装。やることメモ:
- Firebase project セットアップ（Auth + Firestore）
- Google Sign-In（`signInWithPopup`）。ゲスト→匿名 UID マージ経路
- Firestore `scores` コレクション: `{ mode, score|timeMs, displayName, uid, createdAt }`
- ランキング表示パネル（top 100 + 自分の順位）
- localStorage の `submitted: false` 最良 1 件を初回サインイン時に送信し `submitted: true` 化

## 公開 URL

https://nagiaotaka.github.io/madagascar-roulette/
