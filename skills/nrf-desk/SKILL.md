---
name: nrf-desk
description: >
  Use this skill for day-to-day operations on a Newsroom Floor paper: writing, editing,
  deepening, moving, or taking down pieces; sections and beats; writers and their voice;
  sources and feeds; settings; and the look or template. Examples: "have our science writer
  stop using exclamation marks", "do a package on the port strike across three sections",
  "research the water rate hike and make it the lead", "add a sports section", "make the front
  page darker".
---

# Run the desk

Follow the `newsroom-floor` house rules and the `nrf-approve` skill.

There is no fixed menu. Read the request, work out which Newsroom Floor tools do it (see the
tool map in the `newsroom-floor` skill's `references/tools.md` and the live tool list via
`find_tools`), read the current state, draw up the change set, get a yes, then make it.

## How to work any request

1. Find the paper and call `nrf_cockpit` if not done this session.
2. Restate the request in one line if it is ambiguous, and ask one question only if a wrong
   guess would be costly. Otherwise proceed.
3. Read before proposing: the story (`get_story`), the writer (`list_personas`), the section
   (`list_shelves`, `get_config`), the look (`get_template`, `get_kit`), the record
   (`search_record`, `read_folder`). For a request phrased as a goal ("get more readers",
   "bring in a writer", "change the look"), read "What can I do here?" in the tool map and
   answer for that one goal.
4. Draw up the change set with before-and-after. Approve. Apply. Report.
5. After the first request of the session is answered, give the short briefing once: read
   `list_story_leads` (free) and add at most two lines — how many drafts wait to publish
   (`need: publish`) and how many are stuck (`need: stuck`, or a lead with
   `need: second_source`). Add nothing when nothing waits. The full briefing is the `nrf-brief`
   skill.

## Patterns (examples of the range, not a menu)

### The paper's beat
Goal: the paper covers a new subject, and only that.
1. `get_config` and read `lane` (`subjects`, `about`): the lane is the beat. The paper takes
   only the facts on it.
2. Show `lane.subjects` and `lane.about` before and after; add `beats` (what the line goes
   looking for) and `description` (the public line) to the same change set when they should
   follow. Never set those two alone and call it the beat.
3. One `set_config` after the yes, then `get_config` to read the lane back as set.

### A standing voice rule for one writer
Goal: every later piece by that writer carries the rule.
1. `list_personas` to find the writer; read their entry.
2. Check the `set_persona` schema in this session. If it has a field for voice, style, rules,
   or instructions, put the rule there.
3. If it has no such field (the published guide lists name, title, beat, bio, kind,
   appearance, links): say so in one sentence, and propose the nearest place that carries it
   into every later piece: the `prompt` of the section(s) only that writer covers
   (`add_section` upsert with the same name and the added rule), or, if the writer shares
   sections, a line in the desk's `news_prompt` that names the writer (a change to
   `news_prompt` waits for the person's press on the paper's desk). Do not hide the rule in the
   public bio unless the person wants that.
4. Show the before-and-after of the field, approve, apply. Offer to revise that writer's current
   drafts to match (each as its own diff).

### A package across sections on one subject
1. `search_record` and `search` for the subject; file the missing sources the person approves
   (`push_source`, `add_web_result`) and collect their ids.
2. Plan 3 to 6 pieces: angle, section, writer, the facts each stands on. Avoid overlap; check
   `list_story_leads {include_covered: true}` and existing stories so nothing duplicates (409
   `exists`).
3. On approval, draft with `write_story` per angle, or `create_story` (with `cite_ids`,
   `publish` off) where the assistant writes the text. Tag them together with `tag_story`.
4. Show the drafts, dry run publishes, and publish only on a yes.

### Deep research written up as the lead
1. Research widely: `search_record`, `search {web: true}`, `search_web`, and primary sources
   (filings, agencies, data). Read the full sources, not just snippets.
