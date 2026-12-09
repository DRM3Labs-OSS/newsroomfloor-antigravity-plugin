# The briefing: the cases the core leaves out

Read with the `nrf-brief` skill. Each section answers one case it points to.

## What counts as stuck

Only what is true in the tool answers:

- **A failed check:** a stop with `reason` `unsupported_sentences`, `refused_at_publish`,
  `held_unread`, `check_unreachable`, `flagged_after_air`, or `below_bar` (not ready to
  publish: too few of its sentences add something). Give the headline and the `detail` in plain
  words. Call `list_stops` again with yesterday's `day` when the last 24 hours cross midnight
  UTC. A stop's piece read with `get_story` may answer `state: removed`: it is off the desk, so
  give the stop and nothing more of the piece.
- **A held draft:** a draft with `held: true`. Give the headline and its `held_reason`.
- **A piece one source short:** a lead with `need: second_source`. Give its `ask` line.
- **A draft with `need: stuck`.** Say it is stuck and do not offer to deepen it.
- **The paper stopped writing:** `line` is `off`, or `get_paper_state` answers `inactive`,
  `archived`, or suspended (read it when nothing went on air in the last day). Also when
  `line` is `daily`, nothing went on air in the last day, and no draft is waiting. A run that
  began while the line was on may still file drafts in the minutes after it is turned off.
- **Low credits:** `balance` is 0, or `balance` and `spent_today` are both numbers and
  `balance` is lower than `spent_today`. Give both numbers. When `whose` is `seat`, both are
  the person's own credits, which pay for what they ask for: say "your own credits", and never
  say the paper stopped for them (its line runs on its owner's credits; `paper_spend` is what
  the paper spent). When `balance` is null, give the `message` and do not guess a number. When
  `spent_today` is null, it is unknown: never treat it as zero, never compare with it, and
  raise no low-credit line from it. A `balance` above 0 beside a null `spent_today` is not
  stuck.
- **An `ask_owner` answer** from any read: give its `say` sentence and `url`.

## Many papers

When `list_papers` returns more than one paper and the person has not named one:

1. **First pass, every paper, two reads each:** `list_story_leads` and
   `list_stories {limit: 10}`. Pass `paper` on each call.
2. **Summarise across the papers first,** in one to three lines: how many papers have something
   waiting, how many pieces went on air in the last day across all of them, how many papers
   are quiet. Name the quiet papers on one line or give only their count; do not give them a
   line each.
3. **Open only the papers with something waiting:** a draft with `need: publish` or `stuck`, a
   lead with `need: second_source`, or no piece on air in the last day. For each of those, make
   the rest of the one-paper reads and give its groups under the paper's name.
4. If every paper is quiet, give one line for all of them and stop.

The short briefing after a request reads `list_story_leads` on the paper the request was about
only.

Papers where `writes` is false are briefed as "For a person who is not an admin", after the
papers the person runs.

## For a person who is not an admin

The briefing covers only what this sign-in reads: the person's own entry and own pieces. It is
the same for an editor or approver seat with a masthead entry and for a writer seat
(`role: writer`).

1. `get_my_entry`. If it answers `no_entry`, say in one line that no masthead entry is bound to
   their seat on this paper and that an admin of the paper binds one. Then stop for that
   paper. A writer seat makes its entry on the paper's write page: say that instead, with the
   page's address (`https://newsroomfloor.com/floor/<paper>/write`).
2. `list_my_stories`. Each piece carries `state` (`draft`, `on air`, or `off air`), `section`,
   `day`, and its desk address. A writer seat does not open the desk: give the write page's
   address, not the desk address.

A call that answers 403 `seat_gone` means the person no longer holds their writer seat on that
paper. Say so in one line, say an admin of the paper invites them again, and stop for that
paper.

Report in five lines or fewer (the short briefing: the first line only):

- **Waiting for the desk:** their drafts, each with its headline and the address the tool
  returned. Say once that an approver or an admin of the paper publishes them.
- **On air:** their pieces whose `day` is today or yesterday.
- **Off air:** a piece of theirs whose `state` is `off air`, by headline. Only an approver or
  an admin puts it back.
- If all are empty, one line: "Nothing of yours is waiting, and nothing of yours went on air in
  the last day."

Do not report the paper's approval queue, other writers' drafts, credits, subscribers, or
settings. This sign-in does not read them, and the person did not ask for them.

## When the sign-in ends

`list_papers` may answer `access_ends`, the day this sign-in stops working. When that day is
seven days away or fewer, add one line at the end of the briefing: the day, and that the person
approves the connection again after it. When it is null or further off, say nothing about it.

## The checks

Run them in order when nothing is stuck, and stop at the first one that is true. Start the
order at a different check each day: take the day of the month, divide by the number of checks,
and start at the remainder. This keeps a session from opening on the same idea every day.

Checks for an admin (each adds at most one read):

| What the reads show | The suggestion | Tool |
|---|---|---|
| `list_shelves`: a configured section with no piece on air in the last 7 days of `list_stories` | Widen that section's `query`, add a feed for it, or pause it | `add_section`, `add_feed`, `pause_section` |
| `get_config`: `line` is `off`, and nothing went on air in the last day | Set the line to run daily, or set up the daily run | `set_config` (`line`), `nrf-daily` |
| `list_domains`: no domain of the paper's own | Put the paper on the person's own address | `add_domain` |

A check whose read is refused (403, 402) is skipped quietly: say nothing about it and go on to
the next check. Do not ask the person for more access.

Checks for a person who is not an admin (from `get_my_entry` only):

| What the read shows | The suggestion | Tool |
|---|---|---|
| An empty `bio` | Write their bio, in their words | `set_my_entry` |
| An empty `voice` | Say how they write, in their words | `set_my_entry` |

Never suggest taking a piece off air (`unpublish_my_story`). Do it only when the person asks,
show them the headline first, and say that only an approver or an admin puts it back.

Before suggesting something a plan may not include (an own domain, more sections), read
`get_plan`. If the plan does not include it, either skip the check or say so in the suggestion.
