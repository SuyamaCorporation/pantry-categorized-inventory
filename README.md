# パントリー カテゴリ別 在庫 (511)

家庭パントリーの在庫を8カテゴリで管理し、推定残量5段スライダで低在庫を可視化するMVP。

## 機能
- カテゴリ: 穀物 / 缶詰 / 調味料 / 乾物 / 麺類 / 菓子 / 飲料 / その他
- 各品の入力: 品名・数量・単位（個/袋/本/g/kg/ml/L）・購入日・推定残量（満杯/3-4/半分/1-4/僅か）
- カテゴリタブ切替＋カテゴリ別品数集計＋全体合計
- 低在庫アラート: 残量「1/4」「僅か」を赤色強調・独立アラートタブ
- 編集 / 削除 / 全消去
- CSV エクスポート（name, category, qty, unit, remaining, purchase_date）

## 技術
- 単一HTML+Tailwind CDN、Vanilla JS（IIFE）
- localStorage prefix `pantry_`（items 配列）
- 最大 200 品（上限到達時 alert・古い方を切詰めるサンプリングはなし）

## a11y/レスポンシブ
- `<html lang="ja">`、フォーム要素に `aria-label`
- 表は `overflow-x-auto` で横スクロール
- アラートタブはタブ群内で `bg-red-*` 強調

## 制約遵守
- 外部API不使用、商標未使用、`console.error` なし
- ローカル保存のみで外部送信なし
