---
name: nrf-approve
description: >
  Use this skill whenever you are about to change anything on a Newsroom Floor paper: editing,
  publishing, scheduling, unpublishing, or taking down a piece; or changing config, sections,
  writers, sources, or the look. Also use when the user says "approve", "show me the changes",
  "what's waiting", "publish it", "go ahead", "looks good", or asks to see a diff. It defines
  how changes are drawn up as before-and-after diffs and how approval works.
---

# Approve: draw it up, show it, wait

Follow the `newsroom-floor` house rules. This skill governs every write.

## The change set

Before any write, collect what the assistant wants to do into a numbered change set. One item
per change. For each item give: what it touches (piece, section, writer, setting), why, and the
before-and-after.

### Story text
1. Call `get_story {id}` for the "before".
2. Write the proposed text in full, on cited facts only.
3. Show a diff of headline, dek, and body: a short unified diff in a code block with `-` and `+`
   lines, or for long pieces, the changed paragraphs side by side. List any `cite_ids` added or
   removed and what each source is.
4. If the piece would go on air, run `publish_story {id, dry_run: true}` (or
   `edit_story {..., dry_run: true}`) and report `would_publish`, `blocked_by`, grounding checks,
   and `goes_to` in plain words ("goes to your approval queue", "blocked: needs a second source").
   Verify sources and `fetch_receipt`s with `get_proof {id}`.

### New pieces
Show headline, dek, byline (the persona, labeled as an AI persona), section, the sources it
stands on, and the full text or the brief that `write_story` / `synthesize_story` will work
from. New drafts do not go on air; say so.

### Settings, sections, writers, look
1. Read the current value (`get_config`, `list_shelves`, `list_personas`, `get_template`, ...).
2. Show each changed field as `field: before → after`. For long text fields (prompts, bios) show
   a diff.
3. Use the tool's dry run where it has one (`switch_template`, `offline_by_filter`,
   `publish_story`, `merge_stories`, `reject_draft`, `archive_draft`, `edit_my_story`) and report
   what it says. For a template, offer the `try_urls` from `get_template` so the person can see it
   live without saving.
4. Say plainly if a change spends credits (`buy: true`, `write_story`, `synthesize_story`,
   `deepen_story`, `update_story`, `run_line`, `push_source`, `push_sources`,
   `ask_template_change`) or makes the paper public.
5. Say which changes will wait for the person's own press on the paper's desk after the call (a
   change to the writer's orders or to how the paper is checked, a feed on a site the paper
   has never read, making the paper public, a takedown of many pieces). After the call, give
   them the link the answer carries.

### Takedowns
Always dry run `offline_by_filter` first and list what would go off air. Every takedown needs a
reason the person agrees with. The takedown then waits for the person's press on the paper's
desk.

## Asking

End the change set with one question: approve all, approve some (by number), or change
something. Use Antigravity's `ask_question` tool when offering structured approval choices, and
wait for the user's answer. A yes covers exactly the items shown, nothing more. If the person
edits an item, show the revised item again before writing it.

The person can pre-approve a class of low-risk change for this conversation only (for example
"draft as many leads as you like, just don't publish"). Honour it for the rest of the
conversation only, and still never publish, unpublish, take down, spend credits, or change who
can see the paper without a fresh yes.

## Making the change

- Make only the approved items, in order. For story edits use `edit_story` WITHOUT `publish`,
  so the revision stays a draft, unless the person approved going on air.
- For an approved publish, call `publish_story`. If it answers `held: true`, that is success:
  the piece is filed and waits in the paper's approval queue. Tell the person and give
  `ask_owner.url`.
- If a write answers `ask_owner`, give its `say` sentence and `url`, and stop.
- After the writes, report in a few lines: done, held for approval (with link), blocked (with
  reason).

## The queue of record

Newsroom Floor's approval queue is the only queue. When the person asks what is waiting, read
it from the tools (`list_story_leads`, `list_stories {state: "draft"}`, held results) and link
to the paper's console. Do not keep a list of pending items in files, notes, or memory, and do
not re-show changes from an earlier session as still pending without reading their current
state.

If this sign-in may release held pieces (`approve_stories` works without `ask_owner`), still
release only the pieces the person names in this conversation.
