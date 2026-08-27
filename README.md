# Fleet Compliance — feature design / prototype

A standalone mobile feature for **looking paperwork up on demand**: every machine and vehicle in
one register, with annual **GA1** thorough examinations and **weekly GA2** checks for plant, and
**daily walk-around checks** plus **12-week safety inspections** for vehicles.

This is a lookup, not a compliance chaser. The job it does is: someone — a client, an inspector, a
site office — asks to see an examination, and the user finds the asset and shows or sends the
certificate. It deliberately does **not** nag, count down, or plan work.

Brand-neutral — no client identity, no surrounding app shell. It opens directly on the feature so
the design can be judged on its own, and the palette can be swapped for whichever product it
lands in.

## The screens

1. **Pick a side of the fleet** — Plant or Vehicles, with a count of each. The two halves keep
   completely different paperwork (GA1 + weekly GA2 vs daily check + 12-week inspection), so choosing first
   means you never scan past assets that can't be what you're looking for.
2. **Register** — the chosen half, **grouped by category** (Excavator, Telehandler, Dumper, Roller…
   / Artic, Rigid, Tipper, Van…) so you're scanning a short list, not a long one. Each card leads
   with the fleet number or registration — the thing you're actually given — then make and
   serial/VIN, then the checks that apply to that asset with their dates and a quiet status pill.
3. **Search within that half** — fleet number, serial or make for plant; reg, VIN or make for
   vehicles. The placeholder changes to match.
4. **Asset detail** — identity, status, site or keeper, then a card per statutory check with last
   done, next due and the document itself: *Open certificate* for a GA1, *Open checklist* for a
   weekly GA2, *Open check sheet* for a daily, *Open inspection sheet* for a 12-week. One footer
   action: *Share compliance record*.

Checks are listed **most frequent first** — daily, then weekly, then 12-weekly, then annual — so
both halves of the fleet read the same way and the fast-moving items sit at the top.

Choosing a type resets the search box, so you always enter a half clean.

## Deliberately not included

**No "All assets" list.** Plant and vehicles are picked apart at the door rather than mixed and
filtered afterwards. The cost is that you can't search the whole fleet in one box — if that turns
out to matter, a search field on the picker screen is a small addition.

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

**Non-lifting plant reads "Not required".** A dumper or roller has no GA1/GA2 examination, so it
shows *Not required* with no Book or Certificate button — not a permanent red flag.

**"No record" is its own state.** A newly delivered machine is outstanding but not expired, and its
detail screen says plainly that it should not lift until the first examination is done.

**Off-road and sold assets stay in the register**, with no toggle. An old certificate for a
disposed vehicle is exactly the kind of thing someone asks for after the fact, so hiding it would
defeat the point of a lookup. They carry a grey stripe and are labelled by their own status —
*Sold*, *Off-road* — in place of a compliance state, so red still only ever means an in-service
asset that has lapsed. Their check rows still show the real dates, which is what you'd be asked to
produce.

## Assumptions to confirm

- **Intervals are defaults, not law as coded**: **daily walk-around check (1 day)**, **GA2 weekly
  (7 days)**, vehicle safety inspection 84 days, GA1 12 months (6 for anything that lifts persons).
  These belong in a per-category setting. The 6-monthly GA1 is handled per asset here (M-007) and should be a
  category flag.
- **GA2 is treated as an operator checklist, not a third-party examination** — that follows from
  the weekly interval, and it is why its record is signed by the machine operator and its document
  is labelled a *checklist* rather than a *certificate*. Worth confirming: if a GA2 is actually
  signed off by a fitter or an external examiner, only the `EXAMINER.ga2` string changes.
- If any vehicle runs a 6- or 8-week inspection cycle, that becomes a per-vehicle setting.
- Warning windows: 30 days (GA1), 2 days (weekly GA2), 14 days (12-week check). A daily check has
  no warning window — it is done today or it isn't.
- `TODAY` is pinned to **26 Aug 2026** so the demo stays stable; a real build uses the current date.
- Sample data is 9 machines and 8 vehicles covering every edge case: overdue, due soon, no record,
  not required, off-road, sold.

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
