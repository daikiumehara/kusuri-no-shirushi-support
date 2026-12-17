# 画面画像の出典

- `qr-entry.png`, `qr-split-progress.png`, `qr-review.png`, `qr-final-review.png`: MedicationReminderApp リポジトリの `MedicationReminderApp/Documents/Images/QRRegistration/` から縮小。iPhone 17 / iOS 27 Simulator、日本語・ライト。アプリのDebug fixtureにある架空の薬データを使用。実機カメラや薬局発行QRの確認画像ではありません。
- `history.png`: 同リポジトリの `MedicationReminderApp/Documents/Images/TodayHistoryAppearance/history.png` から縮小。架空データの服薬履歴画面。
- `report.png`: 同リポジトリの `MedicationReminderApp/Documents/Images/ReadableHistoryPDF/after.png` から縮小。アプリのPDF描画ソースで架空の履歴から作成した出力例。実機画面の撮影ではありません。
- `today-record-example.png`: 1.1.4 build 36 の既存販促画像を無加工で掲載。画面内の薬名は「サンプル」と記された架空データです。

- `lock-screen-record.jpg`: MedicationReminderApp の `Documents/Images/LiveActivity/after-staggered-doses.jpg`。架空の薬を表示したSimulatorのロック画面。複数の薬が表示されたときの操作ボタンを示す例です。

サイト掲載向けの縮小以外に、画像内のUIや服薬情報は変更していません。

## 朝晩の予定・頓服・履歴の訂正・診察用サマリー

以下は MedicationReminderApp の `MedicationReminderApp/Documents/Images/` にある、テスト用の架空データで撮影したアプリ画面をそのまま使用しています。

- `repeat-schedule.png` — `NewFeaturePolish/after-frequency.png`。定期薬の繰り返しの選択肢。
- `previous-as-needed.png` — `AsNeededRecord/previous.png`。頓服の前回記録と今回の入力欄。
- `day-history.png` — `CarePlanning/after-history.png`。同じ日の記録済みの薬と「まだ」の薬、画面上部の共有・書類ボタン。
- `visit-summary.png` — `CarePlanning/summary.png`。診察用サマリーの対象期間・薬の選択。
