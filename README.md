# 善通寺市ジュニアバレーボールクラブ 公式ホームページ

GitHub Pages向けの静的サイトです。トップページ、クラブ紹介、活動報告、広報誌「あおぞら」、お知らせ、お問い合わせ案内を掲載します。

## 公開方法
1. GitHubリポジトリの Settings → Pages を開きます。
2. Build and deployment の Source を「GitHub Actions」に設定します。
3. main ブランチへの push で .github/workflows/deploy.yml が実行されます。

## 更新方法
- 活動報告: data/reports.json
- お知らせ: data/news.json
- 広報誌: data/aozora.json
- PDFや画像はリポジトリ内に配置し、JSONの相対パスを設定します。

## 注意
現在のお問い合わせはフォーム準備中です。正式なフォームURLを設定してから公開してください。管理画面の認証・投稿機能は未設定です。子どもの写真・氏名・予定等は掲載許可と公開範囲を確認してください。