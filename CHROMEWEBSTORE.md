# Chrome Web Store Listing — Sheets Popup+

- Last Updated: 2026-12-26

## Store Listing

- Extension Name (Japanese): Sheets Popup+ | セルの編集履歴の差分表示・コメント幅の変更
- Extension Name (English): Sheets Popup+ | Cell Edit History Diff & Wider Comments
- Short Description (Japanese): Google スプレッドシートのセルの編集履歴を見やすく表示し、コメントの幅を広げます。
- Short Description (English): Makes cell edit history easier to read and gives comments more room in Google Sheets.
- Detailed Description: Google スプレッドシートのコメントとセルの編集履歴を、読みやすい幅に調整できます。幅は右へ広がり、画面右端に収まらない分を左へ広げます。ハンドルで変更した幅は、コメントと編集履歴ごとにページの再読み込みまで保持します。対応する編集履歴では、変更前と変更後の値を比較し、変更した箇所を強調します。差分の表示形式はUnified・Splitに切り替えられ、変更前後の値をそれぞれコピーできます。長文は色分けや行番号を付けずに表示します。デフォルトの幅・文字サイズ・表示形式は設定から変更でき、設定は端末に保存されます。Sheets Row Highlighterと併用する場合は、コメントと編集履歴をハイライトより手前に表示します。この表示順の調整は設定で無効にできます。
- Category: Productivity
- Single Purpose: Google スプレッドシートのコメントとセル編集履歴を読みやすく表示する。
- Primary Language: Japanese

## Permissions Justification

| Permission / scope | Type | Justification |
| --- | --- | --- |
| storage | permissions | ポップアップの初期幅、文字サイズ、diffの有効状態と表示形式、Sheets Row Highlighterのハイライトとポップアップの表示順を調整するかどうかを端末内に保存するため |
| https://docs.google.com/spreadsheets/* | content_scripts.matches | Google スプレッドシート内のコメントと編集履歴の表示を変更し、画面上の履歴から変更前後の値を比較するため |
| content-scripts/sheets.css | web_accessible_resources | ページに追加する差分表示とリサイズ操作のスタイルを、同梱リソースから読み込むため |

`host_permissions` の追加指定はありません。

## Privacy & Data Use

- プライバシーポリシー: [PRIVACY.md](PRIVACY.md)（公開先のURLをデベロッパーダッシュボードに登録）
- サーバーへのデータ収集・送信はありません。
- 表示中のセル編集履歴は、差分表示のため端末内で処理します。内容は保存しません。
- コピー操作を選択した場合、指定された値を端末のクリップボードに書き込みます。
- 保存するのは幅、文字サイズ、表示形式、diffの有効状態、Sheets Row Highlighterのハイライトとポップアップの表示順を調整するかどうかのみです。`chrome.storage.local`を使います。
- 分析・広告・外部スクリプトはありません。
- データを販売せず、機能に無関係な目的や信用評価には利用しません。

## Version History

- 1.4.0 (2026-12-26): 拡張機能の表示名を Sheets Popup+ に変更し、各言語の説明文を更新しました。
- 1.3.0 (2026-12-06): 軽微なスタイルの調整を行いました。 
- 1.2.0 (2026-11-21): コメントと編集履歴のポップアップは右へ広がり、画面右端に収まらない分は左へ広がります。右端に達すると、リサイズハンドルが左下に移ります。手動で調整した幅は、コメントと編集履歴ごとにページを再読み込みするまで保持します。コメントの初期幅を 440 px から 400 px に変更しました。
- 1.1.0 (2026-11-13): Sheets Row Highlighterのハイライトより手前にコメントと編集履歴を表示する設定を追加しました。初期状態はONで、設定画面からON/OFFできます。

## Screenshot Updates

- ストア掲載用の差分表示のスクリーンショットは、フォント変更後の表示で更新してください。
