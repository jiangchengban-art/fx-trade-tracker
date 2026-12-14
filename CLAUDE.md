# FX Trade Tracker — プロジェクトガイド

> 最終整理: 2026-12-14。旧版（セッションログ全文）は [memory/archived_claude_md_full_2026_12_14.md](memory/archived_claude_md_full_2026_12_14.md) に保存。
> 過去の日付付きログ・完了済みタスクの履歴はそちらを参照。ここは「今の仕様」と「未完了」だけを載せる。

## 📄 ファイル構成

```
.
├── index.html              ← 唯一のプロダクトコード（約 6,100 行）
├── sw.js                   Service Worker（現在 v54・CACHE_NAME = 'fx-trader-v54'）
├── manifest.json           PWA マニフェスト
├── firebase.json / .firebaserc   Firebase Hosting 設定
├── memory/                 アーカイブ（過去の全文・旧プロンプト・修正記録）
├── generate-icons.html     アイコン生成用（不使用）
└── icons/                  PWA アイコン
```

## 🚀 開発方針

### 単一ファイル設計
- ✅ **デプロイ**: HTML 1 ファイル。Firebase Hosting へ配信
- ✅ **正のデータ**: 各端末の localStorage（`fx_trades_v1`）。画面はここだけを見て描画する
- ✅ **同期**: Supabase REST API（SDK 不使用）で端末間をつなぐ。画像は Firebase Storage
- ⚠️ **維持**: 6,000 行超なので変更時は細心の注意

### コード変更時のチェックリスト
- [ ] Node.js で JS 構文チェック: `node -e "new vm.Script(code)"`
- [ ] ローカルストレージキー（`fx_*`）の衝突確認
- [ ] フォーム UI: deposit/entry 切替時に CSS class 動作確認
- [ ] 同期コード: `dbLoadRaw()` / `dbLoad()` の使い分け（`dbLoad()` は削除・メモ・チャンスを除外した表示用）
- [ ] 保存は必ず `dbSave()` 経由。`localStorage` を直接書く場合は `_reentryMap = null` の無効化を忘れない
- [ ] Supabase へ送る記録に Base64 画像を含めない（`cloudPush` は `hasBase64Images` で除外する）
- [ ] 統計タイル: エントリー/入金/出金/仮想の表示ロジック確認
- [ ] HTML を含む文字列をラベルに設定するときは `innerHTML`（`textContent` は NG）
- [ ] HTML 変更後は `sw.js` の `CACHE_NAME` をインクリメント

## 📊 主要な関数群

### 登録・編集（handleRegister / saveEdit）
- Deposit 判定で分岐（`isDepositStatus()`）
- 登録時に画像があれば `uploadTradeImages()` で Firebase Storage に上げてから保存（async）
- Trade-only 項目の削除・クリア処理は `collectStoplossFields` / `updateEntryQualityBlocks` を経由

### シミュレーション（renderSkipTradeSim / renderSimulation）
- リスク履歴スタック方式（共通ロジック）。損切 = pop（1段戻る）
- `renderSkipTradeSim` = 統計タブの仮想損益シミュ（スルートレード想定）
- `renderSimulation` = まとめタブの資金シミュレーション（連続トレード想定）
- `renderPsim` = 確率ベース資金シミュ（月間チャンス数・勝率・REG/BIG/MAX 比率。`psimInterleave` で均等分散・全期間一括計算）
- **注意**: 両者は目的が異なる別計算（シミュは手動シナリオ、スルー分析は記録日時順）

### スルー理由別成績（renderSkipByReason / computeSkipStackStats）
- `computeSkipStackStats(trades, risk)` でグループ内を datetime 昇順にスタック計算
- `getSkipRisk()` の値（仮想損益シミュと同じ入力欄）を初期リスクとして共有
- 勝率は建値を分母から除外（v45 ルール）

### エントリーチャンス集計（renderOpportunityStats）
- 全ステータス（entry/through/miss）を対象

