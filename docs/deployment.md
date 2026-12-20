# GitHub Pages 公開の手順と記録

## 手順

- URL: https://sabmwqes.github.io/memoaize/
- 公開は手動。`main` で `npm ci && npm run deploy` を実行すると、ビルドした `dist` を `gh-pages` ブランチに push し、GitHub Pages が配信する。
- マージしただけでは公開版は変わらない。マージと公開は別の操作として扱う。
- 本番と開発用の配信環境は分けていない。基本的に自分用として、この構成で使う。
- 単語帳と学習記録はサーバーには送信せず、使用しているブラウザの `localStorage`（`memoaize.library.v1`）に保存する。同じ公開先を更新しても同じ保存キーを使うので、データはそのまま残る。重要なデータは JSON バックアップを保存する。
- 将来 PR 専用のプレビューを追加するときは、配信 URL に加え保存キーまたはオリジンの分離も検討する。

## 記録

新しい公開ほど上に書く。

### PR #1（Codex 版）のレビュー用公開

PR #1 の動作レビューのため、マージ前に既存の公開 URL を更新した（利用者の指示）。
その後、PR #1 ではなくスマホ優先の PR #2 を採用した。

- PR: https://github.com/sabmwqes/memoaize/pull/1
- デプロイ元: `feat/initial-study-app` の `810be54f7dd0e815c19948f3afcff2f011d7945b`
- 生成物のコミット（`gh-pages`）: `085e01b6edbb57366dc2b0184915dafe57dc6c61`
- 更新前の生成物: `56f6be4036126878f1cc8db6051385be4dc947bf`
- Pages ワークフロー: https://github.com/sabmwqes/memoaize/actions/runs/39796303787
