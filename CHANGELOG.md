# 変更履歴

iSignage の主要な変更を記録します。現在の使い方・仕様は [README](README.md) を参照してください。

## 記載方針

- このリポジトリにはタグと GitHub Releases がなく、アプリ自体のバージョン番号は管理していません。そのため、記録は日付単位です。
- 日付はマージ済み Pull Request（以下 PR）とコミットの日付に基づきます。PR 番号は `YanTKYS/signage` のものです。
- 主要な機能・運用の変更を要約します。個々の軽微な修正は列挙せず、詳細は各 PR とコミットを参照してください。
- 主要な変更をマージするときは、この文書も更新します。新しい項目は上に追加します。

> 補足: 保存データには別系統の番号があります（IndexedDB のスキーマ `2`、JSON バックアップの `version: 2`）。これらはデータ形式の番号で、アプリのバージョンではありません。

## 2026-12-27

- ブラウザのタブやブックマークで識別できるよう、`isignage.html` に favicon（ディスプレイをモチーフにした SVG）を data URI で埋め込みました。単一 HTML のまま外部ファイル・外部通信は追加しておらず、UI・機能・保存データへの変更はありません。（[#50](https://github.com/YanTKYS/signage/issues/50)）

## 2026-12-19

- GitHub Pages 公開用 Workflow（`.github/workflows/pages.yml`）の依存 Action を更新しました（`actions/checkout` v6 → v7、`actions/upload-pages-artifact` v4 → v5）。公開される内容・実行条件・権限は変更していません。（[#48](https://github.com/YanTKYS/signage/issues/48)）

## 2026-12-06

- ヘルプと初回案内を HTML 標準の `<dialog>`（`showModal()`）で実装し直し、独自のフォーカストラップ・背景の無効化・フォーカス復帰処理を削除しました。表示と操作は従来どおりです。モーダル内で Tab を押し続けると、先頭へ折り返さずブラウザの UI（アドレスバーなど）へ移ってから戻る場合があります。背景の編集 UI には移りません。

## 2026-11-27

- 標準の MIT License を追加（`LICENSE`）。`isignage.html` 先頭の HTML コメントにも全文を記載し、README に適用範囲を明記しました。GitHub Pages の公開物にも `LICENSE` を同梱します。（[#39](https://github.com/YanTKYS/signage/pull/39)、[#38](https://github.com/YanTKYS/signage/issues/38)）

## 2026-08-25

- README を現行の挙動に沿って再構成し、ソース内コメントを整理しました。機能の変更はありません。（[#37](https://github.com/YanTKYS/signage/pull/37)）

## 2026-08-02 〜 2026-08-03: 動作の安定化

既存機能の不具合修正が中心です。主な内容は次のとおりです。（[#10](https://github.com/YanTKYS/signage/pull/10)〜[#36](https://github.com/YanTKYS/signage/pull/36)）

- **メディアフォルダ再生**: 読み込めないファイルやサブフォルダを飛ばして再生を続けるようにし、再試行の無限ループや再生位置のずれ、重複したスキャンを解消しました。フォルダ内の画像・動画の件数が常に 0 と表示される問題を修正しました。
- **表示モード**: 表示開始の重複、全画面化が遅れて完了した場合、動画の自動再生拒否（その表示セッションのみミュートで継続）、表示終了時の後始末を修正しました。
- **編集操作と Undo/Redo**: レイヤーの並べ替え、ロック中オブジェクトの整列、リサイズの基点、ポインター操作の中断を修正しました。値が変わらない操作が Undo 履歴や未保存状態に残らないようにし、`Ctrl+Shift+Z` でのやり直しに対応しました。
- **プロパティ欄**: 数値欄を空にして確定したときは元の値へ戻すようにしました。Tab キーで項目を移動できるようにしました。貼り付けと複製はキャンバス内に収めます。
- **画面構成**: 狭い画面幅でもツールバーのボタンが縮まず、次の行へ折り返すようにしました。
- **保存**: 保存処理の重複実行と、更新が妨げられた IndexedDB の更新で起動が止まる問題を修正しました。バックアップ読込時の ID 重複を補正します。
- **図形**: 角丸長方形で「角丸」を 0 にしても反映されない問題を修正しました。

## 2026-07-25

- GitHub Actions による GitHub Pages への公開を追加しました。`main` の `isignage.html` を `index.html` として公開します。（[#8](https://github.com/YanTKYS/signage/pull/8)）
- 描画順・選択・メディア再生の不具合を修正し、オブジェクト生成のコードを整理しました。主な修正は次のとおりです。（[#9](https://github.com/YanTKYS/signage/pull/9)）
  - 選択枠、範囲選択の枠、中央線がオブジェクトの背面へ隠れる問題
  - 表示モード中に `Esc` 以外の編集ショートカットが効く問題
  - 表示モード中にシーン自動切替で進んだ位置が、編集モードへ持ち込まれる問題

## 2026-07-20: 編集 UI とメディア・保存の整備

- メディアフォルダの再生、自動更新、全画面表示、シーン設定（シーン名・背景色・表示秒数）の動作を整えました。README にシーン設定とフォルダ自動更新の記載が加わっています。（[#2](https://github.com/YanTKYS/signage/pull/2)）
- JSON バックアップに識別情報（`app: "iSignage"`、`format: "isignage-backup"`）を付け、読込時の構造検証を強化しました。識別情報のない旧バックアップも構造から判定して読み込めます。iSignage 形式でない JSON は拒否します。（[#3](https://github.com/YanTKYS/signage/pull/3)）
- Undo／Redo でメディアフォルダの参照を保てるようにしました。（[#4](https://github.com/YanTKYS/signage/pull/4)）
- プロパティ欄の項目描画をリファクタリングしました。（[#5](https://github.com/YanTKYS/signage/pull/5)）
- 「? ヘルプ」と初回起動時の案内（「次回から表示しない」で抑止可能）、左シーン欄の折りたたみを追加しました。（[#6](https://github.com/YanTKYS/signage/pull/6)）
- ヘルプや案内の表示中は背面の操作を無効にし、キーボードのフォーカスをモーダル内に保つようにしました。（[#7](https://github.com/YanTKYS/signage/pull/7)）

## 2026-07-19

- 初期リポジトリ作成後、単一 HTML のサイネージ作成・表示ツールとして `isignage.html` を実装しました。テキスト・画像・動画・メディア・図形・時計の配置、表示モード、IndexedDB への自動保存、JSON バックアップを備えます。（[#1](https://github.com/YanTKYS/signage/pull/1)）
