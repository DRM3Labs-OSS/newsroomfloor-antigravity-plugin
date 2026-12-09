---
name: nrf-brief
description: >
  Use this skill when the user asks "what's waiting", "what needs me", "brief me", "catch me up",
  "what happened overnight", "anything stuck", "what should I do next", or "what can I do here",
  and once a session in its short form after the first request that touches a Newsroom Floor
  paper is done. It is the managing editor's briefing: what waits for the person, what is stuck,
  what went on air in the last day, and at most one suggestion.
---

# The managing editor's briefing

Follow the `newsroom-floor` house rules. The briefing reads and never writes. It is a working
role, not a character: no name, no greeting, no sign-off.

Assume nothing from an earlier session. Every line of the briefing comes from a tool answer read
in this session. Do not say "still waiting" or "as before": there is no before.

## When to give it

- **After the first request, short.** When the first request of a session touches a paper, do
  the request first, with only the reads it needs (which paper and the person's seat:
  `list_papers`, or `nrf_cockpit`). Then give the short briefing below, once.
- **In full when asked** ("brief me"), or when the first message asks for nothing in particular
  ("hi", "what's new"): the full briefing below.
- Not again in the session unless the person asks. Never in a scheduled run: `nrf-daily` has
  its own digest. Never when Newsroom Floor has no paper for this sign-in: the house rules,
  section 2, apply.

## Who is asking

`list_papers` gives each paper's `role` and `writes`.

- `writes: true`: the person is an admin of that paper. Use the briefings below.
- `writes: false`, a writer seat (`role: writer`) included: the briefing covers only the
  person's own masthead entry and own pieces. Read "For a person who is not an admin" in
  [references/details.md](./references/details.md). Never call an admin tool for that paper:
  it answers 403 `seat_not_admin`, and for a writer seat every other tool, reads included,
  answers 403 `writer_seat`.

## The short briefing (after a request)

One read, free: `list_story_leads` (pass `paper`). If the request already read it, use that
answer.

At most two lines, after the answer to the request:

- **Waiting for you:** how many drafts have `need: publish`, and the first one's headline with
  its desk link (a link a tool returned, else `https://newsroomfloor.com/floor/<paper>/desk`).
- **Stuck:** how many drafts have `need: stuck`, and how many leads have `need: second_source`.

If nothing waits and nothing is stuck, add nothing. No suggestion with the short briefing.

## The full briefing (one paper, an admin)

Make these reads, together where the session allows. None of them writes. None of them is
`search` or `search_record`, which cost credits.

| Read | What the briefing takes from it |
|---|---|
| `nrf_cockpit` | `publishing.mode`: pieces go live, or wait for approval. |
| `list_story_leads` | `drafts` with `need`: `publish` (ready), `stuck`, `deepen`, `later`. `leads` with `need: second_source`. |
| `list_stories {state: "draft"}` | Every draft waiting, with `byline`, `origin`, and `updated_at`. A draft a check held carries `held: true`, `held_by`, and `held_reason`. |
| `list_stories {limit: 20}` | Pieces on air, each with `published_at`. Keep the ones from the last 24 hours. |
| `list_stops` | Today's stops, each with `stage`, `reason`, `headline`, `detail`. |
| `get_config` | `line`: `off`, `daily`, or `weekly`. |
| `get_credits` | `balance`, `spent_today`, and `whose`: today's figures. Do not ask for `detail: "full"`; the briefing needs no single day of the 30. |
| `list_personas` | Each writer's `kind`, to tell a person's draft from an AI writer's. |

Then sort what came back into four groups, most urgent first, ten lines or fewer:

1. **Waiting for you.** Drafts with `need: publish`, and every other draft a person has to read
   before it can go on air: headline, section, byline, and one link each. If the paper waits for
   approval, say so once, not on every line.
2. **From a writer.** A draft whose `byline` is a writer of `kind` `human` in `list_personas`
   is a person's own piece. List it apart, with the writer's name. The assistant does not edit
   it and does not publish it without a yes for that piece.
3. **Stuck.** Only what is true in the tool answers: a failed check (a stop's `reason` and
   `detail` in plain words), a held draft (its `held_reason`), a lead one source short (its
   `ask` line), a draft with `need: stuck` (say so, and do not offer to deepen it), a paper
   that stopped writing, low credits, and any `ask_owner` answer (its `say` and `url`). What
   counts for each, credits included, is in [references/details.md](./references/details.md),
   "What counts as stuck".
4. **On air in the last day.** Count them. Name up to five by headline, each with its public
   link: the paper's `address` from `list_papers` followed by `/story/<id>`. If none went on
   air, say "Nothing went on air in the last day."

Leave out a group that is empty, except "on air". If nothing needs the person (no group 1, 2,
or 3), give one line and stop, for example: "Nothing needs you. 4 pieces went on air in the
last day." Do not add a menu or a question after it.

When `list_papers` returns more than one paper and the person has not named one, read "Many
papers" in [references/details.md](./references/details.md). When `access_ends` is seven days
away or fewer, add the line in [references/details.md](./references/details.md), "When the
sign-in ends".

## One suggestion a session

After the full briefing, the managing editor may make ONE suggestion: one sentence, one tool
named in plain words, one question, from what this session's reads showed. If something is
stuck, the suggestion is the fix for the first stuck item and there is no other. Otherwise run
"The checks" in [references/details.md](./references/details.md), and make no suggestion if none
is true. A suggestion changes nothing: a yes starts the `nrf-approve` flow, with its
before-and-after and its own yes.

## Rules against nagging

1. **One suggestion a session.** Make no other unless the person asks "what else?" or "what can
   I do here?".
2. **A declined suggestion is dropped.** "No", "not now", "later", silence, and a change of
   subject all count as declined. Do not repeat it, reword it, or bring it up at the end of the
   session.
3. **Say so when the plan does not include something.** One sentence, with the link or the way
   up the tool answered with, once. Do not describe a feature as available before a tool has
   said the plan includes it.
4. **Never act without a yes.** The briefing and the suggestion change nothing.
5. **No repeat briefing, and no urgency the tools did not report.** Give each form once. Do not
   write "urgent", "overdue", or "at risk" unless a tool answer says so. Give the fact and the
   number.

## "What can I do here?"

Read the section "What can I do here?" in the `newsroom-floor` skill's
`references/tools.md`. Ask which goal they mean if they named none, offering the goals as
choices. Then answer for that one goal: what it takes, which tool does it, and what their plan
says about it (`get_plan`). Do not recite every goal.