### 損切り分類 & ダマシ入り直し（v52-v54）
- `getStoplossType(t)` — 旧 `stoplossAvoidable`(yes/no) を 3 分類に**読み取り時に**解決（保存データは書き換えない）
- `collectStoplossFields(p, status, result)` — 保存時に分類に合致しない項目を null/[] に落とす共通ガード
- `updateStoplossBlocks(p, showParent)` — 親（entry かつ損切）と子（②回避理由 / ③ダマシ詳細）の出し分け。非表示時は `clearFakeInputs` で値・画像も破棄
- ③ダマシの項目: `fakeFibRule`（フィボ 38.2〜50% 条件通りか yes/no）、`fakeReentryMin`（再エントリーまでの分・手入力）、`fakeDepthPips` / `fakeRecoverMin`
- `findReentryOf(id)` / `_reentryMap` — 元トレード→入り直しの対応（1 回制限の実体）
- `computeReentryElapsedMin(originId, newEntryDatetime)` — 元の決済時刻→入り直しのエントリー時刻の分数を自動計算（v53）
- `renderStoplossStats(trades)` — 入り直しは期間フィルタ外にあり得るため `dbLoad()` 全件から引く（ダマシ本体は期間フィルタに従う）
- **画像スロット**: `IMG_SLOTS = ['m15','h1','h4','d1','fake']`。スロットを増減するときは `IMG_SLOTS` だけを触れば全経路が追従する

### 統計（renderStats）
- レイアウト: 左=エントリー/入金計/出金計 積み上げ、右=総資金（大）
- 総資金 = エントリー損益 + 入金計 + 出金計
- 資本推移チャート: 💰(入金)・💸(出金)・#(エントリー)（`renderCapitalChart`）
- 成績内訳: 平均エントリー保有時間（日単位）、MA 収束〜拡散期間
- 分散エントリー（`renderBasketStats`）、戻しフィボ（`renderFibRetraceStats`）、建値タッチ（`renderBeTouchStats`）、損切り分類（`renderStoplossStats`）

### カレンダー（renderCalendar）
- ドット色: 勝ち=緑 `#10b981`、負け=赤 `#ef4444`、建値=グレー `#94a3b8`、スルー=黄橙 `#f59e0b`、ミス=紫 `#a855f7`

### タックスシミュレーター（renderTaxSim）
- まとめタブ内。控除オプションは `<details>` アコーディオン（デフォルト折りたたみ）

### エントリーチャンスメモ（initChanceMemos / _saveMemoRecord）
- `fx_trades_v1` の `_type: 'memo'` レコード（`id: 'memo_chance_slots'`）に 5 枠をまとめて保存
- 入力中はローカルのみ → 3 秒後にクラウド同期（`_memoSyncTimer`）。pagehide / visibilitychange で即時 flush
- 内容が変わっていない保存はスキップ（空メモの上書き防止・修正A）
- チャンス履歴は `_type: 'chance'`、`dbLoadChances()` で抽出

## 💾 データ管理

### ローカルストレージキー
- `fx_trades_v1` — すべての記録（トレード・チャンス履歴・チャンスメモ）
- `fx_active_tab` / `fx_onboarding_done` / `fx_last_export_date` / `fx_banner_dismissed`
- 廃止: `fx_chance_memo`（v40 で `fx_trades_v1` に統合・自動マイグレーション済み）

### レコードの形
- トレード: `_type` 未指定。`id`（uid）・`createdAt`・`updatedAt` を持つ
- 削除: 行は消さず `deleted: true`（墓標）。同期で他端末にも削除を伝える
- 分散エントリー: `groupId`（entry のみ意味を持つ。同じ groupId = 1 バスケット）
- 入り直し: `reentryFrom`（元トレード id）・`reentryElapsedMin`

### クラウド同期（Supabase REST API + Firebase Storage）

