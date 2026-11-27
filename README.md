# #フラれきフットサル 共有版

参加者全員がリンクを開いて更新できるフットサル大会アプリ。
データは Firebase Realtime Database に保存され、全員の画面にリアルタイム反映される。
ページ自体は GitHub Pages で公開する。

## 構成
- `index.html` — アプリ本体（単一ファイル）。参加者登録/削除/名前変更、チーム分け（シャッフル・メンバー入れ替え・チーム名変更）、スコア入力、順位表自動計算、優勝表示。
- 初期データ: 参加者21名・3チーム（管理アプリの現在のチーム分けを移行済み）、総当たり3試合（スコア未入力）。

## セットアップ手順
1. GitHub: リポジトリ `furareki-futsal` を作成し、このフォルダの中身をpush。Settings > Pages で公開（URL例: https://<username>.github.io/furareki-futsal/ ）。
2. Firebase: プロジェクトを作成し、Realtime Database を有効化。ルールは大会期間中のみ下記の公開ルールにする（リンクを知っている人が読み書き可能）。
   ```json
   { "rules": { "tournaments": { "furareki-futsal": { ".read": true, ".write": true } } } }
   ```
3. Firebaseのウェブアプリ設定（apiKey / authDomain / databaseURL / projectId / appId）を `index.html` の `firebaseConfig` に貼って再push。
4. 公開URLを参加者に共有する。参加者はアカウント不要。

## 注意
- 公開ルールの間は、リンクを知っている人は誰でも編集できる（大会用の一時利用を想定）。大会終了後はルールを閉じること。
- 同時編集は状態を丸ごと保存する方式のため、複数人が同じ瞬間に操作すると後勝ちになる場合がある。通常のスコア入力では問題になりにくい。
