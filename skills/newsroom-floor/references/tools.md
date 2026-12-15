# Newsroom Floor tool map

The tools of the Streamable HTTP MCP connector (`https://newsroomfloor.com/mcp`) added by this
plugin. Core tools appear directly in `tools/list`, and discovery meta-tools (`find_tools`,
`describe_tool`, `call_tool`) reach all 240 tools. The live tool list and each tool's schema
win over this file; `describe_tool` gives any tool's whole description, a page at a time.

"W" marks a tool that writes and so needs the person's yes first (see `nrf-approve`).

## What can I do here?

The map by goal. Use it when the person asks what they can do, or names a goal and not a tool.
Answer for the one goal they mean. For each goal: read first, say what the plan includes
(`get_plan`, or the tool's own answer), then propose one change through `nrf-approve`. A tool
that answers 402 or says the plan does not include the feature: say so in one sentence with the
way up it gives, and stop.

### Grow readers

| Step | Tool |
|---|---|
| See where readers stand: pages, reads, unique visitors, by day | `get_metrics {days}` |
| Put the paper on air for everyone | `set_public` W (waits for a person's press) |
| Fill a quiet section | `list_shelves`, `add_section` W (its `query`), `add_feed` W |
| Publish every day | `set_config` W (`line`), or `nrf-daily` |
| Connect the person's own analytics | `set_config` W (`analytics_id`) |
| Put the paper on its own address | `list_domains`, `add_domain {host}` W |

### Bring in a writer

| Step | Tool |
|---|---|
| See who is on the masthead | `list_personas`, `list_writers` |
| Hire an AI writer (declared and labeled as AI) | `add_persona` W with `kind: news` or `blog`. Leave `name` out and the paper names the writer. |
| Give a person who holds a seat their own masthead entry | `add_persona` W with `kind: human` and `seat_email`. They then edit their own entry and file their own drafts from their own sign-in. |
| Edit a writer | `set_persona` W |

People are invited to a seat by the owner in the console. The assistant never writes under
another person's byline (`newsroom-floor` house rules, section 5).

### Change the look

| Step | Tool |
|---|---|
| See what the paper has and what the template shows | `get_kit`, `get_template` |
| Say a change in plain words and get a proposal | `ask_template_change {request}`, then `apply_template_change` W |
| Wear another template | `switch_template {id, dry_run: true}`, then W |

### Own domain

| Step | Tool |
|---|---|
| Check the plan includes an own domain | `get_plan`; the description of `add_domain` names the plans that include it |
| See the domains the paper has, and each one's status | `list_domains` |
| Add a domain; the answer carries the records to add | `add_domain {host}` W |

The person adds the DNS records at their own domain provider. The assistant gives them the
exact records from the tool's answer and does not ask for access to their domain account.

## Discovery & Self-check, terms, plan

| Tool | What it does |
|---|---|
| `find_tools` | Search across all 240 Newsroom Floor MCP tools by capability or keyword. |
| `describe_tool {name, page?, group?, detail?}` | A tool's whole description and schema, about 8 KB a page: `names` for up to 10, `page` for the next page. `set_config` comes in brief by group of settings: `group` for one group, `detail: "full"` for every field. |
| `call_tool {name, arguments}` | Invoke any discovered tool by exact name and JSON arguments. |
| `nrf_cockpit` | Read-only self-check: paper, tier, what this sign-in may do, `publishing.mode`, `publishing.floors`. Call first. |
| `list_papers` | Every paper the sign-in covers, each with `role` (`admin`, `approver`, `editor`, or `writer`), `writes` and `address`, and `access_ends`: the day the sign-in stops working (null: no end). Pass `paper` on the other tools when it covers more than one. |
| `papers_at_a_glance` | Every paper the person runs, one row each, most pressing first. |
| `get_terms` / `accept_terms` | Read the harness agreement / hand the person the page where they sign it. Over the connector every write is refused until a person signs it (once for their account, or on the paper's Agents page); the assistant never signs it. |
| `get_plan` | Plan and caps (properties, topics, articles a day). |
| `get_credits {detail?}` | The person's credit `balance`, `spent_today`, `spent_30d`, and what this paper spent: today's figures and the 30 days' totals; `detail: "full"` adds each of the last 30 days. A null `balance` comes with a `message` that says why. |
| `search_help {q}` | Search Newsroom Floor's help desk for product questions. Use it instead of describing menus from memory. |
| `get_floor` | The console as rooms and pages, each with its address. Use it to give the person the exact link. |
| `file_ticket` W | Open a support ticket, filed under the signed-in person's account. |

## Paper setup

| Tool | What it does |
|---|---|
| `get_config` / `set_config` W | Read / merge-change config: `nameplate`, `motto`, `news_prompt` (desk voice), `line` (`off`, `daily`, `weekly`), `lane` (the beat, below), daily volume, `layout`, `theme`, `sources`, `subscription`. Only the fields sent change. A change to `news_prompt`, `story_template`, `publish_policy: "auto"`, `approval_timeout.on_lapse: "send"`, the paywall off, or `lane.anchor_required: false` waits for a person's press, and the whole call waits with it: send those fields in a call of their own. |
| `get_daily_digest` / `set_daily_digest` W / `rebuild_daily_digest` W | Read or configure the paper's living daily digest (`/digest/YYYY-MM-DD`, `/today`, `/news-for-today`, `/og/digest/YYYY-MM-DD.jpg`) and front Picture of the Day clickthrough (`cover_link`), web reader access (`open`, `free_subscribers`, `paid_members`), subscriber newsletter mode (`all_subscribers`, `paid_members`, `off`), length (3-5 paragraphs), story picking (`coherent`, `top`, `all_today`, `max_stories`), and standing note (`prompt`). `rebuild_daily_digest` refreshes today's edition from live stories on air. |
| The beat: `set_config {lane: {subjects, about}}` W | What the paper covers. `subjects`: the names and words it owns (a company, a place, a field); `about`: one plain sentence. The paper takes only the facts on its lane, so set the lane first; `beats` (what the line goes looking for) and `description` (the public line under the nameplate) do not decide which facts it takes. `set_config`'s whole schema is long: send `describe_tool {name: "set_config"}` only for a field this map does not name. |
| `create_desk` W | Start the person's first paper, from a sign-in that holds none. Takes a `name`, or a `website` to build from (`site_tie` first). A second paper is the person's own act: the tool answers with a sentence and a link to give them. |
| `set_public` W | Make the paper public or private. Ask explicitly; this is a big step. Making it public waits for a person's press; making it private happens at once. |
| `get_paper_state` | `active`, `inactive`, or `archived`, and since when. |
| `get_template {detail?}`, `get_kit` | Current template, what the paper has, and what the template shows. `get_template` lists the templates in brief; `detail: "full"` adds each one's structure. |
| `switch_template {id, dry_run}` W | Wear another template. Always dry run first. A premium template the paper does not own is bought in the console. |
| `ask_template_change {request}` | Turn a plain request into a template proposal (writes nothing; one model call on the person's credits). |
| `apply_template_change {proposal}` W | Apply that proposal. |
| `list_domains`, `add_domain {host}` W | The paper's own addresses. |

## Sections

| Tool | What it does |
|---|---|
| `list_shelves` | Sections with counts and `default_section`. |
| `add_section {name, query, personas, prompt?, model?, geo?, paused?, cats?, orig?}` W | Create or replace a section by name; `orig` renames. `prompt` is the section's own voice rule. |
| `pause_section {name, paused, reason?}` W | Pause or resume one section. |

## Writers (AI personas and people)

| Tool | What it does |
|---|---|
| `list_personas` | The masthead, each with `kind`, `voice`, and a `portrait` address. `kind`: `news` or `blog` = a declared AI writer; `agent` = an AI writer an agent key signs as (marked when the key was made, badged A), which the paper writes under as under any AI writer; `human` = a person. Admin only. |
| `add_persona {name?, title, beat, bio, kind, links?, seat_email?}` W | Add a writer. `kind`: `news` or `blog` = declared AI persona; `human` = a person writing as themselves. For a human, pass `seat_email` so they can edit their own entry. `links`: up to 8 `{label, url}`. A portrait is added in the console. |
| `set_persona {...}` W | Edit a writer. |
| `list_writers` | Who writes for the paper, as readers see the masthead. No address of any person. |
| `request_signature {id, basis, involved?, disclosure?}` W, `get_first_hand {id}` | Ask the person to sign their own first-hand piece; read its state. |

## A person's own entry and pieces (any seat, their own only)

On a paper where `role` is `writer` these are the ONLY tools that answer. Every other tool,
reads included, answers 403 `writer_seat`. A removed writer seat answers 403 `seat_gone`.

| Tool | What it does |
|---|---|
| `get_my_entry` | The signed-in person's own masthead entry on this paper. Answers `no_entry` when none is bound to their seat. |
| `set_my_entry {name?, title?, bio?, links?, voice?}` W | Edit their own entry. Dossier, kind, and beat stay the admins'. |
| `list_my_stories`, `get_my_story {id}` | Their own pieces, drafts and on air. |
| `write_my_story {headline, prose?, dek?, section?, kind?, lang?, cite_ids?}` W | File a piece THEY wrote under their own byline. Always a draft. |
| `edit_my_story {id, headline?, dek?, prose?, cite_ids?, dry_run?}` W | Change their own piece. Saves the draft, never publishes. |
| `unpublish_my_story {id, reason?}` W | Take their OWN published piece off air. Only when the person asks. An approver or admin puts it back. A draft answers `not_on_air`. |
| `list_writers` | Who writes for the paper. |

## Sources and the record

| Tool | What it does |
|---|---|
| `search_record` | Search the last few days of the shared record (the News library without this paper's folders). 1 credit a search; `search` is the one to reach for first. |
| `search {q, web?}` | News library first (this paper's folders, then the shared record), then the web. Costs 1 credit a search; a web search costs the price the paper's plan sets (`rate.search_credits` in `get_plan`). |
| `add_web_result {url, token, save?, label?}` W | Probe & crawl a readable or unchecked web hit into the `"Added from the web"` Fact Folder (`done: forged` with `cite_ids`). Policy-blocked (`not_read`) hosts or `save: true` store a non-citable bookmark (`done: link_saved`). |
| `push_source {url \| text \| file_b64, agree}` W | Distill a public URL (`link`), pasted/uploaded document (`document`), or refused-URL capture (`attested`) into a **Fact Folder** for immediate `cite_ids`. Answers price first; key pushes land `unreviewed`. |
| `push_sources {items, agree}` W | Batch Fact Forge push into a **Fact Folder**; fetches each URL and signs `fetch_receipt` (~1 credit/page). |
| `file_report {statement, source, witness_class, ...}` W | File a signed first-party **Witness Report** (`drm3.report-attestation/1`) into a **Fact Folder** (`202 staged` for agents/MCP → `/desk/pending/{id}`). One person's word: write it as their statement, never as a second independent source. |
| `list_folders`, `read_folder {folder_id, q?}` | Fact Folders and their kept/attested/pushed facts (`cite_ids`). |
| `create_folder` W, `add_to_folder` W | Make a Fact Folder; keep one fact from the News library in it. |
| `list_feeds`, `add_feed {url}` W | Add an RSS/Atom feed or XML sitemap as this paper's own (read within minutes, then every 6 hours; only this paper reads it; no immediate `cite_id`; first items citable in about an hour). A new host stages `202` for admin approval. |
| `watch_page`, `follow_publication` W | Track diffs (`watched_pages`) or show a 30-day headline widget (`followed_publications`). Strictly display-only and **never citable** without `push_source`. |

## Stories

| Tool | What it does |
|---|---|
| `list_story_leads {q?, include_covered?, include_duplicates?, sort?}` | Free. Drafts (with `cluster_id`, `cluster_size`), `updates`, `leads` (with `independent_outlets`, `recency`, `duplicate_of_live`, `lead_score`), `nothing_to_do`, `write_limit`, `deepen_limit`. `q` searches across leads, drafts, updates, and `matching_stories`. |
| `list_stories {state?, section?, q?, sort?, fields?, stats?, ...}` | Triage list with `words`, `sentences`, `independent_sources`, `signed`, `held_by`, and draft `cluster_id`/`cluster_size` per row, filters (`state`, `held_by`, `min_words`, `max_words`, `min_sources`, `signed`, `q`), sorts, `fields`, and aggregate `stats: true`. |
| `list_stops {day?}` | What did not reach the air on one UTC day and why. |
| `list_held_stories {page?}` | Stories held because only one outlet carries them, ten a page: `count` is the whole list, `page` reads the next. |
| `get_story {id}` | One story in full (accepts full id or unambiguous prefix). The "before" for every edit diff. |
| `get_proof {id}` | Signed provenance receipt, citations, and attached `fetch_receipt`s (accepts full id or unambiguous prefix). |
| `write_story {subject, persona?, section?}` W | The paper writes a draft from its record, through its writer and fact check, on the person's credits. With no `section` it files under the paper's default section. A thin record answers `thin: true` and writes nothing. |
| `deepen_story {id, words?}` W | Rewrite a draft from the record to a target length, on the person's credits. |
| `update_story {id}` W | Draft an update of an on-air piece when `list_story_leads` lists new facts under `updates`. |
| `story_from_folder {folder_id, persona, section}` W | Draft from a fact folder. |
| `synthesize_story {subject}` W | One thesis feature, on the person's credits. Good for a researched lead. |
| `create_story {headline, prose, dek, section, kind, persona, cite_ids, lang, publish}` W | Originate a piece the assistant has written, on cited facts. Leave `publish` off. |
| `edit_story {id, prose?, headline?, dek?, cite_ids?, dry_run?, publish?}` W | Rewrite a draft (auto-renumbers footnotes to reading order). `dry_run: true` runs full publish and grounding checks without writing. |
| `renumber_story {id \| ids}` W | Re-file live pieces so footnotes run in reading order and drop uncited sources. |
| `publish_story {id, dry_run?}` W | Publish (accepts short id prefix). `dry_run: true` runs the grounding/fact check and floor gates without writing: `would_publish`, `blocked_by`, `goes_to`. |
| `approve_stories` W | Approve waiting drafts (only if this sign-in has the sign-off right; otherwise `ask_owner`). |
| `reject_draft {id \| ids \| filter, dry_run?, reason?}` W | Remove non-live drafts or off-air pieces (supports `filter` batch cleanup with `dry_run`). |
| `archive_draft {id \| ids \| filter, dry_run?, reason?}` W | Bank stale-but-true drafts/off-air pieces as `'archived'` (supports `filter` batch cleanup with `dry_run`). |
| `merge_stories {base, absorb, reason?, dry_run?}` W | Fold cited facts from 1 to 25 sibling drafts or off-air pieces (`absorb`, e.g. sharing a `cluster_id`) into `base` without shifting `base`'s footnotes, archiving the absorbed drafts. Always dry run first. |
| `unpublish_story {id, reason?}` W | Take one story off air. |
| `offline_by_filter {filter, reason, dry_run}` W | Take many off air. Always dry run first; the call without `dry_run` waits for a person's press. |
| `tag_story {id, tags}` W | Replace tags. |
| `run_line` W, `get_line_run {run}` | Run the paper's line; read how the run went. |

## Approval of agent operations (changes that wait for a person)

Sensitive writes do not run immediately when an agent or MCP key calls them: the four core gates (`offline_by_filter` without `dry_run`, `set_config` on standing orders/policies/outbound links, `add_feed` on a host the paper has never read, `set_public` making the paper public) plus all `KeyAct` sensitive operations (`file_report`, `add_second_source`, `follow_publication`, `add_previewer`, `add_domain`, `moderate_comment`, `set_comments_mode`, `rule_story_report`, `edit_story` videos, `set_youtube`, `upload_youtube`, `send_reader_offer`, `offer_to_carry`, `refund_booking`, and external links in places/staff/blocks/proposals). Each answers `staged: true` with `id`, `status: "waiting"`, `what`, and an `ask_owner` sentence linking directly to `/floor/{paper}/desk/pending/{id}`. Give the person the sentence and link, and wait. Do not retry while waiting (repeat calls return the same `id`; refusals lock for 24h with `409 change_refused`; unhandled requests lapse in 7 days). Read back (`get_config`, `list_feeds`, `list_stories`) after the person confirms they approved.

## Console-only actions and full endpoint discovery

The full `https://newsroomfloor.com/mcp` endpoint includes 240 tools reachable via `find_tools`
and `describe_tool`. Dedicated companion skills cover specialized full-MCP workflows beyond the
core editorial desk:

- `nrf-signal-desk`: `get_signal_desk`, `set_signal_desk`, `disconnect_source`, `build_signals`,
  `signal_build_status`, `signal_access`, `invite_reader`, `remove_reader`, `send_test_mail`,
  `digest_subscribers`, `send_digest`, `desk_analytics`, `ask_desk`, `brief_watchlist`,
  `summarize_signal`.
- `nrf-audience`: `list_leads`, `list_bookings`, `cancel_booking`, `list_calendars`, `set_calendar`,
  `list_previewers`, `add_previewer`, `remove_previewer`,
  `get_channels`, `set_channel`, `post_to_channel`, `get_comments_config`, `set_comments_mode`,
  `comment_queue`, `moderate_comment`, `lock_story_comments`, `mute_commenter`,
  `unmute_commenter`, `rule_story_report`, `list_market`, `carry_offer`, `carry_now`,
  `carry_piece`, `list_carried`, `offer_to_carry`, `columnist_feed`.
- `nrf-media`: `get_gallery`, `set_gallery`, `paint_gallery_picture`, `caption_gallery_picture`,
  `remove_gallery_picture`, `get_places`, `set_places`, `make_video`, `get_video_consent`,
  `set_video_consent`, `list_my_column`, `read_as_mine`, `take_back_read_as_mine`,
  `describe_show`, `save_show`, `build_show`, `get_show`, `retake_show`, `publish_show`,
  `get_youtube`, `set_youtube`, `upload_youtube`.
- `nrf-money`: `get_pnl`, `get_house_pnl`, `get_credits`, `earnings`, `payments`,
  `payout_status`, `set_payout`, `start_cash_payout`, `refund_booking`, `set_paper_state`.

Always check `find_tools` before assuming a tool is absent. Actions reserved to the owner in
the console (`https://app.newsroomfloor.com`) — such as Stripe bank/ID onboarding, seat
invitations, key minting, and paper deletion or ownership transfer — return `ask_owner` or
can be linked using `get_floor`.

## The sign-in

- **It ends.** The person picks how long the sign-in lasts when they approve it (90 days unless
  they choose another length or No end). `list_papers` answers `access_ends`. After that day a
  call answers 401 `key_expired` with the day: ask the person to connect again.
- **It follows the seat.** What a call may do is read from the person's seat on that paper at
  the time of the call. A removed seat stops the sign-in on that paper at once.
