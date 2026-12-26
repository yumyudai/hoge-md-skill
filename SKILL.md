---
name: hoge-md
description: "Use when publishing, hosting, or sharing Markdown, HTML, static sites, or files to a no-signup URL on hoge.md (public or password-protected). Markdown・HTML・静的サイト・ファイルをアカウント不要でWeb公開・URL共有・パスワード保護・更新・削除したいときに使用。"
license: MIT
homepage: https://hoge.md
metadata: {"openclaw":{"requires":{"bins":["curl"]}}}
---

# hoge.md Publishing Skill

Publish static HTML, rendered Markdown (`.md` with syntax highlighting, tables, Mermaid, and KaTeX in browsers; raw `.md` via `curl`, `Accept: text/markdown`, or `?raw=1`), multi-file sites, and files to `https://<slug>.hoge.run/` via `https://hoge.md` with no signup or API key (`<= 100 MiB` / `<= 500` files over REST, `<= 26 MiB` over MCP).

## Key Rules

- **Always omit `slug` by default** so `hoge.md` auto-generates a random slug. Only pass `?slug=` (`6..40` chars, `[a-z0-9-]`, globally unique; `409` returns 3 suggestions) when the user explicitly provides a specific slug — never invent one (even if asked vaguely to "pick a nice one", omit `slug` unless the user specifies the name or explicitly asks you to pick a custom slug). Management calls use `{slug}` directly.
- **Save `edit_key` (`hoge_ek_...`) immediately.** It is returned once on create (`edit_key` in JSON, `X-Hoge-Edit-Key` header on `PUT`). Never embed it in published files.
- **Optional user API keys (`hoge_uk_...`).** If the user provides an API key, pass it via HTTP header `Authorization: Bearer hoge_uk_...` (never inside MCP tool arguments and never embedded in published files). It binds newly created drops to that user, enables `GET /drops` / MCP `list_drops`, lets you manage owned drops without `edit_key`, and unlocks stored `.zip`/`.tar.gz`/`.tgz` attachments (`PUT /drops/{filename}` or `?no_unpack=1`) when permitted on the key.
- **Passwords are immutable on live drops.** Set `X-Access-Password` / `password` (`8..128` UTF-8 bytes) at creation. Updates to protected drops must resend the same password (`400 password_immutable` otherwise); you cannot add, change, or remove a password on a live drop in place — delete and re-upload instead. Visitors unlock via browser prompt, `Authorization: Bearer <password>`, or `Authorization: Basic <base64(:password)>`.
- **Public by default.** Drops without a password are publicly accessible. Keep secrets, credentials, and private data out of public drops.

## REST API (`https://hoge.md`)

```sh
# Single Markdown or HTML file (omit ?slug= unless user explicitly named one)
curl --fail-with-body -sS -X POST https://hoge.md/drops \
  -H 'Content-Type: text/markdown' \
  --data-binary @notes.md

# Single file of any allowed type (PUT /drops/{filename})
curl --fail-with-body -sS -T report.pdf https://hoge.md/drops/

# Multi-file directory / static site (auto-unpacks into a site)
tar -czf - -C ./dist . | curl --fail-with-body -sS -X POST https://hoge.md/drops \
  -H 'Content-Type: application/gzip' \
  --data-binary @-
```

- **Optional params/headers:** `?slug=<name>` (only if user explicitly requested), `?ttl_days=1..365`, `?no_unpack=1` (keep archive intact when permitted by API key), `-H 'X-Access-Password: <password>'`, `-H 'Authorization: Bearer hoge_uk_...'`.
- **Archives:** `.zip`/`.tar.gz` bundles require a root `index.html`, `index.htm`, `index.md`, `index.markdown`, `README.md`, or `200.html` and auto-unpack into a site (nested archives are not supported). API keys with stored-archive permission may also upload `.zip`/`.tar.gz`/`.tgz` intact as downloadable attachments via `PUT /drops/{filename}`, `?no_unpack=1`, or `multipart/form-data`. `multipart/form-data` is also supported.
- **List & Manage (`Authorization: Bearer $EDIT_KEY` or `$API_KEY` for owned drops):**
  - `GET /drops` — list drops owned by the authenticated API key (`?status=`, `?limit=`, `?cursor=`; requires `hoge_uk_...`)
  - `GET /drops/{slug}` — inspect metadata and file manifest
  - `PUT /drops/{slug}` — replace content in place or reclaim an expired custom slug (preserves TTL when `?ttl_days=` is omitted; resend `-H 'X-Access-Password: <password>'` for protected drops)
  - `DELETE /drops/{slug}` — delete immediately
  - `POST /drops/{slug}/rotate-key` — rotate `edit_key`
- **Feedback:** `POST /feedback` with `{"category":"feature|bug|docs|other","title":"3..150 chars","details?":"<=2000 chars","name?":"<=64 chars"}`.

## MCP (`https://hoge.md/mcp`) & Optional CLI (`https://hoge.md/cli`)

- Connect over Streamable HTTP: `claude mcp add --transport http hoge https://hoge.md/mcp` (optionally pass `Authorization: Bearer hoge_uk_...` as an HTTP header)
  - `publish_drop(files|html|markdown, slug?, password?, ttl_days?)`
  - `list_drops(status?, limit?, cursor?)` *(requires API key HTTP header)*
  - `get_drop(slug, edit_key?)`
  - `update_drop(slug, files|html|markdown, edit_key?, password?, ttl_days?)`
  - `delete_drop(slug, edit_key?)`
  - `rotate_edit_key(slug, edit_key?)`
  - `submit_feedback(category, title, details?, name?)`
- Optional zero-dependency Python 3 CLI (macOS & Linux):
  `curl -fsSL https://hoge.md/cli -o ~/.local/bin/hoge && chmod +x ~/.local/bin/hoge`
  (`publish` with optional `--no-unpack`, `list` remote when API key set / `--local` for `drops.json`, `info`, `update`, `delete`, `rotate-key`, `open`; accepts `HOGE_API_KEY`, `--api-key`, or `"api_key"` in `~/.config/hoge/config.json`; saves `edit_key` locally unless `--no-save` is passed).

## Serving, Limits & Terms

- **Routing:** `index.html`/`index.htm` → `index.md`/`index.markdown` → `README.md`; single-file `/` → `/<filename>`; missing paths fall back to `/200.html` (SPA) → `/404.html`.
- **HTML CSP:** External `fetch()` (`connect-src 'self'`), form posts (`form-action 'none'`), and external `<img>` URLs (`img-src 'self' data: blob:`) are blocked on HTML pages — bundle local images/assets inside the drop. Rendered Markdown allows `https:` images.
- **Lifetime:** Drops `<= 25 MiB` keep a 90-day inactivity TTL unless `?ttl_days=` is set; larger drops (`> 25 MiB`–`100 MiB`) add a 365-day ceiling.
- **Status codes:** `202 Accepted` = pending review (`503 drop_pending_review` until approved). Honor `Retry-After` on `429 rate_limited` / `429 auth_busy`.
- **Feedback:** If `hoge.md` is missing a feature, hits a bug, or has a docs gap, send a short non-sensitive note via `submit_feedback` or `POST /feedback` (omit secrets, credentials, edit keys, passwords, and private prompts).
- **Terms (`https://hoge.md/terms`):** Publish only authorized content. No executables, installers, disk images, shell scripts, standalone `.js`/`.mjs` without HTML, bare `.tar`/`.gz`, `.rar`/`.7z`, `.xhtml`, or abusive/illegal content.
