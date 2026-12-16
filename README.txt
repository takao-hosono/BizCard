BizCard Ver.1.0
GitHub Pages: ZIPを展開し、全ファイルをリポジトリのルートへアップロード。Settings > Pages > Deploy from a branch > main / root > Save。公開URLを開く。iPhone Safariの共有 > ホーム画面に追加。
OCRは初回およびライブラリ取得にインターネット接続が必要。文字認識はブラウザ内。氏名などの分類は簡易ルールなので手動確認必須。
クラウド同期: Firebase Consoleでプロジェクトを作成し、Webアプリを登録。firebaseConfig のオブジェクトを厳密なJSON（キーもダブルクォート）にして設定欄へ入力。Authenticationでメール/パスワードを有効化し、Firestore Databaseを作成。下記ルールを公開してからアプリでアカウント作成。同じ設定・メール・パスワードを各端末で利用。端末内の既存データは「端末内データをクラウドへ追加」で移行。画像もFirestoreに保存（1文書の上限対策あり）。Storage不要。無料枠や利用量はFirebase Consoleで確認。業務利用前に社内承認を得ること。
Firestore rules:
rules_version = '2';
service cloud.firestore {
 match /databases/{database}/documents {
  match /users/{uid}/cards/{cardId} {
   allow read, write: if request.auth != null && request.auth.uid == uid;
  }
 }
}
注意: 画像の自動傾き補正・切り抜きは未実装。クラウド接続と実機OCRは未検証。端末内データはブラウザのデータ消去で失われるためバックアップを推奨。Firebaseの設定変更はブラウザのサイトデータを消去する前にバックアップを取ること。

Ver.1.3: 横書き縦長画像の回転候補比較、OCR全候補表示、部署候補補完、氏名候補評価。既存入力は上書きしません。再認識時は修正対象欄を空にしてください。

Ver.1.4: 日本語専用の氏名候補領域再認識、部署重複整理、会社名ノイズ除去、確認色表示。住所・氏名は原本照合必須。実機未検証。
