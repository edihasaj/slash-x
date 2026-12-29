# Changelog


## Unreleased

- Updated the packages that read the x.com page, which clears one high and four medium
  security advisories (`domutils`, `css-what`). Posting IDs are still generated.

## 1.4.4

- Posting responses without an ID now report that creation was not confirmed,
  rather than claiming the tweet was created. This covers tweets, replies,
  quotes, long posts, and the fallback after stale query IDs.
- Added offline posting tests and made them a release requirement.

## 1.4.3

- Housekeeping release: verified the TypeScript build compiles cleanly offline (`npm run build` / `tsc --noEmit`), synced `package-lock.json` to the current version, and ignored stray `.DS_Store` files. No runtime behavior changes.

## 1.4.2

- Fixed posting (tweets, replies, quotes, reposts) silently failing. `x-client-transaction-id` was pinned to `0.2.3`, which could no longer resolve x.com's ondemand chunk URL from the homepage runtime (`OnDemandFileUrlResolutionError`) and fell back to a random `x-client-transaction-id`. x tolerates a bogus txid on reads but silently drops writes (`CreateTweet` returns an empty `tweet_results`), so posts never landed. Bumped to `0.3.1` to restore valid transaction-id generation.
- Added `SLASH_DEBUG=1` diagnostics around transaction-id acquisition so future x runtime changes are one env var away from a clear signal.
- Added `scripts/persist-tokens.mjs` to extract the current Chrome x.com cookies into `~/.profile` (`AUTH_TOKEN`/`CT0`) for headless use where the keychain is unavailable (e.g. an agent running in a Background launchd session).

## 1.4.1

- `slash check` now diagnoses Chrome cookie auth failures on macOS, including cookie DB discovery, `Chrome Safe Storage` Keychain errors, and SSH/tmux session hints.
- Documented the SSH/tmux workaround for Chrome Keychain access.

## 1.4.0

- Added `slash repost <id-or-url>` (alias `slash retweet`) to repost a tweet via the `CreateRetweet` mutation, with `--undo` to remove an existing repost (`DeleteRetweet`).
- Added `slash quote <id-or-url> <text>` for quote-tweets — posts a new tweet with the target appended as `attachment_url` so X renders the embedded quote card. Supports `--media`.
- `client.tweet()` now accepts an optional `{ attachmentUrl }` to drive quote-tweets.

## 1.3.0

- Homebrew formula no longer declares `depends_on "node"`. The release tarball already bundles its own `node_modules`, and the `slash` wrapper now runs whatever `node` is on your PATH (e.g. an nvm-managed runtime). Installing slash-x no longer pulls a second Node runtime onto the machine, avoiding native-module ABI clashes with other toolchains.
- Docs: added the slash-x logo and documented `slash article`, `slash articles`, and `slash long` in the README.

## 1.2.0

- Added `slash article` for publishing real X Articles (Premium+). Drives the four-step `ArticleEntityDraftCreate` → `ArticleEntityUpdateTitle` → `ArticleEntityUpdateContent` → `ArticleEntityPublish` pipeline against x.com's GraphQL endpoints, with `--title`, `--visibility`, `--conversation`, `--draft`, and `--dry-run` flags.
- Added `slash articles [user]` for listing a user's published X Articles (defaults to the current user). Uses the existing `UserArticlesTweets` query and reuses the standard timeline renderer.
- `slash user-tweets` now enables `withArticlePlainText` / `withArticleRichContentState` so article tweets surface their title and rich body inline instead of appearing as empty entries.
- Added a markdown → Draft.js content_state converter (`src/lib/markdown-to-draftjs.ts`) supporting paragraphs, `#`/`##`/`###` headings, `>` blockquotes, and `-`/`1.` lists; also strips YAML frontmatter and auto-extracts a title from the first `# heading` when one isn't passed.
- Renamed the v1.1.0 `slash article` (CreateNoteTweet long post) to `slash long` / `slash post long`, since `article` is now the rich Article path.
- Added a new `TwitterClientArticles` mixin and corresponding query IDs / features so the existing query-id refresh keeps the article mutations in sync with x.com bundles.

## 1.1.0

- Added `slash article` (and `slash post article`) for posting long-form X articles via the `CreateNoteTweet` GraphQL mutation. Premium subscribers can post up to 25,000 characters, with `--file` for reading the body from disk and `--media` for attaching a lead image.
- `createTweet` mutation caller is parameterized by operation name; response parser handles both `create_tweet` and `notetweet_create` result branches.
- `CreateNoteTweet` queryId added to discovery list and fallback table, so cache refresh keeps it in sync with x.com client bundles.

## 1.0.0

First stable release. Drops the `-local.*` pre-release line; future versions follow standard semver from here.

- TypeScript source tree under `src/`; `tsc` emits `dist/`. `dist/` is the built artifact, source-of-truth lives in `src/`.
- Reorganized internals: `twitter-client-*` consolidated into `src/twitter/` (prefix dropped), runtime helpers in `src/runtime/`, JSON data in `src/data/`, ID extractors in `src/lib/extract/`.
- Added `slash post tweet|reply` namespace; flat `slash tweet` / `slash reply` retained as aliases.
- Flipped `slash news` → `slash trending` as primary; `news` kept as alias.
- `slash --version` now prefixes "slash-x" for parity with `brew test`.
- Reworked `slash --help` with section groups (Writing/Reading/Discovery/Feeds/Users/Lists/Account/Maintenance) and updated banner.
- Homebrew formula installable via `brew install edihasaj/tap/slash-x`. Release workflow builds runtime tarball (with bundled prod `node_modules`) and publishes to `edihasaj/homebrew-tap` on tag.
- Fixed `slash lists` and `slash list-timeline`: accept partial-success responses where X returns 200 with field-level errors on `default_banner_media_results.result`. Owner `screen_name`/`name` now read from new `user.core` path with `legacy` fallback.

## 0.8.0-local.1

- Rebranded project metadata and docs for Edi's local `slash` CLI.
- Vendored and patched the browser cookie helper under a local package name.
- Prefer Chrome cookies through local config.
- Remove old upstream changelog/provenance noise from user-facing docs.

## 0.8.0-local.0

- Recovered working local X/Twitter CLI runtime.
- Renamed command to `slash`.
- Added local config/cache/env names under `slash-x` / `SLASH_*`.
- Linked the CLI for local use.
