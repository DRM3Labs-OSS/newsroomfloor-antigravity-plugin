---
name: nrf-review
description: >
  Use this skill when the user asks to "review my paper", "how is the paper doing", "what's
  waiting for approval", "what's on air", "what changed", "audit the sourcing", "is this slop",
  or "what should I fix". It reviews the whole paper, shows what is on air, what waits for
  approval, and what changed, and proposes fixes for approval.
---

# Review the paper

Follow the `newsroom-floor` house rules and the `nrf-approve` skill. This skill reads freely
and writes nothing until the person approves a fix. Narrow the review if requested (a section,
a writer, "sourcing only", "last week").

## 1. Read the paper

Find the paper and call `nrf_cockpit`. Then read, using triage projections where useful:
- On air, stats, and drafts: `list_stories {stats: true}` and targeted `list_stories`
  (`state: "draft"`, `state: "held"`, `fields: [...]`), plus `list_story_leads {sort: "score"}`.
- Structure: `get_config`, `list_shelves`, `list_personas`, `list_feeds`, `get_plan`.
- Look: `get_template`, `get_kit`.
- Performance: `get_metrics {days: 7}`.

Open a sample of recent pieces with `get_story` (full id or unambiguous prefix; at least one per
section, more for a small paper) and check their receipts, citations, and `fetch_receipt`s with
`get_proof`.

## 2. Review against these questions

- **Sourcing:** does each sampled piece stand on at least two independent sources from the
  record? Are footnotes present and do the claims match the cited facts? Any fact that is not
  in the record?
- **Bylines:** is every AI byline declared and labeled as AI? Any AI bio or piece that reads as
  if a person reported it? Does every human byline belong to a person with a seat? Any
  first-hand piece now `stale` (changed after signing)?
- **Lane:** do the pieces stay on the paper's subjects and anchors? Drift by section?
- **Quality:** repetition across pieces, filler, weak headlines and deks, notes about sources in
  the body, pieces too thin for their length, stale stories still leading.
- **Desk health:** stuck drafts (`need: stuck`) and why, pieces waiting for a second source,
  duplicate sibling drafts sharing a `cluster_id` (propose `merge_stories` with `dry_run: true`),
  paused sections, sections with no recent pieces, writers with no pieces, feeds that add
  nothing.
- **Look and reach:** template fit, nameplate, public or private, domain.
- **Plan:** headroom against the plan's caps.

## 3. Report, then propose

Give a short plain report: what is on air, what waits for approval (with the paper's console
link), what changed recently, then the findings, most important first, each tied to specific
pieces or settings.

Then draw up the fixes as one numbered change set (per `nrf-approve`): each with
before-and-after or a diff, and dry runs where a tool has one. Ask which to make. Make only
the approved ones.

Offer to put the overview on a dashboard page (the `nrf-dashboard` skill).
