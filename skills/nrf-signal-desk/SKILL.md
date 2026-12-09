---
name: nrf-signal-desk
description: >
  Use this skill when the user wants to set up, configure, build, query, invite readers to, or
  manage a private Regulatory Signal Desk on Newsroom Floor (signal_desk, set_signal_desk,
  get_signal_desk, build_signals, signal_access, invite_reader, ask_desk, brief_watchlist,
  summarize_signal).
---

# Regulatory Signal Desk

Follow the `newsroom-floor` house rules and the `nrf-approve` skill. A **Signal Desk** is a
private wall of regulatory signals over ONE client's own record (transcripts, filings,
dockets) behind a sign-in wall. Its corpus never enters DRM3 commons search, another paper,
or any data pack.

## 1. Connect data and configure (`get_signal_desk` / `set_signal_desk`)

Read the current state with `get_signal_desk` (note: read-only fields like `data_key_set`,
`data_key_fingerprint`, `connection`, and per-source key state are returned by `get_signal_desk`
but should not be echoed back in writes).

Key settings under `signal_desk`:
- `enabled`: boolean (`true` turns on the private Signal Desk wall).
- `dataset` / `table` and `data_origin` (`supplier`, `path`, `private_clause`): first feed,
  or `sources` (up to 8 feeds, each with `dataset`, `table`, `origin`, optional `shape`, and
  optional write-only `data_key`).
- `source_origin`: update one feed's `supplier`, `path`, `private_clause`, or `shape` without
  resending the entire `sources` array.
- `shape`: `"meeting-record/1"` (default canonical columns: `stable_id`, `supersedes`,
  `jurisdiction`, `body`, `meeting`, `meeting_date`, `video_url`, `video_start_seconds`,
  `transcript_text`, `segments_json`, `speakers_json`) or `"cp-meeting-zip/1"`.
- `access`: `"invite"` (roster and desk seats only) or `"members"` (anyone signed in with a
  DRM3 account on the property's door).
- `semantic_floor`: closeness bar `0..1` (0/omit for fleet default).
- `digest`: `"daily"` | `"weekly"` | `"off"`.
- `invite_copy`: `"admin"` (default) | `"off"`.
- `portal_alerts`: `true` (default; rings reader's DRM3 account bell) | `false`.
- `auto_build`: `true` | `false` (build automatically on new delivery).
- `ai`: `{ ask, brief, summarize }` (each `true` by default).

**Prefer sharing over pasting keys:** Recommend connecting datasets via **DRM3 Account ->
Data -> dataset -> Access -> Share with... -> Newsroom Floor properties**, which grants
revocable access without exposing a `data_key`. To drop a feed, use `disconnect_source`
(optionally with `withdraw_signals: true`).

## 2. Watch sections (`add_section`)

- Use `add_section {name, cats, query}` to define watch categories.
- **Upsert warning:** `add_section` replaces the whole section matching `name` (use `orig` to
  rename). Always read `get_config` first so partial edits do not wipe omitted fields.

## 3. Build signals (`build_signals` / `signal_build_status`)

- Extractive and deterministic: derives headlines from motion clauses, verbatim transcript
  prose, chair outcomes, and video deep links; superseding rows retire earlier signals.
- `build_signals {limit?, next_cursor?, rewrite?, heal?}`:
  - `rewrite: true`: re-derives existing rows (use after editing watch sections or re-delivery).
  - `heal: true`: re-runs only fallback lines from an earlier inference outage (spends credits
    only on failed items).
- Check progress with `signal_build_status`.

## 4. Readers, digests, analytics & AI doors

- **Roster:** `signal_access`, `invite_reader {email, note?}` (sends a reader invite email,
  never an admin seat), `remove_reader {email}`.
- **Digests & tests:** `digest_subscribers`, `send_digest`, `send_test_mail {kind: "invite" |
  "digest"}` (mails the admin without touching the roster).
- **Analytics:** `desk_analytics` (reads, top signals, watch sections, search stats, digests,
  bells, AI call usage — anonymized counts/hashes only).
- **AI doors (grounded strictly in desk passages; charged to the asking account):**
  - `ask_desk {question}`: 40-120 word cited answer (`[n]` + `cited[]`).
  - `brief_watchlist {watchlist_id?}`: 120-200 word brief on new matches since last digest.
  - `summarize_signal {id, force?}`: paragraph summary cited to transcript timestamps (cached
    after first call).

## 5. Hard guardrails

- **Never publish a Signal Desk:** A Signal Desk is private behind sign-in; `set_public` /
  `PUT /public` is refused with `not_applicable`.
- **Turning it off requires confirmation:** Switching `signal_desk.enabled` back to `false`
  withdraws all signals off air (`409 confirm_required` unless `withdraw_signals: true` is
  sent). Always obtain explicit owner approval first (`nrf-approve`).
