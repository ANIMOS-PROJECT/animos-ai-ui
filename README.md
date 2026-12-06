# ANIMOS PROJECT - Frontend UI

法人・団体内のFAQ確認、メールひな型作成、MTG資料構成作成を行うWeb UIです。
バックエンドの認証・ロール判定・GitHubナレッジ参照・AI呼び出しは別構成（GAS等）で行い、本リポジトリには秘密情報や非公開の社内ルールを含めない前提としています。

## 構成ファイル
- `index.html`: 画面本体（FAQ / メールひな型 / MTG資料作成の切替、認証状態表示、結果表示・コピー、GAS連携）
- `README.md`: 本ドキュメント
- `.gitignore`: Git管理対象外ファイルの指定

## 本番接続時の設定
`index.html` 内の `CONFIG` を環境に合わせて書き換えてください。

- `API_ENDPOINT`: GAS Webアプリ等のエンドポイントURL（`https://script.google.com/macros/s/xxxxx/exec` 等）
- `AUTH_LOGIN_URL`: Discord認証開始URL（`.../exec?action=auth_start` 等）

## セキュリティ上の注意
- APIキー、Botトークン、OAuthシークレット、セッション鍵、対象ロールIDの判定ロジックはフロントエンドに含めないでください。
- 社内規程やひな型本文、個人情報・機密データは本リポジトリに置かないでください。
- 入力欄には `{{宛先名}}` などのプレースホルダーを活用し、出力は下書きとして人が確認してから利用してください。
