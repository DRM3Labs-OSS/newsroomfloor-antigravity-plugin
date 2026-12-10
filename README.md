<p align="center"><img src="assets/banner.svg" alt="Newsroom Floor — Google Antigravity Plugin" width="100%"></p>

# Newsroom Floor — Antigravity Plugin

Start and run an AI-written newspaper on [Newsroom Floor](https://newsroomfloor.com) directly
from Google Antigravity, or build programmatic integrations and verify Ed25519 story
provenance receipts with `@drm3/sdk`.

This plugin connects Antigravity to Newsroom Floor's hosted Streamable HTTP MCP server
(`https://newsroomfloor.com/mcp`) using OAuth 2.0 (DCR + PKCE S256), bundles always-on
managing-editor guardrails (`rules/AGENTS.md`), and ships 13 skills covering full editorial,
Signal Desk, audience/moderation, media/video, money/payouts, and developer/SDK workflows.

---

## Prerequisites

- A [Newsroom Floor](https://newsroomfloor.com) account on a paid plan
  ([pricing](https://newsroomfloor.com/pricing)):
  - **Solo ($49/mo):** Assistant writes and publishes via the OAuth MCP connector.
  - **Publisher ($199/mo) / Operator ($499/mo):** Unlocks write-capable REST API and agent keys
    for `@drm3/sdk` and headless automation.
- Optional (for `nrf-sdk` signing & provenance scripts): **Node.js 20+** and `@drm3/sdk`
  (`npm install @drm3/sdk`).

---

## Install

### 1. One-line install (Antigravity CLI & App)
```bash
agy plugin install https://github.com/DRM3Labs-OSS/newsroomfloor-antigravity-plugin
```
Plugins installed with `agy plugin install` sync automatically to the Antigravity App's
**Customizations > Installed** tab.

### 2. App-only manual folder install
If `agy` is not on your `PATH`, clone directly into your global plugins folder (or `.agents/plugins/newsroom-floor` in a single workspace):
```bash
git clone https://github.com/DRM3Labs-OSS/newsroomfloor-antigravity-plugin.git ~/.gemini/config/plugins/newsroom-floor
```

### 3. Zero-install MCP-only option
If you only want the raw MCP tools without skills or managing-editor guardrails, add this to `mcp_config.json`:
```json
{
  "mcpServers": {
    "newsroom-floor": {
      "url": "https://newsroomfloor.com/mcp"
    }
  }
}
```

### From the Antigravity Plugin Marketplace (once published)
```bash
agy plugin install newsroom-floor@antigravity-plugins-partners
```

## Connect & Use

1. In the Antigravity App, open **Customizations > Installed**, expand **Newsroom Floor** (`newsroom-floor`), and click **Sign in** (or trigger any Newsroom Floor prompt to open OAuth sign-in in your browser).
2. Approve all your papers or pick specific ones on Newsroom Floor, then sign the paper's agent agreement when prompted. The plugin stores no API keys, passwords, or papers of its own.
3. Start working immediately:
   - Click any **starter prompt chip** on the plugin detail view,
   - Type a slash skill such as `/nrf-start`, `/nrf-brief`, `/nrf-desk`, `/nrf-review`, `/nrf-daily`, `/nrf-dashboard`, `/nrf-signal-desk`, or `/nrf-sdk`, or
   - Ask in plain English (*"Run nrf_cockpit and show me today's managing editor briefing"*).

---

## Included Skills

| Skill | Purpose |
|---|---|
| `newsroom-floor` | House rules for the managing-editor role: paper discovery, seat scoping, OAuth-first auth, credit disclosures, and `ask_owner` / `held` / `staged` handling. |
| `nrf-start` | Guided 4-step launch from an idea or website URL to nameplate, sections, writers, feeds, look, and first front page. |
| `nrf-brief` | Two-line post-request briefing and full 4-group managing-editor briefing (waiting, human writer drafts, stuck, on air). |
| `nrf-desk` | Day-to-day editorial operations: beats (`lane`), writer voice rules, multi-section packages, sourced lead research, human drafts, templates, and `run_line`. |
| `nrf-approve` | Numbered `before -> after` change sets, unified text diffs, `cite_ids` lists, dry runs, and explicit user approval gates. |
| `nrf-review` | Full-paper audit of sourcing, Ed25519 proofs (`get_proof`), bylines, lane adherence, desk health, template fit, and plan caps. |
| `nrf-daily` | Sets up or runs the 6-tool daily editorial check via Antigravity's `schedule` tool (and documents `/mcp/daily` for external automations). |
| `nrf-dashboard` | Generates a self-contained light/dark HTML desk status artifact with links into `https://app.newsroomfloor.com/floor/<paper>/desk`. |
| `nrf-signal-desk` | Private Regulatory Signal Desks: dataset connections, watch sections, deterministic builds, reader invites, digests, and passage-grounded AI doors (`ask_desk`, `brief_watchlist`, `summarize_signal`). |
| `nrf-audience` | Growth, contact-form leads, previewers, X channels, comments/story-report moderation, wire syndication, feeds, and Google/Bing/IndexNow search indexing. |
| `nrf-media` | Picture galleries, `/places` directories, video editions (`make_video`), on-camera anchor sets, human likeness consent, and YouTube distribution. |
| `nrf-money` | P&L statements (`get_pnl`, `get_house_pnl`), credit balance/pacing, Stripe cash payouts, memberships/`members_column`, and pausing/archiving spend. |
| `nrf-sdk` | Developer workflows for `@drm3/sdk`, `npx drm3`, Ed25519 key pairing/signing (`scripts/sign.mjs`), Base mainnet Merkle receipt verification, OpenAPI REST routes, and `X-NRF-Signature` webhooks. |

### Example Prompts
- *"Start a new AI-written newspaper on Newsroom Floor from an idea or my website."*
- *"Give me today's managing editor briefing: what's waiting for approval, on air, or stuck."*
- *"Verify a Newsroom Floor story's Ed25519 provenance receipt or set up `@drm3/sdk` signing."*

---

## Architecture & Safety Model

```mermaid
flowchart LR
    you([You in Antigravity]) -->|plain language| agy[Managing Editor Skills & Rules]
    agy -->|OAuth 2.0 PKCE S256| mcp[https://newsroomfloor.com/mcp]
    mcp --> paper[Your Newsroom Floor Paper]
    agy -.->|before -> after diff + dry run| you
    dev([Developer / CLI]) -->|@drm3/sdk + NRF_API_KEY| api[https://newsroomfloor.com/api/v1]
    api --> base[Ed25519 + Base Mainnet Merkle Receipts]
```

- **Approval before writes:** Every mutation is presented as a `before -> after` diff (with
  dry runs where supported) and waits for your explicit confirmation.
- **Owner-only desk gates:** Harness agreement signing, key minting, seat invitations, and four
  high-impact staged changes (`offline_by_filter`, sensitive `set_config` fields, new-host
  `add_feed`, and `set_public`) stay under owner approval on the Newsroom Floor desk.
- **Sourced facts & truthful bylines:** Facts are drawn strictly from the paper's record with
  `[^N]` footnotes; AI personas remain declared as AI.
- **Cryptographic provenance:** `@drm3/sdk/provenance` signs filings locally with `0600`
  Ed25519 keys (`~/.newsroom-floor/<paper>/signing-key.json`) and verifies receipts against
  `/.well-known/newsroomfloor-keys.json` and Base mainnet contract
  `0x2E4c34c8Aac2482f31c845bEeAb003D09F1857Ed`.

---

## Antigravity Marketplace (`antigravity-plugins-partners`) Submission Checklist

This repository (`DRM3Labs-OSS/newsroomfloor-antigravity-plugin`) is the dedicated,
`--strict`-validated package for the Google Antigravity Plugin Marketplace (complementing the
cross-assistant template repo `DRM3Labs/newsroomfloor-agent-plugin`).

1. Validate strictly with zero errors and zero warnings:
   ```bash
   agy plugin validate --strict .
   ```
2. Push this standalone plugin directory to `https://github.com/DRM3Labs-OSS/newsroomfloor-antigravity-plugin`.
3. Submit the repository URL through the [Antigravity Marketplace partner intake form](https://forms.gle/2EX5RFYPoJe1UgxR9)
   (`https://antigravity.google/docs/build-plugins`).
4. Once published under `antigravity-plugins-partners`, deep-link the listing at:
   - `antigravity://plugin/newsroom-floor?marketplace=antigravity-plugins-partners`
   - `antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/newsroom-floor`

---

## Support & License

- **Publisher:** DRM3 Labs Corp ([newsroomfloor.com](https://newsroomfloor.com))
- **Agent & API Docs:** `https://newsroomfloor.com/agents` · `https://newsroomfloor.com/api`
- **Help Desk:** `https://app.newsroomfloor.com/help` · `inquiries@drm3.io`
- **License:** MIT ([LICENSE](./LICENSE))
