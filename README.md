# Fleet Compliance — feature design / prototype

A standalone mobile feature for **looking vehicle paperwork up on demand**: every vehicle in one
register, with **daily walk-around checks** and **12-week safety inspections**.

This is a lookup, not a compliance chaser. The job it does is: someone — a client, an inspector, a
site office — asks to see a check, and the user finds the vehicle and shows or sends the sheet. It
deliberately does **not** nag, count down, or plan work.

Brand-neutral — no client identity, no surrounding app shell. It opens directly on the feature so
the design can be judged on its own, and the palette can be swapped for whichever product it
lands in.

## The screens

1. **Register** — opens straight onto every vehicle, **grouped by type** (Artic, Grab, Low Loader,
   Rigid, Road Sweeper, Tipper, Van) so you're scanning a short list. Each card leads with the
   registration — the thing you're actually given — then make and VIN, then both checks with their
   dates and a quiet status pill.
2. **Search** — registration, VIN or make.
3. **Vehicle detail** — identity, status, keeper, then a card per check with last done, next due and
   the sheet itself: *Open check sheet* for a daily, *Open inspection sheet* for a 12-week. One
   footer action: *Share compliance record*.

Checks are listed most frequent first — daily, then 12-weekly.

Each cadence is shown in its own terms rather than as one uniform countdown: a daily check reads
*Done today · 06:40* / *Due today* / *Not done*; the 12-week inspection keeps a full date and a day
count. A countdown in days is meaningless on a daily item, so it isn't used there.

## Deliberately not included

**No plant side.** GA1 thorough examinations and weekly GA2 checks were built and then removed —
this is a vehicle-only feature. The engine underneath is still interval-agnostic, so a plant half
is re-addable as data plus rules rather than as new screens.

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

- **Intervals are defaults, not law as coded**: daily walk-around check (1 day), safety inspection
  84 days. If any vehicle runs a 6- or 8-week inspection cycle, that becomes a per-vehicle setting.
- Warning windows: 14 days on the 12-week inspection. A daily check has no warning window — it is
  done today or it isn't.
- The daily check is attributed to the **driver** and the inspection to the **workshop**; both are
  single strings in `EXAMINER` if that's wrong.
- `TODAY` is pinned to **26 Aug 2026** so the demo stays stable; a real build uses the current date.
- Sample data is 8 vehicles covering overdue, due soon, valid, off-road and sold.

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

- `index.html` — the prototype, standalone (no build step)
- `artifact.html` — same page as an Artifact body, for the shareable link
- `server.js` — static file server, binds `process.env.PORT`, answers `/healthz`
- `railway.json` — Railway build/deploy config (Nixpacks, `npm start`, health check on `/healthz`)
