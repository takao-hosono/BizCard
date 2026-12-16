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

Ver.1.5: Ver.1.2の基本OCRを維持。部署補完と日本語氏名候補を追加。氏名候補は手動選択。


Ver.1.7: 3方式OCR、候補診断、氏名候補追加、長文欄複数行、要確認表示。会社名先頭のひらがなは自動削除せず候補提示。既存の保存形式を維持。更新前にバックアップ推奨。

Ver.1.8: 氏名だけ再読み取り → 氏名全体を余白少なめに囲む → 選択範囲を再認識。横書き氏名は行認識に加え、文字間の空白で分割して一文字ずつ認識し候補を表示。候補を原本と照合して反映。

Ver.1.9: 氏名範囲OCRに二値化・輪郭強調・コントラスト補正を追加。既存の高精度モデルを継続使用。名刺画像を見ながら氏名を手動修正可能。実機認識は未検証。
