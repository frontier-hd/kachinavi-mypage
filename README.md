# カチナビ マイページ 入口ページ

就活コミュニティ「カチナビ」の学生マイページ（Google Apps Script公開版）の入口ページです。

- `index.html` がアプリ本体（Apps Script の /exec）を全画面 iframe で表示します。
  Apps Script を直接開くと出る Google のバナー（「このアプリケーションは Google Apps Script の
  ユーザーによって作成されたものです」）は、別ドメインのページへ iframe 埋め込みした場合は
  Google 側の仕様で表示されません（実測で確認済み）。
- アプリ本体のURLは index.html 内の iframe の src が唯一の定義です。本体を再デプロイしても
  デプロイIDが変わらない限り、このページの変更は不要です。
- 学生への案内URLは、この GitHub Pages のURL（https://frontier-hd.github.io/kachinavi-mypage/）を使います。
  /exec の直リンクは管理用として残します。

管理: フロンティアホールディングス（ローカル原本: ~/workspace/kachinavi-mypage-gas/entrance/index.html）
