# note-publisher: タスク 4・5の詳細

`.claude/agents/note-publisher.md` の「変換タスク」から原文のまま移した節。該当タスクの開始前に全文を読む。

4. **GPT 画像生成プロンプトの作成と生成**（テンプレート・生成手順は `.claude/rules/platforms/medium.md` のものを共用）
   - 見出し画像（アイキャッチ）用 1 件: 1280×670px 比率（1.91:1。生成サイズは `1280x672`）。主要素中央・上下端に重要情報を置かない
   - 差し込み画像用 0-3 件: 図解が有効なセクションに対して（生成サイズは `1536x1024`）
   - 全プロンプトに共通ベーススタイルを付け、**画像内テキストなし**を明記する
   - 各画像に日本語 Alt text とキャプション案を付ける
   - プロンプトを `note/images/<yyyy-mm>/<slug>-eyecatch.prompt.txt` 等に保存し、`scripts/gen-image.sh <prompt.txt> <out.png> <WxH>` で生成する
   - 生成結果を Read ツールで開き、文字化け・画像内テキスト・矢印の向き・ロゴ混入を確認する（最大 3 回まで再生成）。結果と試行回数を `05-note.md` に記録する
   - スクリプトが失敗した場合（Codex CLI 未導入・未ログイン等）は「手動生成待ち」と記録して続行する。画像ファイルの有無は Phase 5 の完了条件に含めない

5. **textlint / markdownlint の実行**
   - textlint: `cd zenn && pnpm exec textlint ../note/articles/<slug>.md`（設定は `zenn/.textlintrc.json` を共用する）。エラー 0 件を機械的に目指さず、残す指摘は件数と理由を `05-note.md` に明記する。`no-mix-dearu-desumasu` は 0 件にする（本文 ですます調・箇条書き である調）
   - markdownlint: `cd zenn && pnpm run lint:md:note`（設定は `zenn/.markdownlint-cli2.jsonc` を共用する）。**0 件にする**（本文 H1 は MD025 で検出される）