**記録（Supabase）**
- テーブル `trades`（`id TEXT PRIMARY KEY`, `data JSONB`, `updated_at TIMESTAMPTZ`）。RLS 無効
- 書き込み: `dbSave()` → localStorage 保存 → `cloudPush()`（POST・`Prefer: resolution=merge-duplicates` で upsert）
- Base64 画像が残る記録は push しない（`hasBase64Images` で除外）。画像は URL 化してから保存するので通常は引っかからない
- 読み込み: `cloudPull()` → 全件 GET → `mergeTradesFB()`（id 一致は `updatedAt` が新しい方）→ 保存 → 変化があった時だけ再描画
- 起動時に 1 回 pull → 以後 **30 秒ごと** ポーリング（表示中のみ）
- iOS Safari は setInterval を抑制するため、`visibilitychange` / `pageshow` / `focus` / `touchstart`（4 秒に 1 回まで）でも pull
- 画面下部 `setSyncStatus` に同期状況を表示（iPhone は DevTools が無いため）

**画像（Firebase Storage）**
- REST API（SDK 不使用）。バケット `fx-trade-tracker-de055.firebasestorage.app`、パス `trades/{tradeId}/{slot}.jpg`
- `uploadTradeImages()` で Base64 → URL 化。記録には URL だけ保存
- セキュリティルールは認証なし・全許可（REST にトークンを載せない設計）
- 既存の Base64 を一括移行: コンソールで `migrateImagesToFirebase()`
- iPhone の表示: 📷 ボタンでオンデマンド取得（`loadImgFromCloud`）
- **未実装**: iPhone から新規登録した画像のアップロード（現状は Base64 のまま localStorage に入る）

**容量・通信量**
- localStorage は約 5MB。あふれると `saveTradesLocal` が画像を省いて保存（`_leanMode`）
- Supabase 通信量は「記録件数 × 取得頻度」で増える。全件取得・全件 push のため、件数が増えると無料枠（月 5GB）に近づく

## 🧪 テスト項目

### 入出金フロー
1. ステータスで「💰 入出金」選択 → 手法・結果など非表示、ラベル正常表示
2. 入金（正の金額）→ 緑カード＆「💰 入金」バッジ、統計に「入金計」
3. 出金（負の金額）→ 赤カード＆「💸 出金」バッジ、統計に「出金計」
4. 総資金 = エントリー損益 + 入金計 + 出金計

### ソフト削除
1. 削除 → `deleted:true` 付与で非表示
2. localStorage に `deleted:true` が残っているか確認

### シミュレーション（まとめタブ）
- 初期 10k → MAX×2 (30k→90k) → 損切 → 次リスク 30k
- 複数損切時の段階的 pop

### チャンスメモ
- 入力 → 他タブへ移動 → 戻る → 内容が残っているか
- リロード後も残っているか、「クリア」で消えるか

### 同期・画像（実機）
- PC で登録 → iPhone で 30 秒以内に反映されるか（または画面復帰時）
- 画像ありの記録は Supabase に Base64 が入っていないか（URL のみ）

### 自動テスト
- Playwright の回帰テストは毎回手組み（v52 で 58 項目）。実行時は `route` で Supabase を遮断しないと、起動時 pull で集計値が汚染される（CDN の Tailwind / Chart.js は通す）

## 📝 未完了の項目（2026-12-14 時点）

### 🔴 優先
- [ ] **v53 / v54 の Firebase Hosting デプロイ**（コミット済み・デプロイ未確認）
- [ ] **v53 / v54 の実機確認**（PC: 再エントリー経過時間・ダマシ入力欄 / iPhone: 新フィールドの同期）
- [ ] **iPhone 新規登録での画像の Firebase アップロード**（`handleRegister` の async 処理を iPhone にも適用）

### 🟡 検討中
- [ ] 同期の通信量削減: 差分取得（`updated_at` で絞る）と、変わった記録だけ push。Supabase 側と `updated_at` の時計ずれへの配慮が必要
- [ ] 統計の母数の扱い: 件数が少ないうちは率を出さず「参考（N件）」と表示する案（提案のみ・未着手）
- [ ] 計算関数（`computeSegStats` / `computeSkipStackStats` / `psimInterleave` / `calcIncomeTax` / `computeReentryElapsedMin`）の軽量テスト（Node で数秒で回る）
- [ ] 統計の見出し整理（常設 / 折りたたみ）