2. Submit every public URL directly with `push_source {url, agree: true}` or
   `push_sources {items: [{url}], agree: true}` so Newsroom Floor fetches the page itself and seals
   a signed `fetch_receipt` (or `add_web_result`, or a folder via `create_folder` + `add_to_folder`),
   with approval. Never paste self-scraped article text unless URL fetch fails first. A fact the
   assistant cannot file as a source does not go in the piece.
3. Either let Newsroom Floor write it (`story_from_folder` or `synthesize_story`) or write it
   with `create_story`, every claim footnoted `[^N]` to its `cite_id`, byline a declared AI
   persona, `publish` off.
4. Show the full draft with its source list, dry run the publish (`dry_run: true` runs the
   grounding check), verify citations and `fetch_receipt`s with `get_proof {id}`, and on a yes
   publish it. Ask whether it should lead (section/position via the template or the person's
   console if no tool sets it).

### A piece written by the person (or another writer on the masthead)
The assistant helps; the words are the person's. Help them draft, tighten, headline, and check
their text against the record in the chat, showing changes as a diff.

- **The signed-in person is the writer** (`get_my_entry` returns their entry): after they have
  read the final text and said yes, file it with `write_my_story {headline, prose, dek?,
  section?, cite_ids?}`. Change it later with `edit_my_story {id, ...}` (`dry_run: true`
  previews). Both save a draft under their own byline and never publish: tell them an approver
  or admin publishes it on the desk, and give the `url` the tool returns. `list_my_stories`
  shows their pieces.
- **The writer is someone else** (an admin asking on a colleague's behalf): do not file it
  under that person's byline with `create_story`, `write_story`, or `edit_story`. That person
  files it from their own sign-in, or by hand on the desk (link `/floor/<paper>/desk`).

If they reported it themselves, offer `request_signature` with the right `basis` and relay its
link so they can sign it as first-hand.

### Write an AI piece from what the person wants
Their notes, voice memo transcript, draft, or documents go into the record first (`push_source`
with `text` or `file_b64`, `agree: true` once they confirm they have the right to file it, or
a folder). Then an AI persona writes from those sources (`story_from_folder`, `write_story`, or
`create_story` with `cite_ids`). The byline stays the AI persona, labeled as AI.

### Add a journalist
`add_persona` with `kind: human`, their name, title, beat, and bio as the person gives them,
and `seat_email`. Then tell the person to invite them from the console. Once seated, the
journalist signs in with their own account (they can use this plugin too) and edits their own
entry. Never mint or hand out a key. Credentials are reviewed by Newsroom Floor; never add one
the assistant cannot see on file.

### Editing a piece
`get_story` -> proposed revision on the record's facts -> diff -> yes -> `edit_story` without
`publish` (stays a draft) -> dry run -> publish on a separate yes. For "make it longer from
the record", use `deepen_story {id, words}` and show the before-and-after when it returns.

### Sections, writers, sources, settings, look
Use the matching tools from the map (or `find_tools`); always read first, show
`field: before → after`, and use dry runs and `try_urls` for the look. For a plain-language
look request, call `ask_template_change` and show its proposal before `apply_template_change`.

### The living daily digest and Picture of the Day
Read the current configuration and live edition with `get_daily_digest` (free), show
`before → after` (`set_daily_digest {..., dry_run: true}` first), apply on approval, and call
`rebuild_daily_digest` when the operator asks to refresh today's 3-5 paragraph edition
immediately. Console configuration page: `https://app.newsroomfloor.com/floor/<paper>/settings/digest`.

### Take something down
`get_story`, show what goes off air and why, agree a reason, then `unpublish_story`; for many,
`offline_by_filter` with `dry_run: true` first. The call without the dry run waits for the
person's press on the paper's desk: give them the link the answer carries.

### Run the line
For "fill the paper" or "write today's pieces", show what `list_story_leads` suggests, then on
a yes call `run_line`. It is asynchronous; report what it filed and that more may follow.

## Report

After any batch: what changed, what went on air, what is held for approval (with link), what
was blocked and why, and anything waiting on the person (`ask_owner` sentence and link).
