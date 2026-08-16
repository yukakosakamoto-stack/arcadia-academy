Arcadia Academy — iPadホーム画面アプリ版

【重要】
このPWA版は、index.htmlをiPadへ直接送るだけでは「ホーム画面アプリ」として完全には動きません。
フォルダー一式をHTTPSのWebサイトに公開して、SafariでそのURLを開いてください。

公開後のiPad操作
1. SafariでArcadia AcademyのURLを開く
2. 共有ボタン（四角＋上向き矢印）をタップ
3. 「ホーム画面に追加」を選ぶ
4. 名前が Arcadia Academy になっていることを確認
5. 「追加」をタップ
6. ホーム画面のArcadia Academyアイコンから起動

ファイル
- index.html：アプリ本体
- manifest.webmanifest：PWA設定
- sw.js：オフライン用キャッシュ
- icons/：iPadホーム画面アイコン

補足
- 初回はインターネット接続した状態で開いてください。
- 現在のデザインはTailwind CSS / Google Fonts / Font Awesomeを外部配信から読み込むため、初回表示には通信が必要です。
- 一度読み込んだ外部ファイルはService Workerが可能な範囲でキャッシュします。
