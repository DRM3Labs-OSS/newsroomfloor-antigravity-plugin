---
name: nrf-money
description: >
  Use this skill when the user asks about a Newsroom Floor paper's P&L, revenue, credit
  balance, credit spend, reader subscriptions, members-only columns, Stripe cash payouts, or
  pausing/archiving a paper to stop spending credits.
---

# Money, Credits, Payouts & Paper State

Follow the `newsroom-floor` house rules and the `nrf-approve` skill for every write. Agents
never transfer money, mint keys, or alter payout destinations away from the owner's own wallet
or bank.

## 1. Paper P&L and house books (`get_pnl` / `get_house_pnl`)

- `get_pnl`: Financial statement for one paper (gross reader revenue from subscriptions,
  passes, and gifts; net revenue after refunds, card fees, and DRM3 share; credit usage, in
  credits and never in dollars, since credits are not money; wallet draw order: granted
  credits, plan allowance, earned credits, bought credits, card charges; cash cost; net margin;
  cost per piece).
- `get_house_pnl`: Rolled-up P&L across every paper the signed-in person administers.

## 2. Credit balance & pacing (`get_credits`)

- Call `get_credits` (keep `detail` brief unless the user asks for the 30-day breakdown with
  `detail: "full"`).
- Report:
  - `whose`: `"owner"`, `"seat"` (a non-owner seat's own credits, not the paper's line), or
    `"unknown"`.
  - `balance`, `owed`, `deficit_paid_today`, `spent_today`, `daily_allowance`, and
    `paper_spend`.
  - If `balance` is `0`, AI runs on DRM3 credits stop until refill or purchase (`owed` is paid
    first from the next 00:00 UTC daily allowance).
  - If `balance` is `null`, report `reason` (`no_owner`, `key_maker_unknown`, `lane_off`) and
    `message` verbatim rather than guessing numbers.

## 3. Reader earnings & cash payouts (`earnings` / `payments` / `payout_status` / `set_payout`)

- Read gross cash/credits collected (`earnings`), individual reader payments (`payments`), and
  current payout readiness (`payout_status`).
- Switch between DRM3 wallet credits and bank payouts with `set_payout {method: "credits" |
  "cash"}` (after owner approval).
- Switching to `cash` requires one-time Stripe bank + ID verification: call `start_cash_payout`,
  which emails the Stripe onboarding link strictly to the paper's owner (the link is never
  returned to the agent, and no agent can complete Stripe verification). Poll `payout_status`
  until cash reads ready.

## 3b. Paid appointments, Direct Charges & refunds (`refund_booking`)

- Once Stripe payouts are ready (`payout_status` active with Express charges and payouts enabled),
  set `schedule.price_cents` (>= 100), `currency` (`"usd" | "eur" | "gbp"`), `pay_kind`
  (`"full" | "deposit"`), and `policy` (`"24h" | "flexible" | "non_refundable" | "custom"`) via
  `Settings > Contact & Appointments` or `set_config`.
- Client payments run via Stripe Connect Direct Charges to the operator's Express account, with
  laddered platform fees (`15%` Solo/Free, `10%` Publisher, `5%` Operator, `3%` Agency).
- Full or partial refunds reverse the proportional platform fee share and can include a personal
  note emailed to the client. Over MCP/REST, `refund_booking {id, amount_cents?, cancel?, note?,
  dry_run: true}` previews refundable balance and fee reversal; un-dry-run refunds return
  `ask_owner` (Approval of Agent Operations) linking to `Readers > Bookings`.

## 4. Subscriptions, members' column & pausing spend

- **Members' column:** With `subscription.on` enabled, `set_config {members_column: "<column
  name>"}` makes that column members-only from day one while keeping regular news free for
  7 days (confirm before changing paywall settings; disabling the paywall waits for an admin
  press on the desk).
- **Pause or archive a paper (`get_paper_state` / `set_paper_state`):**
  - `set_paper_state {state: "inactive"}`: Immediately stops the line, translations, video
    editions, watches, mail, and social posts without deleting anything (stops all credit
    spend).
  - `set_paper_state {state: "archived"}`: Pauses and files under Archive on Home.
  - `set_paper_state {state: "active"}`: Resumes a paused or archived paper (`402 plan_ended`
    if a pilot/comp plan expired).
  - Deleting a paper is owner-only in the console (`https://app.newsroomfloor.com`).
