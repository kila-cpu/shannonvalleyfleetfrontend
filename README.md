# Fleet Compliance — feature design / prototype

A standalone **desktop** feature for **looking vehicle paperwork up on demand**: every vehicle in
one register, with **12-week safety inspections** and the **service log**.

This is a lookup, not a compliance chaser. The job it does is: someone — a client, an inspector, a
site office — asks to see a check, and the user finds the vehicle and shows or sends the sheet. It
deliberately does **not** nag, count down, or plan work.

Brand-neutral — no client identity, no surrounding app shell. It opens directly on the feature so
the design can be judged on its own, and the palette can be swapped for whichever product it
lands in.

## The screen

One screen, three regions — no navigation, because on a desktop you never need to leave the list.

1. **App bar** — the feature name, the as-at date, and search (registration, VIN or make).
2. **Type rail** (left) — All vehicles plus one row per type, each with a count. This is where the
   fleet gets divided up; on mobile the same job was done by grouped card headings.
3. **Table** (centre) — one row per vehicle, with the two records as **columns**: 12-week
   inspection and Service. Overdue and due-soon cells are shaded, and the row carries a severity
   stripe on its left edge. Every column sorts, both directions. **Clicking a record cell goes
   straight to that record's full history**; clicking anywhere else on the row opens the overview.
4. **Detail panel** (right) — opens on row select and the list stays put, with the selected row
   held highlighted. It has two levels:
   - **Overview** — VIN, type, status, odometer, then a card per record with last done / next due,
     *Latest sheet*, and *All N records*.
   - **Record history** — every completed inspection or service for that vehicle, most recent first,
     each with its date, reference, who signed it, and a **View inspection sheet** / **View service
     sheet** button underneath it. A 12-week inspection carries its outcome (no defects / defects
     rectified / advisory noted); a service carries the odometer reading it was done at. The back
     arrow returns to the overview.

   *Share compliance record* sits in the footer of both levels.

Escape closes the panel; rows are keyboard-reachable and open on Enter or Space.

Both records are date-based, so both columns read the same way: next due date plus a day count. The
12-week inspection runs on a fixed 84 days; the service runs on **calendar months**, so its next
date lands on the same day of the month rather than drifting.

Sample history is generated backwards from each vehicle's last recorded date at its own interval —
nine inspections and seven services per vehicle — so the drill-in has something real-shaped to show.

## What changed from the mobile version

The mobile build is in git history at `0436aef`. Moving to desktop was a redesign of the
presentation, not a port — the rules engine is unchanged:

- **Cards became a table, and the two checks became columns.** This is the real desktop win: you
  can read every vehicle's inspection and service state down two columns instead of opening each
  card.
- **The drill-down became a side panel.** A phone pushes a new screen because there's no room for
  two; a desktop keeps the list visible and puts the detail beside it.
- **Grouped headings became a filter rail.** Sorting and grouping fight each other in one table, so
  the division moved into the rail and the table stays a flat, sortable grid.
- **Sorting was added.** It has no real mobile equivalent, and it's how people actually interrogate
  a table.
- **A colour key was added** to the header. Worth its space in a dense grid; it wasn't on mobile.
- **A full dark palette was added.** The page now fills the viewport, so a white sheet on a dark
  desktop would be jarring. Every colour is a token defined in all three theme states.

## Deliberately not included

**No keeper column.** Who holds the vehicle was in an earlier draft and was removed; it also came
out of the search, since searching a field you can't see is confusing. The odometer took its place
in the panel.

**No daily walk-around check.** It was built and then swapped out for the service log. If both are
wanted the engine takes any number of records per vehicle — but a third column starts to crowd the
table, and a daily item needs the *Done today / Not done* treatment rather than a date, because a
countdown in days says nothing useful about it.

**No plant side.** GA1 thorough examinations and weekly GA2 checks were built and then removed —
this is a vehicle-only feature. The engine underneath is still interval-agnostic, so a plant half
would return as data plus rules; on desktop it would most naturally be a second group in the rail.

**No status tiles, no overdue banner, no reminders, no planner.** All four were in an earlier draft
and were removed: they belong to a compliance-chasing tool, and this is an access tool. A red
count on the home screen and a "book it" button change what the feature is for.

**No booking.** Raising a job card is a workflow action, not access, so the per-check *Book*
buttons went with the rest. The primary action on an asset is now getting at its document.

**No CVRT, and no "next due" summary row.** CVRT was dropped as out of scope; the summary row on
the asset detail was removed as redundant, since every check card already shows its own next date.

## Design decisions

**Colour means compliance, nothing else.** Chrome and actions are a neutral steel; red, amber,
green and grey are reserved for status. That removes the usual collision between a brand accent
and a traffic-light state. Status is still shown — if you are handing someone a certificate you
need to know whether it is still valid — but it is stated quietly rather than raised as an alarm.

**Status is derived, never typed.** Overdue / due soon / valid / no record are computed from the
last recorded examination plus the interval. There is no status field to go stale, so the screen
can never disagree with the certificates behind it.

**"No record" is a distinct state** from expired, for a vehicle that has never had a check
recorded. No sample vehicle is in that state now that the plant examples are gone, but the state is
still handled.

**Off-road and sold vehicles stay in the register**, with no toggle. An old certificate for a
disposed vehicle is exactly the kind of thing someone asks for after the fact, so hiding it would
defeat the point of a lookup. They carry a grey stripe and are labelled by their own status —
*Sold*, *Off-road* — in place of a compliance state, so red still only ever means an in-service
vehicle that has lapsed. Their check rows still show the real dates, which is what you'd be asked
to produce.

## Assumptions to confirm

- **The service interval is time-based here — 6 months — and that is the assumption most likely to
  be wrong.** Plenty of fleets service on **mileage** (every 25,000 or 30,000 km) rather than on a
  date. That is a different rule shape: it needs a current odometer reading per vehicle, which has
  to come from somewhere and goes stale in a lookup tool. Worth settling before this gets built.
  The odometer is already carried per vehicle and per service record, so the data is half of the
  way there — what's missing is where a live reading comes from.
- **Inspection outcomes and service odometer readings in the history are invented sample values.**
  They are there because a history list of bare dates and references is thin, and because "was
  there a defect on that inspection?" is a question people actually ask. Whether real records carry
  those fields is worth checking.
- Safety inspection is 84 days. If any vehicle runs a 6- or 8-week cycle, that becomes a
  per-vehicle setting.
- Warning windows: 14 days on the 12-week inspection, 30 days on the service.
- Both records are attributed to the **workshop**; single strings in `EXAMINER` if that's wrong.
- `TODAY` is pinned to **26 Aug 2026** so the demo stays stable; a real build uses the current date.
- Sample data is 8 vehicles covering overdue, due soon, valid and sold.

## Run locally

```bash
npm start
```

Then open http://localhost:3000

## Deploy

Railway builds this with Nixpacks and runs `npm start`. There is no build step and no environment
variables are required — `server.js` serves the directory statically on `process.env.PORT` and
answers the health check on `/healthz`. Pushing to `main` is enough to trigger a deploy once the
repo is connected to a Railway service.

## Files

- `index.html` — the desktop prototype, standalone (no build step)
- `artifact.html` — same page as an Artifact body, for the shareable link
- `server.js` — static file server, binds `process.env.PORT`, answers `/healthz`
- `railway.json` — Railway build/deploy config (Nixpacks, `npm start`, health check on `/healthz`)
