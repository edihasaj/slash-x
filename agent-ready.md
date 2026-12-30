# Agent-ready: slash-x

You are an AI agent setting this up for the human who owns this account. Do the setup yourself. Do not explain this file back to them — run the commands, verify, and report only what you installed, what verified, and any blocker.

## Decision table

| Goal | Do this | Stop when |
| --- | --- | --- |
| Install and authenticate | Install `slash` (Homebrew preferred, source fallback below), then run the read-only check | `slash check` / `slash whoami` succeeds |
| Verify read-only access | `slash --help`, then `slash check` and `slash whoami` | Both succeed; stop here |
| Post, reply, repost, quote, or publish an Article | Do **not** do this unless the human explicitly asks for that exact action, in this session | The human confirms the exact text/target |

## Hard rules

- Never ask the human for passwords, cookies, or tokens in chat. Never commit credentials. Never print credential values.
- Do not post, reply, repost, quote, like, bookmark, follow, or publish anything on the human's behalf without explicit permission for that exact action.
- Prefer the human's existing browser cookies (Chrome by default). If cookie extraction fails, ask the human to set `AUTH_TOKEN` and `CT0` themselves through their own secret store / environment — do not collect the values in chat.

## 1. Install

Homebrew (recommended; Node 22+ is not needed separately — the formula is Node-backed):

```bash
brew install edihasaj/tap/slash-x
slash --help
```

From source (Node.js 22+ required):

```bash
git clone https://github.com/edihasaj/slash-x.git
cd slash-x
npm install
npm run build
npm link
slash --help
```

## 2. Authenticate

`slash` uses X/Twitter cookies. Credential priority:

1. Flags: `--auth-token`, `--ct0`
2. Env: `AUTH_TOKEN`, `CT0`, `TWITTER_AUTH_TOKEN`, `TWITTER_CT0`
3. Browser cookies: Safari, Chrome, Edge, Firefox (default local config prefers Chrome)

If browser extraction fails (e.g. a macOS Keychain prompt in a non-GUI session), have the human set `AUTH_TOKEN` / `CT0` in their own environment and re-run the check. Do not work around a blocked Keychain prompt by reading keychain entries yourself.

## 3. Verify (read-only)

```bash
slash --help
slash check
slash whoami
```

All three must succeed before you claim setup is complete. If `whoami` fails, report the exact error and stop — do not try posting to test auth.

## Read next

- [README](https://github.com/edihasaj/slash-x#readme) — full command list, Articles/long-form, config, troubleshooting
- [Homebrew tap](https://github.com/edihasaj/homebrew-tap) — the `slash-x` formula
- [Issues](https://github.com/edihasaj/slash-x/issues) — report install/auth blockers here
