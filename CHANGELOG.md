# Changelog

## v2.3.2

- **`mcp-remote` 0.16.6 → 0.17.2.** Sign-in and connection fixes: a request whose
  response stream ends without an answer now fails instead of hanging, repeated 401s
  under keep-alive no longer open a browser tab each time, the callback server is bound
  before a mid-session sign-in opens the browser, and a refused token refresh is retried
  without a scope. Sign-ins are stored in the same place, so nobody has to sign in again.
- README: a new banner.
- Housekeeping: refreshed dev dependencies. No client code changes.

## v2.3.1

- **Better answers from the hosted service.** Search returns more relevant passages for
  tax questions, and the knowledge base is rebuilt more reliably, so documents stay
  current between refreshes. Both apply to every client automatically.
- **`mcp-remote` 0.15.2 → 0.16.6.** Security fix: the device-code grant now requires
  https (CVE-2026-108716), and credentials no longer follow a redirect to another origin.
  Also: a refresh token is redeemed once after a 401 instead of discarding every stored
  token, the cached registration loads before scopes are compared, and a new
  `--bind-host` option picks the sign-in callback's listen address.
- Tool reference updated for the current hosted tool surface (`get_threshold` takes a
  list of names, `get_doc` returns citation links with `include_citations`, `search`
  filters by `source`) and the readable-text `fetch` output.
- Housekeeping: pnpm 12 and refreshed dev dependencies. No client code changes.

## v2.3.0

- New `ato-mcp doctor`: checks the connection to the hosted endpoint from your machine
  and says whether a sign-in failure comes from the network or the service. It names
  any certificate not issued by a public certificate authority, which is how antivirus
  HTTPS scanning and corporate proxies show up. They can rewrite responses into a form
  MCP clients reject (`InvalidHTTPResponse`, `Invalid character in chunk size`).
- **`mcp-remote` 0.14.2 → 0.15.2.** Sign-in fixes: the callback port is released once
  sign-in finishes, OAuth retries stop after a timeout, discovery state survives the
  callback, and the browser opens for a fresh registration after a stale one is cleared.
  Saved credentials carry over; no new sign-in needed.
- CI now tests Node 22, 24 and 26.

## v2.2.1

- MCP Registry listing moves to the existing domain namespace `au.com.ato-mcp/ato-mcp`
  (the v2.2.0 attempt under `io.github.william-laverty` collided with it). `mcpName` in
  package.json updated to match; no code changes.

## v2.2.0

- **`mcp-remote` 0.1.38 → 0.14.2.** Clears a high-severity `undici` advisory in the
  bundled proxy and picks up stale-registration recovery, SSE reconnect fixes,
  `--protocol auto`, `--device-code` for headless sign-in and `--keep-alive`. Credentials
  now live under `~/.mcp-auth/mcp-remote-v1`, so npm-client users sign in once more after
  upgrading. Remote-endpoint users are unaffected.
- New `ato-mcp version` / `--version` / `-v`.
- The CLI moved to `dist/cli.js`; `dist/index.js` is now a side-effect-free module, so
  importing the package no longer starts the proxy.
- Listed in the official MCP Registry as `io.github.william-laverty/ato-mcp`, covering both
  the remote endpoint and this package.
- Housekeeping: Node 22/24 CI matrix with the smoke test, release-tag guard on publish,
  Dependabot, SECURITY.md, issue forms, and a tool reference brought in line with the
  hosted service.

## v2.1.4

- README: the Claude Code and Gemini CLI install commands now use `--scope user`, so a
  single install makes the server available in every project. No code changes.

## v2.1.3

- README unified across GitHub and npm: `prepack` now copies the root README into the
  package on every publish, so the npm page always matches GitHub. New tagline,
  workflows-first tool section, explicit ATO non-affiliation statement.
- Package description updated to match. No code changes.

## v2.1.0 – v2.1.2

- v2.1.0: license change MIT → **AGPL-3.0-only**. Versions ≤ 2.0.6 remain MIT.
- v2.1.1, v2.1.2: npm page gains the disclaimer and license sections, synced with the
  repo README. No code changes.

## v2.0.1 – v2.0.6

- npm README iterations: standard `npx` config first, then per-client install
  instructions with badges for VS Code, Cursor and the rest. No code changes.
  (v2.0.3 was tagged against the wrong commit and never published.)

## v2.0.0

**Breaking:** token-based auth is gone — the hosted service no longer issues or accepts
`ATO_MCP_TOKEN`.

