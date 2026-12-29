# Changelog

## 0.8.2 - 2026-12-30

Skill resynced from [`dodopayments/skills`](https://github.com/dodopayments/skills) at `8b7e38b`.

### Changed

- **Brand guidance** ([dodopayments/skills#40](https://github.com/dodopayments/skills/pull/40), thanks to @batmanscode). A new section in the products reference explains how to choose the brand before the first sale: the brand sets the name and logo at checkout and the text on the customer's bank statement, and a subscription keeps the brand it started with. The go-live checklist has a matching item.

## 0.8.1 - 2026-12-30

Skill resynced from [`dodopayments/skills`](https://github.com/dodopayments/skills) at `43f87d3`.

### Changed

- **License key guidance** ([dodopayments/skills#75](https://github.com/dodopayments/skills/pull/75)). A new section says what a license response proves: responses are unsigned, so a check inside an app on the customer's device is a deterrent, not proof of purchase. It describes the server-side pattern for apps that need more. The sample now checks the product on activation, rejects a last-validated date in the future, ignores `DODO_PAYMENTS_BASE_URL`, and keeps the stored license after a server error. If you built a license check from an earlier version, compare it with the new sample.
- **SDK 2.67.0** ([dodopayments/skills#63](https://github.com/dodopayments/skills/pull/63)): the webhook reference lists 60 event types (was 48), and the adapter reference adds React Router, the checkout options and the webhook handler names.

## 0.8.0 - 2026-11-09

One MCP server and one skill. Before this release the 18 skill descriptions (about 1.6k tokens) and two servers' tool lists loaded into every session. Now a session loads one short skill description and one tool list.

### Changed

- **One MCP server, `dodopayments`**, at `https://mcp.dodopayments.com/mcp` (Streamable HTTP). It replaces `dodopayments-api` (same URL) and `dodo-knowledge`. Tools: `search_docs` (guide search), `read_docs_page` (a docs page as markdown), `search` (SDK and API method search), `execute` (runs TypeScript SDK code against the signed-in account, in a sandbox) and `feedback` (sends a note to Dodo, with emails, IDs and keys removed first). Server change: [dodopayments/dodopayments-typescript#418](https://github.com/dodopayments/dodopayments-typescript/pull/418) and [#419](https://github.com/dodopayments/dodopayments-typescript/pull/419).
- **One skill, `dodo-payments`**: a `SKILL.md` index of about 130 lines plus 17 reference files loaded on demand (checkout, mobile-checkout, subscriptions, webhooks, usage-billing, credits, license-keys, products, discounts, localized-pricing, customers, refunds-disputes, framework-adapters, better-auth, billing-sdk, testing-go-live, mcp). Source: `dodo-payments/dodo-payments` in [dodopayments/skills](https://github.com/dodopayments/skills), merged in [#42](https://github.com/dodopayments/skills/pull/42) and [#44](https://github.com/dodopayments/skills/pull/44).
- **Sign-in starts when the server is added or connected.** The server returns 401 until the client signs in: `/mcp` in Claude Code, `codex mcp login dodopayments`, `opencode mcp auth dodopayments`, `muse mcp login dodopayments`, `devin mcp login dodopayments`, or `/mcp` in Antigravity and Junie.
- Clients that cannot sign in (grok.com custom connectors, the xAI Responses API, similar connectors) can use `https://mcp.dodopayments.com/mcp?auth=optional`. Then `search_docs`, `read_docs_page` and `search` work without an account, and `execute` and `feedback` return 401.
- `DODO_DISABLE_API_MCP=1` skips registering `dodopayments` in the OpenCode plugin.

### Removed

- The plugin no longer registers `dodopayments-api` or `dodo-knowledge`. `knowledge.dodopayments.com/mcp` still exists as a docs-only server with no account, but is not part of the plugin.
- The 18 skills: `dodo-best-practices`, `dodo-mcp-usage`, `framework-adapters`, `testing-and-go-live`, `checkout-integration`, `subscription-integration`, `mobile-checkout`, `webhook-integration`, `credit-based-billing`, `usage-based-billing`, `license-keys`, `product-catalog-management`, `discounts-and-promotions`, `localized-pricing`, `customer-management`, `refunds-and-disputes`, `billing-sdk`, `better-auth-integration`.
- `DODO_DISABLE_KNOWLEDGE_MCP` is still accepted and does nothing.

### Migration

- The rename from `dodopayments-api` to `dodopayments` makes some clients ask you to sign in again. Use the commands above. Revoke old access in the dashboard under **Settings > Connected Apps**.
- If you added `dodo-knowledge` by hand, remove it, or you get duplicate docs results.
- If you disabled `dodopayments-api` in your own config, rename that key to `dodopayments`.

## 0.7.0 - 2026-11-02

The API MCP server now signs in through the Dodo Payments authorization server at `auth.dodopayments.com`. The endpoint (`https://mcp.dodopayments.com/mcp`) and every client MCP config stay the same.

### Changed

- **Sign-in is a Dodo Payments consent page.** The first `dodopayments-api` tool call opens it: pick the business, mode and permissions. No step asks for an API key. Review or revoke access in the dashboard under **Settings > Connected Apps**. The README (new [Sign-in and access](./README.md#sign-in-and-access) section), the OpenCode README and the `dodo-mcp-usage` skill describe the flow.
- **Dodo CLI sign-in.** The README, `testing-and-go-live` and the webhook local-testing reference use `npm i -g dodopayments-cli@3.7.0`, then `dodo login` (browser) or `dodo login --device` (SSH), `dodo whoami` and `dodo logout all`. They no longer tell you to paste an API key into `dodo login`.
- `dodo-mcp-usage` names the API server tools (`search_docs`, `execute`), adds Cursor, Codex `config.toml` and OpenCode setup lines, ties the mode and least-privilege rules to the consent page, and explains permission errors.
- OpenAI `publication.release_notes` in `plugin.json` describe the new sign-in.

### Removed

- **Local stdio API server setups** (`npx dodopayments-mcp` with `DODO_PAYMENTS_API_KEY`) from the README, the OpenCode README and `dodo-mcp-usage`. Every documented config uses the remote OAuth server.
- **Claude Code `userConfig`** (`dodo_api_key`, `dodo_webhook_key`, `dodo_environment`). Only the removed stdio setup read these values, so **Configure options** in Claude Code no longer asks for an API key.

The skill edits are made in the vendored `skills/` copy and upstream in [dodopayments/skills#39](https://github.com/dodopayments/skills/pull/39), so that the weekly sync keeps them.

## 0.6.5 - 2026-10-09

### Fixed

- Removed `extensions["com.openai"].review.test_cases`. The OpenAI portal rejects plugin-level test cases when a plugin bundles more than one MCP server ("Plugin-level test_cases require exactly one MCP server"), and this plugin ships two. The review test cases are entered in the portal instead. The demo recording, commerce declaration and release notes are unchanged.
- OpenAI `brandColor` is now `#6E8E0C`, a darker lime with 3.8:1 contrast against white; the portal requires at least 2:1 and rejected `#C6FE1E`. The brand lime moves to `brandColorDark`.

## 0.6.4 - 2026-10-08

### Added

- **ChatGPT and Codex plugin directory metadata** in `plugin.json` under `extensions["com.openai"]`, which the OpenAI submission portal imports from the uploaded ZIP: website, support, privacy policy and terms URLs, capabilities, brand color, the five positive and three negative review test cases, the reviewer demo recording, and release notes.
- PNG icon (`assets/icon.png`, 512px) and logo (`assets/logo.png`, 1024px), rendered from `assets/icon.svg`. The OpenAI portal does not accept the SVG as an app icon.

### Changed

- OpenAI `shortDescription` shortened to "Payments and billing for apps"; the portal limits the subtitle to 30 characters.
- OpenAI `longDescription` reworded to describe what the skills and the MCP server actually do. The portal flagged the old wording for promising more than the plugin supports.

## 0.6.3 - 2026-10-08

### Fixed

- `refunds-and-disputes` no longer links `../webhook-integration/`, which breaks when the skill is installed on its own; it names the skill instead ([dodopayments/skills#31](https://github.com/dodopayments/skills/pull/31)). Clears the last github/awesome-copilot intake lint failure.

## 0.6.2 - 2026-10-08

Skills resynced from [`dodopayments/skills`](https://github.com/dodopayments/skills) at `d243b0d`.

### Changed

- **Every `SKILL.md` is now within the Agent Skills 500-line limit** ([dodopayments/skills#28](https://github.com/dodopayments/skills/pull/28)). Long sections of nine skills (per-framework adapters, mobile platforms, server examples, the webhook event catalog and others) moved verbatim into each skill's `references/` folder, linked from the skill, so agents load the detail only when a task needs it. Pointers that said "above"/"below" now link the reference file instead ([dodopayments/skills#30](https://github.com/dodopayments/skills/pull/30)). This also unblocks the github/awesome-copilot intake lint.
- Copilot CLI install docs use the marketplace flow (`copilot plugin marketplace add` then `install dodopayments@dodopayments`); direct repo installs are deprecated.

## 0.6.1 - 2026-10-08

Skills resynced from [`dodopayments/skills`](https://github.com/dodopayments/skills) at `4594089`, which carries an audit of every skill against the current docs and SDK, and adds an eighteenth skill.

### Fixed

- **Broken examples** ([dodopayments/skills#13](https://github.com/dodopayments/skills/pull/13)): Express adapter body parsing, SvelteKit and Convex exports, renewal-failure and UPI test credentials, per-mode API keys, public license-key client construction, auto-fulfilled license events (`entitlement_grant.created`), numeric usage-meter properties, and the BillingSDK `Plan` shape.
- **Stale and unsafe guidance** ([dodopayments/skills#14](https://github.com/dodopayments/skills/pull/14)): customer-portal routes resolve the customer from the signed-in session (was an IDOR); secret-key SDK calls split from browser redirects; subscription `past_due`/`paused` states and pause/resume; full webhook catalog and 30s timeout; correct checkout return-URL params; native PPP and Adaptive Currency; 10-day dispute window and per-item partial-refund revocation; license offline grace limited to connection errors; official iOS/Android checkout SDKs.

### Added

- **`dodo-mcp-usage` skill** ([dodopayments/skills#17](https://github.com/dodopayments/skills/pull/17)): when to use `dodo-knowledge` vs `dodopayments-api`, test-mode-first and confirm-before-live-write rules, auth and client setup, troubleshooting.

### Changed

- **Every skill description now says what and when** ([dodopayments/skills#17](https://github.com/dodopayments/skills/pull/17)), so agents pick the right skill from the description alone.
- Partial refunds revoke exactly the items with nothing left to refund (read from payment line items); license grant webhooks apply only when newer, so out-of-order delivery cannot revive a revoked key.
- The `best-practices` → `dodo-best-practices` vendoring transform is removed: upstream renamed the directory (dodopayments/skills#7).

## 0.6.0 - 2026-10-08

Extends the plugin to Grok, Meta Muse Code, Antigravity, Junie and a long tail of other assistants, and removes the `mcp-remote` bridge everywhere.

### Added

- **Meta Muse Code** via a generated `.muse-plugin/plugin.json` (root and Codex/Muse bundle) listing every declared skill and both MCP servers. Install with `muse plugins marketplace add` — see [docs/clients/muse.md](./docs/clients/muse.md).
- **Google Antigravity** via a generated, self-contained `providers/antigravity/` bundle. Its manifest schema is closed (`name`/`description` only) and its MCP config requires `serverUrl`, so it cannot share the root manifest.
- **JetBrains Junie** via a generated `providers/junie/` bundle (`extension.json`, `skills/`, `mcp/.mcp.json`).
- **Grok** documentation: Grok Build loads this repo unchanged (root `plugin.json`, `skills/`, `.mcp.json`, `.claude-plugin/marketplace.json`); grok.com custom connector and the xAI API `mcp` tool are documented in [docs/clients/grok.md](./docs/clients/grok.md).
- **More clients**: install instructions for Copilot CLI, Qwen Code, Devin, Goose, Factory Droid, Augment, OpenHands/OpenClaw/Hermes, Cline, Kilo, Amp, Kimi, Zed, and MCP-only assistants in [docs/clients/more-clients.md](./docs/clients/more-clients.md). The README now opens with a support matrix.
- **Conformance gates** for every new artifact: Muse skill list equals the declared set and every path resolves; Antigravity/Junie manifests use only their allowed keys; every per-client MCP config points at exactly the canonical endpoints; every generated manifest reports the canonical version; no manifest hard-codes a skill count as a word.

### Changed

- **`.mcp.json` dials both servers natively** (`"type": "http"`) instead of through `npx -y mcp-remote`. This removes the Node dependency and lets each client run OAuth itself. Verified: Claude Code 2.1.282 (plugin dir) and cursor-agent 2026.08.04 connect `dodo-knowledge` and report `dodopayments-api` as needing authentication; Codex 0.159.3 installs v0.6.0 with 17 skills and both servers native. `conformance.mjs` fails if `mcp-remote` returns.
- **OpenCode plugin uses `type: "remote"`** for both servers. Verified on OpenCode 1.18.34; sign in with `opencode mcp auth dodopayments-api`.
- **Gemini CLI loads the skills.** Gemini auto-discovers `skills/` next to `gemini-extension.json`; the manifest no longer claims otherwise. Verified on Gemini CLI 0.63.0: 17 skills, 2 MCP servers.
- Skill counts are interpolated from `.skills-source.json` instead of hard-coded.
- `package.json` description updated; the npm package now also ships the canonical `mcp.json`.
- Maintainer docs describe npm Trusted Publishing instead of the removed `NPM_TOKEN`.

## 0.5.1 - 2026-08-24

### Changed

- npm publishing moved to Trusted Publishing (OIDC); the `NPM_TOKEN` secret is gone and releases carry provenance (#15, #16).
- Generated artifacts resynced to 0.5.1 (#17).
- Dependabot keeps pinned GitHub Actions current (#18).

## 0.5.0 - 2026-08-07

Adopts the [Agent Plugins 1.0.0](https://agent-plugins.org/specification) specification and makes every provider-specific manifest a generated artifact of one canonical source. Two defects found during the migration were already shipping.

### Fixed

- **The documented Cursor install shipped zero working skills.** `skills/` was seventeen symlinks into the `skills-src` git submodule, and distribution is a plain `git clone`, which does not fetch submodules. A bare clone of `0.4.0` yields 0 resolvable `SKILL.md` files and 17 dangling symlinks. Skills are now vendored as real files: the same clone yields 17 and 0. **If you installed Cursor from a clone before 0.5.0, re-clone.**
- **The OpenCode package shipped skills nothing could discover.** OpenCode scans six fixed locations, none inside an installed package, so users got MCP servers and no skills. `skills.paths` in your own `opencode.json` is now documented and verified; see the [package README](./opencode-plugin/README.md). Setting `config.skills` from the plugin's `config` hook is not a substitute — the skill index is built before `config` hooks run. The plugin module also exports nothing but its default function: OpenCode's loader throws `Plugin export is not a function` on any non-function named export and silently skips the whole plugin, MCP servers included.
- **`enabled` was not a legal key in a spec `mcp.json`.** The Agent Plugins server union is closed (`additionalProperties: false`), so a stray key silently skips the entire server entry. Copying `.mcp.json` verbatim would have disabled both servers. `enabled` now exists only in the generated legacy `.mcp.json`, which Claude Code and Cursor still read.

### Added

- **Root `plugin.json` and `mcp.json`**, conforming to Agent Plugins 1.0.0. Verified on Codex 0.147.0: seventeen skills, two MCP servers, with `PLUGIN_ROOT`/`PLUGIN_DATA` injected per spec. Cursor 3.14.27 also recognises the spec directly — its agent host carries both schema URLs and the spec's `name` regex. VS Code 1.125.1 does **not**: the `agent-plugins.org` string appears nowhere in its bundle, and it loads this repo through the generated `.claude-plugin/plugin.json` and `.mcp.json` instead. That works, and is why the compatibility manifests are still generated.
- **Kiro support** via the `dev.kiro` extension namespace in `plugin.json`, which is what the spec's reverse-domain namespaces are for.
- **Gemini CLI support** via a generated `gemini-extension.json` — **MCP servers only**. Gemini has no agent-skill primitive, so the seventeen skills are not available there and both the manifest description and the README say so rather than implying parity.
- **`scripts/conformance.mjs`**, a spec validator. The specification ships none and its failure semantics are silent, so this asserts the expected skill set explicitly (from `.skills-source.json`) rather than trusting that a passing install means a working one.
- **`Verify` workflow** running artifact-drift and conformance checks on every pull request, not only on release, plus live JSON Schema validation against the published schemas.
- **`sync-skills` workflow** re-syncing `skills/` from upstream weekly and opening a pull request, so staleness is visible instead of silent.
- **`.skills-source.json`** recording upstream provenance, the declared skill set, and any local transforms.

### Changed

- **`plugin.json` is now the version source of truth**, replacing `.claude-plugin/plugin.json`. Every provider manifest is generated from it.
- **Three scripts collapse into one.** `scripts/build.mjs` (with `--check`) replaces `sync-manifests.mjs`, `bundle-codex-plugin.mjs`, and `build-skills-for-npm.mjs`.
- **The `skills-src` submodule is gone.** Skills are vendored; upstream remains the content owner via the sync workflow.
- **`npm pack` no longer mutates the working tree.** The `prepack`/`postpack` + `git checkout skills/` dance is removed.
- **Codex `interface` metadata moved into `extensions["com.openai"]`**, which is what the spec's extension namespaces are for.
- **`skills/best-practices` renamed to `skills/dodo-best-practices`** to match its frontmatter `name`, since the spec keys skills by directory. The user-visible skill name is unchanged. Recorded as a declared transform in `.skills-source.json`, and fixed at the source in [dodopayments/skills#7](https://github.com/dodopayments/skills/pull/7) so the transform can eventually be dropped.
- **MCP servers now use native `streamable-http`** in `mcp.json` instead of wrapping remote endpoints in the `npx mcp-remote` stdio bridge. Both endpoints serve Streamable HTTP directly, and `dodopayments-api` advertises standard OAuth discovery, so clients broker auth themselves. This removes an `npx` subprocess and its cold start per server, per session. On Codex the shim actually hid the auth model — servers reported `Auth: Unsupported` through `mcp-remote` but report `Not logged in` natively, with `codex mcp login` available. The generated `.mcp.json` that Claude Code and Cursor read still uses the `mcp-remote` bridge, derived from the same URLs so the two cannot drift. The OpenCode plugin also keeps the bridge — its config shape is OpenCode's own, so it is hand-written rather than generated — but now points at the same canonical endpoints, and `scripts/conformance.mjs` fails the build if that ever stops being true.

### Notes

`plugins/dodopayments/` and `.codex-plugin/` are retained, deliberately.

Codex reads the root manifest natively and the generated bundle is now valid in both formats. Deleting it is verified to work — with `source.path: "."` and the bundle removed entirely, Codex 0.147.0 installs seventeen skills and two MCP servers. It is still the wrong move today:

- Root `plugin.json` support ([openai/codex#35105](https://github.com/openai/codex/pull/35105)) first shipped stable in **0.146.0 on 2026-07-29**, one release cycle before this changelog entry.
- A self-referencing marketplace `source.path` was **never** accepted before **0.142.0** ([openai/codex#28771](https://github.com/openai/codex/pull/28771)); both `"."` and `"./"` were rejected outright before it.
- Codex auto-updates only managed installs. Standard `npm`/`brew` installs require an explicit upgrade, and upstream documents no minimum-supported-version policy.

So the bundle is what keeps the plugin working for anyone who has not updated in the last couple of weeks. It stays until 0.146+ adoption is safe to assume, and even then the `source.path` change and the directory deletion must land in separate releases, because users who ran `codex plugin marketplace add` hold a cached manifest and need `codex plugin marketplace upgrade`.

## 0.4.0 - 2026-08-01

### Added

- **Nine new agent skills**, bringing the bundle from eight to seventeen: `framework-adapters`, `product-catalog-management`, `customer-management`, `refunds-and-disputes`, `discounts-and-promotions`, `localized-pricing`, `mobile-checkout`, `testing-and-go-live`, `better-auth-integration`. Symlinked in `skills/` and materialized into `plugins/dodopayments/skills/` by the existing bundler.

### Changed

- **`skills-src` submodule bumped** to pick up [dodopayments/skills#6](https://github.com/dodopayments/skills/pull/6), which rewrote all eight existing skills against the current API and added the nine above.
- **README** now lists all seventeen skills grouped by task, and the version badge (stale at `0.2.0`) tracks the canonical manifest version again.
- **Codex marketplace listing** (`.codex-plugin/plugin.json` `longDescription`) and the **npm package README** (`opencode-plugin/README.md`) no longer advertise "eight skills"; both now describe the seventeen shipped.

### Fixed

Carried in from the skills submodule — these were shipping broken guidance to agents:

- **`api.dodopayments.com` has no DNS record.** The base URL in `best-practices` was unreachable; corrected to `live.dodopayments.com` / `test.dodopayments.com`.
- **Webhook signature verification could never succeed.** Hand-rolled HMAC in four languages signed `timestamp.payload`, omitting `webhook-id`. Dodo follows the Standard Webhooks spec (`webhook-id.webhook-timestamp.body`). Replaced with `client.webhooks.unwrap()` / the `standardwebhooks` library.
- **Wrong SDK surface**: `customers.createPortalSession()` does not exist, deprecated `payments.create()` was taught for new integrations, `sk_test_`/`sk_live_` key prefixes are Stripe's format (Dodo issues `dodo_test_`/`dodo_live_`), and a nonexistent "publishable key" invited leaking a secret key client-side.
- **Unsafe payment logic**: `dispute.accepted` was treated as a win that restored customer access (it means the merchant conceded), and subscription cancellation revoked every license key a customer owned, including keys for unrelated products.
- **Access control that silently no-opped**: `licenseKeys.update()` was sent a nonexistent `status` field instead of `disabled`, and subscription webhook handlers read `data.customer_id` where the payload nests the customer — passing `undefined` to every grant and revoke call.
- **Framework adapter examples**: `@dodopayments/express` exports `checkoutHandler`, not `Checkout`; `@dodopayments/fastify` returns `{ getHandler, postHandler }` rather than a callable; `@dodopayments/nuxt` auto-imports its handlers and exports only the Nuxt module from its root. `environment` was passed unnarrowed in every adapter, which does not type-check against the SDK's literal union.
- **Non-TypeScript examples**: the Go webhook handler called a nonexistent `option.WithEnvironment` and used the wrong `Unwrap` signature; the Python client was constructed with an unnarrowed env var that raises `ValueError` at startup; the Go quick-start called `os.Getenv` without importing `os`.
- **CLI documentation**: `dodo wh listen` was described as a tunnel that prints a public URL (it is an outbound relay that prints none), and `dodo wh trigger` payloads were not documented as unsigned — contradicting the adjacent instruction to always verify signatures.

### Enforcement

The submodule now carries CI that compiles every published example against the real SDKs, so the corrections above cannot silently regress: 217 TypeScript blocks (including the `@dodopayments/*` adapters), Go via `go build` against `dodopayments-go`, and Python via pyright. Structural rules cover hostnames, key prefixes, hand-rolled webhook HMAC, and manifest/README/frontmatter agreement.

## 0.3.3 - 2026-05-08

### Added

- **Per-MCP enable/disable toggles for OpenCode.** The npm plugin now reads two environment variables before registering each MCP:
  - `DODO_DISABLE_API_MCP=1` skips registering `dodopayments-api`.
  - `DODO_DISABLE_KNOWLEDGE_MCP=1` skips registering `dodo-knowledge`.

  Truthy values: `1`, `true`, `yes`, `on` (case-insensitive). Both unset = both registered (prior default behavior preserved). Env vars chosen over an `opencode.json` config block because OpenCode's top-level config schema is strict and rejects unknown keys ([anomalyco/opencode#9161](https://github.com/anomalyco/opencode/issues/9161)).
- **Explicit `"enabled": true` on every MCP entry in `.mcp.json`** (Claude Code / Codex / Cursor bundle). Gives users a clear field to flip to `false` in their own override `.mcp.json` to disable an individual server. This is the supported path until per-MCP plugin toggles land upstream ([anthropics/claude-code#27105](https://github.com/anthropics/claude-code/issues/27105), [#46373](https://github.com/anthropics/claude-code/issues/46373), [#50826](https://github.com/anthropics/claude-code/issues/50826)).
- **README sections** documenting the new toggles for all four clients (Claude Code, Codex CLI, Cursor, OpenCode), plus an env-var table in `opencode-plugin/README.md`.

## 0.3.2 - 2026-05-08

### Fixed

- **Codex CLI plugin still didn't appear in `/plugins` after 0.3.1.** ([#4](https://github.com/dodopayments/dodo-agent-plugin/issues/4)) The 0.3.1 marketplace pointed the plugin source at `path: "./"`. Codex's [`resolve_local_plugin_source_path`](https://github.com/openai/codex/blob/main/codex-rs/core-plugins/src/marketplace.rs) rejects this — after stripping the `./` prefix, the remainder is empty and the plugin is silently dropped (warn-logged, then skipped). The plugin must live in a non-empty subdirectory.
- **Plugin manifest paths missing the required `./` prefix.** Codex's [`resolve_manifest_path`](https://github.com/openai/codex/blob/main/codex-rs/core-plugins/src/manifest.rs) silently drops `skills` and `mcpServers` paths that don't start with `./`. The repo's `.codex-plugin/plugin.json` had `"skills": "skills/"` and `"mcpServers": ".mcp.json"`, both ignored by Codex.
- **`skills/` symlinks were dangling in Codex's clone.** `codex plugin marketplace add` does a plain `git clone` (no `--recurse-submodules`), so the existing `skills/` symlinks pointing into the empty `skills-src/` submodule resolved to nothing. Even with the marketplace fixed, no skills would have loaded.

### Added

- **`plugins/dodopayments/`** — self-contained Codex plugin bundle with real (non-symlink, non-submodule) files. Contains `.codex-plugin/plugin.json` with proper `./` paths, `.mcp.json`, and all eight `SKILL.md` files copied from `skills-src/`. This subdirectory is what `.agents/plugins/marketplace.json` now points at, and it's what Codex actually loads.
- **`scripts/bundle-codex-plugin.mjs`** — generates `plugins/dodopayments/` from canonical sources (`.codex-plugin/plugin.json`, `.mcp.json`, `skills-src/dodo-payments/`). Supports `--check` for CI drift detection. Wired into `scripts/sync-manifests.mjs` so version bumps and bundle refreshes happen together.

### Changed

- **`.agents/plugins/marketplace.json`**: source path moved from `./` to `./plugins/dodopayments`.
- **`.codex-plugin/plugin.json`** (root): `skills` and `mcpServers` paths now use the required `./` prefix.
- **`scripts/sync-manifests.mjs`**: now runs `bundle-codex-plugin.mjs` after the version sync, so the bundle stays in lockstep with the canonical manifests.

### Migration

If you ran `codex plugin marketplace add dodopayments/dodo-agent-plugin` before this release and the plugin did not appear in `/plugins`, refresh the marketplace cache:

```bash
codex plugin marketplace upgrade dodopayments
```

If the plugin still doesn't show up after upgrading, remove and re-add the marketplace:

```bash
codex plugin marketplace remove dodopayments
codex plugin marketplace add dodopayments/dodo-agent-plugin
```

Then open `codex`, run `/plugins`, switch to the **Dodo Payments** marketplace, and install the **dodopayments** plugin.

## 0.3.1 - 2026-05-08

### Fixed

- **Codex CLI install was broken on two levels.** ([#4](https://github.com/dodopayments/dodo-agent-plugin/issues/4))
    1. The README told users to run `codex plugin install dodopayments@dodopayments`, which is not a real Codex subcommand. Codex CLI 0.129+ only exposes `codex plugin marketplace {add,upgrade,remove}`; actual plugin installation happens via the `/plugins` slash command inside the Codex TUI.
    2. After `codex plugin marketplace add` succeeded, the plugin still did not appear in `/plugins`. The repo only shipped a Claude-Code-style manifest at `.claude-plugin/marketplace.json`. Codex prefers `.agents/plugins/marketplace.json` with its own schema (object-form `source`, required `policy` and `category` fields). The Claude-Code-shaped manifest was not a valid alternate layout for our split (`.codex-plugin/plugin.json` lives in a separate directory from `.claude-plugin/`).

### Added

- **`.agents/plugins/marketplace.json`** — canonical Codex marketplace manifest pointing the `dodopayments` plugin at the repo root, where `.codex-plugin/plugin.json` already lives. Schema follows the official Codex spec with `policy.installation: AVAILABLE`, `policy.authentication: ON_INSTALL`, and `category: Developer Tools`.

### Changed

- **README Codex section** rewritten to reflect the actual two-step install flow (`codex plugin marketplace add` from the shell, then `/plugins` from inside the TUI). Includes a `codex plugin marketplace upgrade dodopayments` hint for users who registered the marketplace before this fix.

### Migration

If you ran `codex plugin marketplace add dodopayments/dodo-agent-plugin` before this release and the plugin did not appear in `/plugins`, refresh the marketplace cache:

```bash
codex plugin marketplace upgrade dodopayments
```

Then open `codex`, run `/plugins`, switch to the **Dodo Payments** marketplace, and install the **dodopayments** plugin.

## 0.3.0 - 2026-04-23

### Changed

- **OpenCode: MCP servers now register automatically.** `@dodopayments/opencode-plugin` no longer requires users to paste an `mcp: { ... }` block into their `opencode.json`. The plugin now implements OpenCode's `config` plugin hook and injects `dodopayments-api` and `dodo-knowledge` into the runtime config on load. Install reduces to:

    ```jsonc
    { "plugin": ["@dodopayments/opencode-plugin"] }
    ```

    This brings OpenCode to parity with the Claude Code, Codex, and Cursor installs, all of which already auto-register MCPs.

- **User-declared MCPs win.** Registration uses nullish-assign (`??=`), so if a user declares their own entry for `dodopayments-api` or `dodo-knowledge` in `opencode.json`, their entry is preserved. This is the documented way to swap the default remote OAuth server for the local stdio `dodopayments-mcp` with a self-provided API key.

### Removed

- **Root `opencode.json`** has been removed from the repository and from the npm `files[]` array. It previously shipped as a reference snippet; the plugin's `config` hook supersedes it. Install instructions live in `README.md`.
- **`translateMcpToOpencode` translation** in `scripts/sync-manifests.mjs`. The script no longer reads `.mcp.json` or writes `opencode.json` - it now only propagates the canonical version across the four plugin manifests and the npm `package.json`.

### Migration

If you were using a prior version with the manual `mcp: { ... }` block in your `opencode.json`, you can remove that block. No other changes required. If you were using a customized `mcp.dodopayments-api` entry (e.g. pointing at the local stdio server), keep it - your entry takes precedence.

## 0.2.0 - 2026-04-23

### Renamed

- **Repository renamed from `dodo-claude-plugin` to `dodo-agent-plugin`** to reflect that this plugin now serves four AI coding agents (Claude Code, Codex, Cursor, OpenCode), not just Claude Code.
- **GitHub's automatic redirect keeps the old URL working**, but the new URL is canonical.
- **If you installed via `claude plugins marketplace add dodopayments/dodo-claude-plugin`**, re-add with the new URL when convenient: `claude plugins marketplace add dodopayments/dodo-agent-plugin`. Existing installations keep working via the redirect; no urgent action required.

### Added

- **Codex CLI support** via new `.codex-plugin/plugin.json` manifest. Install with `codex plugin marketplace add dodopayments/dodo-agent-plugin`. Codex also natively reads the existing `.claude-plugin/marketplace.json`, so this repo serves both editors from one marketplace file.
- **Cursor support** via new `.cursor-plugin/plugin.json` manifest. Cursor auto-discovers the bundled skills from `.claude/skills/` (Claude Code compatibility) and reads `.mcp.json` as-is.
- **OpenCode support** via new npm package [`@dodopayments/opencode-plugin`](https://www.npmjs.com/package/@dodopayments/opencode-plugin). Install by adding to `opencode.json` - see README for the config snippet.
- `opencode.json` reference config - users paste it into their own config.
- `opencode-plugin/` - OpenCode plugin entry point (`index.js` registers no runtime hooks; the package's value is the bundled `skills/` and documented MCP server snippets).
- `scripts/sync-manifests.mjs` - single command that keeps version numbers in sync across all four manifests and regenerates the OpenCode MCP block from the shared `.mcp.json`. Run with `--check` in CI.
- `scripts/build-skills-for-npm.mjs` - materializes the `skills/` symlinks into real directories for `npm pack` (via `prepack`), then restores the symlinks afterward (via `postpack`). Required because npm does not follow symlinks in the tarball.
- `.github/workflows/publish-opencode.yml` - publishes `@dodopayments/opencode-plugin` to npm with provenance on every GitHub Release. Supports manual `workflow_dispatch` with dry-run mode for testing.
- `For maintainers` section in the README covering npm scope ownership, `NPM_TOKEN` setup, and the release workflow.

### Changed

- All four plugin manifests bumped to `0.2.0` (`.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `.cursor-plugin/plugin.json`, `.codex-plugin/plugin.json`) plus the new `package.json`.
- `repository` URL updated to `dodopayments/dodo-agent-plugin` in all manifests.
- README rewritten: retitled to "Dodo Payments Agent Plugin", added install sections for Codex/Cursor/OpenCode, added a prominent rename callout pointing here.

### Unchanged

- The plugin's internal name stays `dodopayments` (so install commands still use `@dodopayments`).
- The eight bundled skills are untouched (skills-src submodule is unchanged).
- The two MCP servers and their configurations are untouched.
- The Claude Code install flow works identically to 0.1.0, aside from the new repo name in the URL.

## 0.1.0 - 2026-04-21

Initial release.

- Eight Dodo Payments agent skills bundled via the `dodopayments/skills` submodule: `best-practices`, `checkout-integration`, `subscription-integration`, `webhook-integration`, `usage-based-billing`, `credit-based-billing`, `license-keys`, `billing-sdk`.
- `dodopayments-api` MCP server (remote SSE via `mcp-remote`) pre-registered for live API access.
- `dodo-knowledge` MCP server (remote HTTP via `mcp-remote`) pre-registered for on-demand docs lookup.
- Optional `userConfig` for users who switch the API MCP to local stdio (`dodopayments-mcp`).
