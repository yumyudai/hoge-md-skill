# hoge-md-skill

[English](README.md) | 日本語

アカウント登録・API キー不要で、Markdown・HTML・静的サイト・各種ファイルを [`https://hoge.md`](https://hoge.md/?lang=ja) 経由で `https://<slug>.hoge.run/` に即時公開できる AI エージェント向けスキル（`SKILL.md`）です。HTTP リクエスト 1 回または MCP 呼び出しで公開でき、オプションのパスワード保護にも対応しています。

## 公開サンプル

- [Markdown レポート](https://demo-report.hoge.run/) — シンタックスハイライト・表・Mermaid 図・KaTeX 数式（`?raw=1` で生 `.md`）
- [Web サイト](https://demo-site.hoge.run/) — 複数ファイルの HTML/CSS/JS サイト
- [パスワード保護](https://demo-locked.hoge.run/) — パスワード: `hogefuga`

## インストール

### `skills.sh`（Claude Code・Codex・Cursor・OpenClaw・Antigravity・GitHub Copilot など）

```sh
npx skills add yumyudai/hoge-md-skill
```

### OpenClaw

```sh
git clone https://github.com/yumyudai/hoge-md-skill.git ~/.openclaw/skills/hoge-md
```

### URL から直接指定（クローン不要）

エージェントに次のように伝えてください:

```text
https://hoge.md/SKILL.md からスキルをインストールしてください。
```

### オプション: MCP / CLI

- **MCP（Streamable HTTP・最大 `26 MiB`）:**
  ```sh
  claude mcp add --transport http hoge https://hoge.md/mcp
  ```
- **単体 Python 3 CLI（macOS・Linux）:**
  ```sh
  curl -fsSL https://hoge.md/cli -o ~/.local/bin/hoge && chmod +x ~/.local/bin/hoge
  hoge publish notes.md -p -t 30
  ```

必要なツールは `curl` のみです（macOS・Linux に標準搭載）。このリポジトリに実行スクリプトは同梱していません。

## 使い方

インストール後、エージェントにそのまま依頼できます:

- *「このレポートを hoge.md に公開して、URL を教えて」*
- *「この `./dist` フォルダを Web サイトとして hoge.md に公開して」*
- *「`spec.pdf` を hoge.md に上げて共有リンクを作って」*
- *「パスワード `correct-horse-battery` 付きで hoge.md に公開して」*
- *「さっきの hoge.md ページを最新のレポートで更新して」*
- *「さっきの hoge.md ページを削除して」*

REST API から直接呼び出すこともできます:

```sh
# Markdown ファイルを公開（slug は省略すると自動生成）
curl --fail-with-body -sS -X POST https://hoge.md/drops \
  -H 'Content-Type: text/markdown' \
  --data-binary @notes.md

# 許可された任意の単一ファイルをアップロード
curl --fail-with-body -sS -T report.pdf https://hoge.md/drops/

# 複数ファイルの静的サイトフォルダを公開（ルートに index.html 等があれば自動展開）
tar -czf - -C ./dist . | curl --fail-with-body -sS -X POST https://hoge.md/drops \
  -H 'Content-Type: application/gzip' \
  --data-binary @-

# 作成時に 1 度だけ返される edit_key で更新・削除
curl --fail-with-body -sS -X PUT "https://hoge.md/drops/${SLUG}" \
  -H "Authorization: Bearer ${EDIT_KEY}" \
  -H 'Content-Type: text/markdown' \
  --data-binary @notes.md

curl --fail-with-body -sS -X DELETE "https://hoge.md/drops/${SLUG}" \
  -H "Authorization: Bearer ${EDIT_KEY}"
```

詳細な API リファレンス: [`https://hoge.md/api`](https://hoge.md/api?lang=ja) | OpenAPI 3.1: [`https://hoge.md/openapi.json`](https://hoge.md/openapi.json) | [`https://hoge.md/llms.txt`](https://hoge.md/llms.txt)。

## 主な特徴

- **サイズとファイル数:** REST 経由で最大 `100 MiB`・`500` ファイルまで対応（MCP 経由は最大 `26 MiB`）。
- **Markdown レンダリング:** ブラウザではシンタックスハイライト・表・Mermaid 図・KaTeX 数式付きで表示。`curl`・`Accept: text/markdown`・`?raw=1` では生の Markdown を返します。
- **公開期間:** `25 MiB` 以下は **90 日間の無アクセス TTL**（`25 MiB` 超〜`100 MiB` はさらに 365 日間の上限。`?ttl_days=1..365` で明示指定可能）。
- **パスワード保護:** 作成時に `X-Access-Password`（`8..128` UTF-8 バイト）を指定すると、保存ファイルと変換後の Markdown を AES-256-GCM（Argon2id 導出鍵）で暗号化して保存します。パスワードは後から変更できないため、追加・変更・解除時は削除して再アップロードしてください。

## データとプライバシー

- **送信される内容:** 公開操作で明示的に指定したファイルやテキストのみが `https://hoge.md` に送信されます。バックグラウンドでの自動送信は行いません。
- **標準で公開:** パスワードを設定しない drop は `https://<slug>.hoge.run/` で誰でも閲覧できます。秘密情報・認証情報・個人情報は公開 drop に含めないでください。
- **暗号化:** パスワード設定時はアップロードファイルと変換後の Markdown が暗号化保存されます。パスワード本体や復号鍵はディスクやバックアップに保存されないため、忘れた場合は復旧できません。
- **審査保留:** 新規公開・更新時に一時的に `202 Accepted`（審査待ち）となる場合があります（承認されるまで閲覧は `503 drop_pending_review`）。
- **登録不要:** アカウント登録・メール・ログインは不要です。利用ルールは [利用規約](https://hoge.md/terms?lang=ja)、通報は [通報フォーム](https://hoge.md/report?lang=ja) を参照してください。

## ライセンス

MIT ライセンスです。[LICENSE](LICENSE) を参照してください。
