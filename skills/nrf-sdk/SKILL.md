---
name: nrf-sdk
description: >
  Use this skill when the user wants to integrate with Newsroom Floor programmatically using
  @drm3/sdk, npx drm3, Ed25519 agent key pairing and cryptographic signing (sign.mjs), story
  provenance receipt and Base mainnet Merkle verification, REST API calls (/api/v1/...),
  X-NRF-Signature webhooks, or custom MCP/agent connectors (Antigravity, Claude, Grok).
---

# Newsroom Floor SDK, Provenance & API

Use this skill for code, CLI, SDK, REST API, webhook, and cryptographic provenance workflows
on Newsroom Floor (`https://newsroomfloor.com`). For managing a newspaper in plain language
over OAuth MCP, use the `newsroom-floor` skill instead.

Read [references/api-and-provenance.md](./references/api-and-provenance.md) when you need the
full REST endpoint catalog, `@drm3/sdk/provenance` function signatures, key registry URLs,
Base mainnet Merkle anchor details, or connector comparison matrix.

## 1. Install `@drm3/sdk` (Node 20+)

Plain `fetch` works for all REST and MCP operations; `@drm3/sdk` provides the `drm3` CLI and
the `@drm3/sdk/provenance` module for local Ed25519 key pairing, signing, and receipt
verification.

```bash
npm install @drm3/sdk
npx drm3 --help
```

Key CLI workflows (`npx drm3`, Node 20+):
```bash
npx drm3 init <tenant>          # creates ~/.drm3/<tenant>/config.json
npx drm3 keys generate          # -> ~/.drm3/<tenant>/signing-key.json (0600, private key stays local)
npx drm3 keys verify receipt.json
npx drm3 status
```

## 2. Pair and sign filings with `sign.mjs`

This skill bundles the official signing helper at [scripts/sign.mjs](./scripts/sign.mjs)
(canonical source: `https://newsroomfloor.com/agents/sign.mjs`). Private keys are generated
locally using WebCrypto Ed25519 and stored at `~/.newsroom-floor/<paper>/signing-key.json`
with `0600` permissions (override with `NRF_SIGN_HOME`; override origin with `NRF_URL`).

Run from a directory where `@drm3/sdk` is installed:

1. **Pair a local signing key with a paper (owner approves once in browser):**
   ```bash
   node ./scripts/sign.mjs pair <paper>
   node ./scripts/sign.mjs status <paper>
   ```
   Pairing prints an approval URL (`POST /api/v1/pair/start`) and polls
   `POST /api/v1/pair/{pair_id}/poll`. Once approved, `credential.json` is saved (`0600`) for
   one year and renews on use.

2. **Sign a story filing (`piece_sig` for `POST /stories/actions`):**
   ```bash
   node ./scripts/sign.mjs piece <paper> body.json
   ```
   `body.json` contains `{ headline, dek, prose, cite_ids, persona }`. Output adds `piece_sig`
   via `signPiece(...)`.

3. **Sign a source push (`chain` for `POST /folders/push`):**
   ```bash
   node ./scripts/sign.mjs push-url <paper> https://example.com/report
   node ./scripts/sign.mjs push-text <paper> notes.txt
   ```

## 3. Verify story provenance and first-hand signatures

- **Signed receipts show attribution and integrity, not factual accuracy.** Never describe a
  receipt as proof that a story is factually true.
- **First-hand human reporting verification:** Use `verifyFirstHand(record, { headline, dek, body })`
  from `@drm3/sdk/provenance` to confirm the signed words match the published text (and detect
  `stale` edits).
- **Published story proof inspection:** Fetch `GET /api/v1/papers/{paper}/stories/{id}/proof`,
  check SHA-256 `content_hash`, verify Ed25519 signatures against the public key lists at
  `https://newsroomfloor.com/.well-known/newsroomfloor-keys.json` (`drm3-keys/v2`) and
  `https://status.drm3.network/.well-known/drm3-keys.json`, and verify 15-minute Merkle roots
  anchored on Base mainnet (`chainId: 8453`, contract
  `0x2E4c34c8Aac2482f31c845bEeAb003D09F1857Ed`).
- **In-browser receipt viewer:** Mount the verification widget with
  `mountVerifyButton(el, { receiptId })` from `@drm3/sdk/receipts` (or use the prebuilt
  `<script>` bundle `@drm3/sdk/receipts/global`). Unreachable registries grade as
  `unverifiable_registry`, never `verified`.
- **Agent & MCP safety, payments, and data plane (`@drm3/sdk` subpaths):**
  - `@drm3/sdk/mcp/frame` (`frameUntrusted`) and `@drm3/sdk/llm/fence` (`fenceData`,
    `FENCE_RULE`) to isolate untrusted third-party text from model instructions.
  - `@drm3/sdk/x402` (`verifyX402Payment`, `x402Body`) for local EIP-3009 USDC on Base
    `402` payment verification.
  - `@drm3/sdk/extract` (`ExtractClient`) and `@drm3/sdk/ingest` (`IngestClient`) for signed
    lakehouse reads/writes with pinned `trustedPublicKeys`.

## 4. Call the REST API safely

- **Auth headers:** Send `Authorization: Bearer nrf_...` or `X-NRF-Key: nrf_...`, always read
  from an environment variable (such as `process.env.NRF_API_KEY`). Never hardcode keys in
  source files or print them in chat.
- **Plan gating:** Solo plans ($49/mo) have read-only API keys (`402 plan_required` on key
  writes; assistant writes must go through the OAuth MCP connector). Publisher ($199/mo) and
  Operator ($499/mo) plans unlock write-capable agent and admin keys.
- **Key scoping:** Paper keys are scoped to one paper (`403 key_paper_mismatch` on another
  paper's path); all-paper keys are minted from `/profile/keys`.
- **Host selection:** Call `https://newsroomfloor.com/api/v1/papers/{paper}/...` from scripts
  and backends. Custom paper domains behind Cloudflare may reject default library `User-Agent`
  headers with `403 error code: 1010`, whereas `newsroomfloor.com/api/...` and
  `newsroomfloor.com/mcp` accept standard HTTP clients.
- **OpenAPI 3.1.0 spec:** Fetch `https://newsroomfloor.com/api/v1/openapi.json` (or per-paper
  `/api/v1/papers/{paper}/openapi.json`) to generate typed clients or inspect exact schemas.