- Package rebuilt as a branded OAuth stdio proxy: it speaks MCP over stdio to the host and
  proxies to the hosted endpoint via the bundled [`mcp-remote`](https://www.npmjs.com/package/mcp-remote),
  which performs browser sign-in (dynamic client registration + PKCE) and caches/refreshes
  tokens under `~/.mcp-auth`.
- Removed the `onboard` command, `ATO_MCP_TOKEN` env var, and the inlined tool schemas —
  the proxy no longer implements MCP itself, it forwards the whole session.
- New `ATO_MCP_URL` env var to point the proxy at a different hosted endpoint (defaults to
  `https://api.ato-mcp.com.au/mcp`).
- Dependencies: only `mcp-remote`; dropped `@modelcontextprotocol/sdk` and `open`.

## v1.1.6

- npm README: drop the without/with contrast section. No code changes.

## v1.1.5

- npm README rebuilt: benefit-led hero, without/with contrast, per-client
  quick start (Claude Code one-liner + JSON config), example prompts, current
  corpus stats. No code changes.

## v1.1.4

- npm listing: benefit-led description and expanded keywords. No code changes.

## v1.1.3

- **Corpus expansion** (served by the hosted platform; no client code changes):
  34,500+ documents / 286,000+ searchable passages. Legislation now covers the
  **ITAA 1997, ITAA 1936 and the GST Act** (6,468 sections, 2,310 statutory
  definitions including the GST dictionary); **4,900+ public rulings** with
  withdrawn rulings flagged `[Withdrawn]`; citation graph grown to 64,217
  edges; 13 live-verified thresholds (including the FY2026-27 super caps).
  Retrieval quality: passages are embedded with their document/heading context
  and chunked with overlap; search snippets are query-aware.

## v1.1.2

- `serverInfo.version` now reads from `package.json` instead of a hardcoded
  string, so the MCP handshake always reports the released version (#39).
- Invalid/revoked-token (401) errors now include recovery guidance pointing to
  ato-mcp.com.au/account and /onboard; 429s advise retrying; raw validation
  (400) payloads are collapsed into concise human-readable messages (#40).
- `fetch` tool: when the source site blocks automated access, `ato:` and
  `ato-law:` URIs are now served from the stored corpus copy (marked
  `served_from: "corpus"` with `retrieved_at`); other failures raise a tool
  error instead of a silent empty-body success. `stats` no longer returns the
  legacy `data_dir`, `corpus_path`, and `staleness_days` fields (docs updated
  to match the hosted API).

## v1.1.1

- No functional changes. Repository restructure: this repo now contains only the
  open-source client; the hosted platform moved to a private repository. Rebuilt
  and re-published with fresh provenance from the restructured repo; dropped
  stale devDependencies from the package manifest.

## v1.1.0

- **Hosted-only.** The `ato-mcp` client forwards every tool call to
  api.ato-mcp.com.au using `ATO_MCP_TOKEN`. The package has no native runtime
  deps and installs instantly via `npx`.
- **Renamed** the npm package `@ato-mcp/mcp` → `ato-mcp` (unscoped).
- The corpus is maintained privately and served only from the hosted backend.

## 1.0.0 — 2026-06

First public release.

- **Four workflow tools** (`deduction_discovery`, `depreciation_helper`, `bas_prep_checklist`,
  `audit_risk_check`): cited, structure-aware tax workflows for every Australian taxpayer
  shape — 59-category deduction taxonomy, deterministic depreciation schedules, tiered BAS
  checklists, heuristic audit red-flags.
- **Personal facts layer**: 25-field profile captured once via web onboarding
  (magic-link auth), served to agents via `get_user_facts`.
- **Corpus**: 29,000+ docs — ato.gov.au guidance, ITAA 1997 (4,638 sections,
  1,929 statutory definitions), 2,127 typed ATO rulings, 23,267-edge citation graph,
  time-keyed thresholds. Refreshed monthly.
- **Hardening before launch**: citation-resolution fault tolerance (bounded fan-out,
  per-leg survival, explicit degradation notes) and a consolidated backend dispatcher.
- 317 TypeScript tests; authenticated end-to-end production verification.

## 0.4.0 — 2026-06

Hero workflow tools shipped (all four).

## 0.3.0 — 2026-05

Personal-context release: shared tool core refactor, UserFactsSchema + `get_user_facts`,
Next.js onboarding at ato-mcp.com.au, hosted backend, bearer auth.

## 0.2.0 — 2026-05

Wider corpus coverage: ITAA 1997, typed law.ato.gov.au rulings,
`get_definition` / `get_doc_anchors` / `get_threshold` / `fetch`.

## 0.1.0 — 2026-05

Scaffolding: monorepo, initial ATO corpus, MCP server with
`search` / `get_chunks` / `fetch` / `stats`.