### 🟢 低優先・将来
- [ ] Supabase 月間 egress 監視
- [ ] Supabase 認証付きルール化（RLS + 推測困難なトークン）
- [ ] タックス計算タブ（本格的な確定申告シミュレーター）
- [ ] ゴミ箱UI（削除済みの復元）
- [ ] デバイス間データ競合の高度な検出
- [ ] チャンスメモの枠単位マージ（現状は 1 レコードに 5 枠。同時編集で枠ごと上書きされ得る）
- [ ] ダマシ発生率・入り直し効果の検証セクション

## 💡 既知の制約

- **認証なし・RLS 無効**: Supabase と Firebase Storage の両方が全許可。リポジトリは PUBLIC で anon key を含むため、鍵を知る第三者が読み書きできる状態
- **通信量の上限**: 2026-07 に Supabase が無料枠超過（19.4GB / 5GB）で一時停止した。プロジェクトは fx-entry-checklist と共用しているため、超過すると両方止まる
- **墓標は残る**: `deleted:true` の行は永遠に残る（表示はされない）
- **スルー理由別 vs まとめタブシミュ**: 計算方法が違うので数値は一致しない（設計上の差異）
- **母数が小さい率**: 例「戻り 2 件 勝率 100%」のように件数が少ない率は統計的な意味が薄い
- **iPhone 同期の未解明点**: 2026-06-29 のトレードが反映されなかった件。古いローカルデータが優位になる仮説が残っている（未検証）
- **Service Worker**: Supabase / Firebase の API はキャッシュしない（素通し）。HTML 変更時は `CACHE_NAME` を上げないと iPhone に古い版が残る

## 🔧 最近の版の流れ（詳細は archive）

| 版 | 日付 | 内容 |
|---|---|---|
| v42 | 2026-07-02 | ポーリング 6秒→30秒、画像の Supabase 送信停止（Egress 対策） |
| v43 | 2026-07-03 | エントリー品質（プロ同期・排除可能損切） |
| v44 | 2026-07-08 | 全体リファクタリング（約 590 行削減）・修正A・死にコード削除 |
| v45-46 | 2026-07-13 | 勝率から建値を除外・建値タッチ分析 |
| v47 | 2026-07-25 | 分散エントリー（バスケット）分析 |
| v48 | 2026-07-27 | Firebase Storage 移行（REST・画像 URL 化） |
| v49 | 2026-07-30 | 戻しフィボナッチ分析・Storage ルール公開（08-07） |
| v50-51 | 2026-08-15/16 | 確率ベース資金シミュ・丸め誤差修正（全期間一括計算） |
| v52 | 2026-08-27 | 損切り 3 分類・ダマシ入り直し分析・IMG_SLOTS 一元化（デプロイ済み） |
| v53 | 2026-09-05 | 再エントリー経過時間の自動記録（デプロイ未確認） |
| v54 | 2026-09-06 | ダマシ項目リニューアル（フィボ遵守・再エントリー手入力）（デプロイ未確認） |

## 💾 リソース＆リンク

- **コード**: [index.html](index.html)（v54）/ [sw.js](sw.js)（v54）
- **リモート**: https://github.com/jiangchengban-art/fx-trade-tracker
- **ライブ**: https://fx-trade-tracker-de055.web.app（最後に確認したのは v52）
- **アーカイブ（リポジトリ内 memory/）**:
  - [archived_claude_md_full_2026_12_14.md](memory/archived_claude_md_full_2026_12_14.md) — 整理前の CLAUDE.md 全文（セッションログ）
  - [archived_session_prompts_2026_05.md](memory/archived_session_prompts_2026_05.md) — 2026-05 頃の旧次セッションプロンプト
  - [archived_session_2026_08_16_psim_bugfix.md](memory/archived_session_2026_08_16_psim_bugfix.md) — 丸め誤差バグ修正の記録
- **アーカイブ（ユーザー側 memory、リポジトリ外）**: `C:\Users\owner\.claude\projects\c--Users-owner-fx-trade-tracker\memory\` 配下の `archived_*.md`、`bugs_and_fixes.md`、`lessons_*.md`
