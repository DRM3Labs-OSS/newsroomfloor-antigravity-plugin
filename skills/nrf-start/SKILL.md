---
name: nrf-start
description: >
  Use this skill when the user says "start a paper", "start a newspaper", "set up my paper",
  "launch a newsroom", "turn my website into a paper", "I have an idea for a paper", "get me to
  a first front page", runs nrf-start, or is using Newsroom Floor for the first time. It takes
  the user from an idea or their own website to a first front page.
---

# Start a paper

Follow the `newsroom-floor` house rules and the `nrf-approve` skill for every write.

The person may give an idea ("a paper about coastal fisheries in Maine"), their own website, or
nothing yet.

## Step 1: Check the connection

1. Find the paper (`newsroom-floor` house rules section 1) and call `nrf_cockpit`.
2. If Newsroom Floor tools are not in the session at all, tell the person to connect the
   Newsroom Floor MCP connector (`https://newsroomfloor.com/mcp`) and sign in with their own
   Newsroom Floor account, then start again.
3. If `nrf_cockpit` reports no paper, or a plan that does not include the connector: say so in
   ONE sentence with the link the tool answered with (fallback `https://newsroomfloor.com/agents`).
   Then still help: work through steps 2 to 4 in the conversation as a plan the person can
   carry into the paper once it exists. If a `create_desk` tool is available and its schema
   allows creating the paper from this sign-in, offer to create it (with approval). It starts
   the person's first paper only; a second paper is the person's own act, and the tool answers
   with the link to give them.
4. If the paper exists, note what is already set up (`get_config`, `list_shelves`,
   `list_personas`, `list_feeds`, `list_stories`). Do not redo what is there; offer to improve
   it instead.
5. Read `get_terms`. If the harness agreement has not been signed for the account or paper, no
   write runs: give the person the `ask_owner` sentence and link as the house rules say, and wait.
   Signing once for their account covers every paper they administer; they sign it, never the
   assistant.
6. Read `get_plan` so the proposal stays within the plan's caps (sections, articles per day).

## Step 2: Understand the paper

From an idea: ask at most three short questions, only where the idea leaves it open: who reads
it, where (geography), and how often it should publish. Skip any the person already answered.

From a website: inspect the site (using `search_web` or an available web fetch tool for the home
page, about page, and a few recent posts). Draw out the subject, audience, place, tone, and the
sources the site itself relies on. Do not copy the site's text into the paper. If the paper is
new and `create_desk` or the paper-creation route accepts a `website`, prefer letting Newsroom
Floor build from the site and then review what it made.

## Step 3: Propose the paper (one change set)

Draft the whole setup as one change set for approval, each part as `before → after`:

- **Nameplate and desk voice:** `set_config` with `nameplate`, `news_prompt` (house voice in a
  few plain rules), daily volume within plan caps, and the `lane`: subjects and anchor words
  that keep coverage on topic. The desk voice (`news_prompt`) waits for the person's press on
  the paper's desk once sent: send it in a `set_config` call of its own, after the rest, and
  give the person the link the answer carries.
- **Sections:** 3 to 6 sections (fewer if the plan caps it), each with a `query`, the personas
  that write it, an optional section `prompt`, and `geo` where place matters.
- **Writers:** ask who writes the paper: AI writers, the person and people they know, or a mix.
  - AI writers: `add_persona` with `kind: news` or `blog`, a title, beat, and a bio that says
    plainly it is an AI writer. Leave `name` out and the paper names the writer itself. No
    invented credentials. A portrait is added later in the console.
  - People (the person themselves, colleagues, contributors): `add_persona` with `kind: human`
    and `seat_email` for each, using only names and details the person gives. Then the owner
    sends each an invite from the console; once seated they sign in with their own account and
    file by hand. Do not name a human as a section's writer (Newsroom Floor refuses it);
    sections that run on the line need an AI writer, and people file into any section by hand.
  - If the person has their own notes, drafts, or archive, plan to file them as sources so AI
    pieces are written from what they want.
- **Sources:** feeds (`add_feed`) and public URLs (`push_source {url, agree: true}` or
  `push_sources`) that cover the lane. Always submit public URLs so Newsroom Floor fetches the page
  and signs its `fetch_receipt`. Each feed on a site the paper has never read waits for the person's
  press on the paper's desk: say so in the change set. Find candidate sources with `search` and web
  search, and list each with why it fits. From a website, include the site's own feed if it has
  one, and the person's own documents (`push_source` with `text` or `file_b64` when not on a public
  URL, or only if URL fetch fails first).
- **Look:** offer a template from `get_template` (with `try_urls` to preview). A banner and
  pictures are made in the console. Note anything that costs credits.

Show it, ask, and apply only what is approved, in this order: config -> personas -> sections ->
sources -> look.

## Step 4: First pieces and first front page

1. Call `list_story_leads`. If sources are still being read, say the record is filling and that
   the paper will have leads shortly; do not invent pieces.
2. Propose 3 to 5 first pieces across sections from the leads (subject, section, persona, the
   facts in the record behind each). On approval, use `write_story` (or `story_from_folder` /
   `synthesize_story` for a lead feature). Answers of `working` are normal.
3. When drafts exist, show each as a short summary with sources and run `publish_story` dry
   runs. Publish only what the person approves. Held pieces are success: link to the approval
   queue.
4. Ask before `set_public`. A new paper may stay private until the person is happy with it.
   Making it public waits for the person's press on the paper's desk: give them the link the
   answer carries.
5. Close with the paper's links (the public paper and `/floor/<paper>`), what is on air, what
   waits, and one next step: usually `nrf-daily` to keep the paper running each day. Say that
   in each later session the assistant does what they ask first and then says what waits for
   them (`nrf-brief`).
