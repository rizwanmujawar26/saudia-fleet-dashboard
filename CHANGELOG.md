# Change log — Saudia Connectivity Fleet Status

Split out of `PROJECT_HANDOFF.md` on 2026-08-28. It is ~10,000 tokens of history
and was being read in full at every session start, where it is never needed —
`git log` carries the same reasoning in the commit bodies.

Pull one release without reading the file:

```bash
./scripts/doc.sh "v2.68"
```

Newest first. Each entry is one deployed commit; `git log` has the full reasoning
in the commit bodies.

### v2.280.9 — 2026-12-21 — Flightradar24 playback links in the new format
- FR24 playback is now …/data/playback/<id> (was …/data/aircraft/hz-xxx#<id>). One helper, fr24PlaybackUrl(), behind every
  playback link (flight card, delivery flight, FCF row, Live Activity bar, flight form, Timeline). Same hex id: no data change.
- The flight form accepts the new link, the old one, or a bare id.

### v2.280.8 — 2026-12-21 — Pending aircraft say why they are listed
- Software widgets: the tail list reads "Still on 5.2.2: AS65, ASR" (OTA: "Not yet applied: …", mixed: "Pending: …").
- Home MSP VM card: "52/54 · AS65, ASR on 5.2.2" — up to three tails by name, else a count.

### v2.280.7 — 2026-12-21 — Fleet fits 1280 again; Home strip: MSP VM in, Modman / Wireless IFE out
- Fleet measured 1227px in 1163 at 1280: ASI's clipped retirement reason fixed Operations at 158px and Comments was a fixed
  100px. Both now clip to their column's width (max-width:0; min-width:100%) — 1163/1163, min-content 1162 (1px slack).
- Home › Software standard: Modman and Wireless IFE cards removed; an MSP VM card (5.2.5, n/total) leads, opening Modman.

### v2.280.6 — 2026-12-21 — Pinned Summary head keeps its section row
- swMatrixTable joins .has-grouphead: its sub-row pins below the Modman / Wireless IFE / Modem & Antenna row instead of on top of it.
- publishGroupHeadHeight() sets --grouphead-h on EACH grouped table (was one root value from the first one found).

### v2.280.5 — 2026-12-21 — Summary table: three sections with dividers
- Taurus · Hughes · Thinkom grouped under "Modem & Antenna", so the head reads Modman | Wireless IFE | Modem & Antenna.
- Section dividers now run through the body (the start flag was set after the rows were built), plus one before Current.

### v2.280.4 — 2026-12-21 — Modman Middleware widget names the previous version
- With nothing pending the right-hand label read "—"; it now reads 2.0.0, like the ISP VM / MSP VM widgets.

### v2.280.3 — 2026-12-21 — Modman page: Middleware, ISP VM, MSP VM as three columns
- The stacked MW/ISP/MSP cell is split into three sortable columns (mmStackCell removed).
- To fit 1280: install date stacks its age pill under the date like the OTA cells, "Middleware Site" header → "Site",
  cell padding 7→6 (#aircraftTable and .sw-mw), Comments min-width 118→110. Measured 1163/1163 (min-content 1160).
- ISP VM / MSP VM widgets read "Applied across the fleet" when complete (one line).

### v2.280.2 — 2026-12-21 — Wireless IFE status = its Middleware
- Menu tab, Summary and Home cards count IFE Middleware only; UGO and Tiles keep their own widgets and columns.

### v2.280.1 — 2026-12-21 — ISP VM / MSP VM widgets on Modman; Modman status = Middleware
- Software › Modman: an ISP VM and an MSP VM widget after Middleware.
- The Modman menu tab, Summary and Home cards count Middleware only again; ISP/MSP stay in the Summary table.

### v2.280.0 — 2026-12-21 — ISP VM and MSP VM tracked per aircraft; Summary table grouped
- New `/aircraft/{tail}/ispVmVersion` and `mspVmVersion` (rules deployed; unset = 3.2.2 / 5.2.5). Edited on Software › Modman,
  stacked MW · ISP · MSP in one "Modman Software" column (two more columns made the table 1275px in 1163px at 1280).
- Summary fleet table: Modman (Middleware · ISP VM · MSP VM) and Wireless IFE (Middleware · UGO) as grouped headers; score out of 8.
- Modman counts as current only when all three parts are (menu tab, Summary and Home cards).

### v2.279.2 — 2026-12-21 — Home software cards: Modman and Wireless IFE
- Named by unit, each showing its Middleware (2.1.0, 6.1.0); Wireless IFE counts Middleware + UGO + Tiles.

### v2.279.1 — 2026-12-21 — Modman supporting software corrected
- ISP VM 3.1.0 → 3.2.2, MSP VM 5.2.2 → 5.2.5. MOS row removed: it is the MSP VM, not a separate item.

### v2.279.0 — 2026-12-20 — IFE Middleware set per aircraft
- New `/aircraft/{tail}/ifeMwVersion` (rules deployed): its own column, edit choice and real count on the Wireless IFE page.
- Nothing recorded = 6.1.0, the version the whole fleet was confirmed on. Versions for Middleware and Tiles live in `IFE_PARTS`.

### v2.278.0 — 2026-12-20 — Wireless IFE: UGO and Tiles apart, DEV shown as its own share
- A widget each for Middleware, UGO and Airmap Tiles. UGO on the DEV build is its own purple share of the bar
  and its own status, never Pending.
- Tiles column; UGO (6.3.1, 6.3.1 Dev, 6.3.0) and Tiles (2.0, 1.0) are edited per aircraft from the page's Edit button.
- Changing a UGO version no longer stamps today's date over the install date.

### v2.277.0 — 2026-12-20 — Wireless IFE page: two software widgets
- One widget for Middleware (6.1.0), one for UGO + Airmap Tiles (counted only when both are current).
  They carry current and previous versions, so the Current standard box is gone from this page.

### v2.276.0 — 2026-12-20 — Install dates for the Wireless IFE software
- With no recorded UGO date, the install date is the first IFE server fitment or the activation
  date, whichever is earlier (`ifeSwInstall`). Derived, nothing written; later server swaps do not move it.

### v2.275.0 — 2026-12-20 — Summary widgets: Modman and Wireless IFE
- Middleware → Modman (Kontron 4783, Middleware 2.1.0); UGO → Wireless IFE (Kontron 4608, Middleware 6.1.0 and UGO 6.3.1).
  The progress under them still tracks the MODMAN middleware and UGO.

### v2.274.3 — 2026-12-20 — MOS moved under Modman
- MOS sits under MSP VM in the Modman group, not in Modem & Antenna.

### v2.274.2 — 2026-12-20 — MOS in the Modem & Antenna box
- SES Multi-Orbit Switcher 5.2.2 → 5.2.5, reference only (`SW_REF_ONLY.mos`).

### v2.274.1 — 2026-12-20 — Reference boxes redesigned
- The two Summary reference boxes share one column grid, with the unit name spanning its rows and a light column head.
  "Primary" and "Secondary" are gone, also from the Wireless IFE page.

### v2.274.0 — 2026-12-20 — Wireless IFE page
- The UGO page is titled Wireless IFE and its standard card lists Middleware, UGO and Airmap Tiles. Rollout and table still track UGO.
- "Latest update" said "No aircraft on 6.3.1 yet" with all 54 on it, because no date was recorded. It now says that instead.

### v2.273.1 — 2026-12-20 — Reference standard: Modem & Antenna box
- Thinkom sits with Taurus and Hughes in "Modem & Antenna"; the other box is Modman & Wireless IFE. Airmap Tiles previous reads 1.0.

### v2.273.0 — 2026-12-20 — Reference standard: Primary and Secondary software
- Modman: Middleware (primary), ISP VM 1.1.1 → 1.2.1 and MSP VM 3.3.1 → 4.6.0 (secondary). Wireless IFE: Middleware (primary),
  UGO and Airmap Tiles (secondary). The VMs are reference only, in `SW_REF_ONLY`; the rest read the live standards.

### v2.272.1 — 2026-12-20 — Software sub-menu by category
- Summary · Commission · Modman · Wireless IFE · Taurus · Hughes · Thinkom. "Modman" was Middleware, "Wireless IFE" was UGO;
  same pages behind them (`SW_MENU_LABEL`).

### v2.272.0 — 2026-12-20 — IFE server middleware and Tiles on the Software Summary
- Reference table: IFE Middleware 6.0.1 → 6.1.0 (main) and Tiles / Maps HD V2 → 2.0 (support, beside UGO). Reference only:
  no per-aircraft field and no count.
- The MODMAN one is now "MODMAN Middleware" on the Software page, so the two are not confused. Home and reports keep "Middleware".

### v2.271.0 — 2026-12-20 — Admin, Editor and Viewer roles, set on the Access page
- The Access chip opens "People and roles" (admins only): everyone with access, grouped by role, with a role menu on each row.
  Add a person by passcode (Viewer or Editor) or by email account (any role; Firebase emails a set-password link).
- A role IS the allowlist the uid sits in (`/admins` + `/editors`, `/editors`, `/viewers`), written in one root PATCH by
  `pcmRoleUpdates()`. New locked node `/people` names the email accounts; `/passcodes` gains `role`.
- Rules: only admins write the lists, nobody changes their own role, and a passcode account cannot be Admin.
- ⚠️ `/passcodes` is now readable by admins only. It was open to editors, who could then have signed in as another editor.
- An open tab re-reads its own role every five minutes, so a promotion or switch-off needs no new sign-in.
- ⚠️ A root PATCH can mix nodes, so the Change Log hook now drops skipped nodes per PATH; before, a code would have leaked to `/audit`.

### v2.270.1 — 2026-12-20 — Media report on phones: short month
- Media cycle reads "Dec-26" on phones; "December 2026" ran into the media size. Laptop and PDF keep the full month.

### v2.270.0 — 2026-12-20 — Signed out: same reports and Timeline, numbers masked
- New public node `/hwPublic`: which box went on or off which aircraft and when, with "has a serial" flags instead of serials.
  The rules refuse any other field. Kept in step by an editor's tab (`syncHwPublic`), like `/commission`.
- Signed out, `unitsLive` / `modmansLive` are filled from it with masked numbers, so the AVR, MLR, Timeline and dossier
  render exactly as signed in. Removal reasons, shop findings and disk custodians read "Sign in to view".
- ⚠️ The stand-ins are dropped the moment someone signs in (`dropMaskedRegisters`), so a mask can never be saved.

### v2.269.2 — 2026-12-20 — Signed-out visit report no longer says "No MODMAN"
- The Modems strip read "No MODMAN / Not fitted / 0 of 3 active" when the registers were only locked. Signed out it now reads
  "Sign in to view" with "Details hidden"; SIM Roaming likewise instead of a dash. Signed-in reports are unchanged.

### v2.269.1 — 2026-12-20 — Caution only where something is hidden
- The signed-out caution is off Software, Media and Fleet. It stays on Home, Hardware, Maintenance and the reports.

### v2.269.0 — 2026-12-20 — Sign in button on Hardware, passcode first, "Contact NSG"
- The locked Hardware notice has its own Sign in button.
- The sign-in box always opens on Passcode; it used to reopen on whichever way was used last.
- "Ask the fleet lead" wording is now "Contact NSG for login details" everywhere.

### v2.268.1 — 2026-12-20 — Reports printed while signed out say so
- Both reports print "Hardware details not included. This copy was made without signing in." under the logos. Print only;
  absent when signed in.

### v2.268.0 — 2026-12-20 — Signed-out caution: hardware details are hidden
- A yellow ⚠️ strip for signed-out visitors: in the greeting card on Home, at the top of every other tab, and above both
  reports (AVR, MLR) on screen only. It never prints.
- A report's Sign in button goes to the dashboard (`#signin=avr:<id>` / `#signin=mlr:<cycle>`) and reopens the same report
  with the registers loaded.

### v2.267.0 — 2026-12-20 — Home bar runs when signed out, with a sign-in message
- Visitors get the same rotating messages (public figures only; posted messages stay behind sign-in) plus a first message,
  "Sign in for all details · New? Ask the fleet lead for access", which opens the sign-in box.

### v2.266.0 — 2026-12-20 — Home bar: AOG and planned apart, every tail in view
- "5 aircraft grounded · … +2" is now two messages: `3 AOG · …` (red) and `2 planned C-Check · …` (blue; "planned" alone when
  the reasons differ). "open IFC issues" reads `N IFC issues`.
- The tail list is fitted to the measured width, so "+N" appears only when the names truly do not fit.

### v2.265.0 — 2026-12-20 — One eligible count for media and all software
- Rule (user): retired aircraft are left out; AOG aircraft count for media and every software track. All five software
  tracks and Media now share one total. AS65 was missing from Taurus / Hughes / Thinkom through its `swNa` flag.
- `swNa` is no longer read and its Edit-mode switch is gone; the stored value and rule are left in place, unused.

### v2.264.1 — 2026-12-20 — Every Software page: aircraft cell matches Summary
- Middleware, UGO, Taurus, Hughes and Thinkom use `swTailCell()` like Summary, Commission and Media; the separate Type column is gone (the Type filter and type search stay).

### v2.264.0 — 2026-12-20 — Media table: aircraft cell matches Software Summary
- `swTailCell()` — tail + coloured type pill + AOG / RETIRED pill. The separate Type column is gone (the Type filter stays).

### v2.263.2 — 2026-12-20 — Fleet menu count in the aircraft emoji's blue

### v2.263.1 — 2026-12-20 — Software Summary: reference boxes swipe sideways on a phone
- One swipeable row like the widget cards (`.sws-grid` joins HSCROLL_SELECTOR and the any-pointer scrollbar rule);
  the swipe position survives a live refresh.

### v2.263.0 — 2026-12-20 — Software Summary: shorter reference boxes, fleet table in view
- Recent updates removed at the user's request (each aircraft's dates are still in the table and the track tabs).
- Reference standard is now two boxes: MODMAN, IFE Server & KANDU (Middleware, UGO, Thinkom) left, Modem (Taurus, Hughes) right.

### v2.262.1 — 2026-12-20 — Locked table head sits flush on Software Summary and Commission
- Both pages have no pinned `.filterbar`, yet their heads still reserved its 52px, leaving a gap with rows showing through.
  `.sws-matrix-bar + .table-freeze` now sets `--filterbar-h: 0px`; `fzPinTop(wrap)` reads it per table for the floating head.

### v2.262.0 — 2026-12-20 — Home bar rotates by itself + posted messages
- The highlight on the Home greeting bar is a carousel: 6 s each, one fixed width and text size, paused while pointed at,
  focused, off screen, or under reduced motion. `n/N ›` still steps by hand. Position is kept by message key.
- New standing messages: next delivery, WiFi fleet size, latest media cycle, newest aircraft in service.
- **Posted messages**: editors use 📣 to add a message (Update / Important / Good news, optional last day). New locked
  node `/notices`; only signed-in people see them.

### v2.261.4 — 2026-12-20 — Greeting bar no longer says "All clear" before the data is in
- It was painted at sign-in, ahead of the fleet data, and repainted only once a minute: "All clear · 0 aircraft". It now
  reads "Loading fleet status…" until /aircraft, /fleet and /issues are read, and repaints with every data refresh.

### v2.261.3 — 2026-12-20 — Fleet order: AOG below
- AOG aircraft sit below the in-service and C-check aircraft, above the upcoming ones, in the default Fleet order.

### v2.261.2 — 2026-12-20 — Fleet order: in service first
- Latest Commercial aircraft lead the Fleet table again; upcoming ones are no longer pinned and sit below them, soonest
  first, with retired aircraft last. The Next Delivery card carries the upcoming ones.

### v2.261.1 — 2026-12-20 — Tentative delivery dates
- A Delivery Date on an undelivered aircraft reads **tentative** (no age), and the delivery flight's date replaces it on
  landing. The Next Delivery card names the one after and counts the rest; a date that has passed reads "Any day".
- Upcoming aircraft with no Fit yet show in the default Fleet view. ASAR + ASAS added; ASBD marked Upcoming.

### v2.261.0 — 2026-12-20 — Upcoming aircraft + Next Delivery card
- New step between Future and Delivered: **Upcoming** (`/fleet/{tail}/upcoming`), picked in the Fleet Operations cell or
  the aircraft editor. Pinned to the top of the Fleet table under every sort; still out of every count. A recorded
  delivery flight makes a tail upcoming by itself, and landing delivers it and clears the flag.
- **Next Delivery** card on the Fleet tab: tail, countdown, Upcoming → Scheduled → In flight; hidden when none.
- A Future aircraft with a pending delivery flight now shows the flight instead of FUTURE. First use: ASBG.

### v2.260.0 — 2026-12-20 — Retired aircraft
- New Operations state **Retired** (with its date) paired with a new Status **Decommissioned**; setting one sets the
  other. The aircraft stays on every list with its history but is not counted in fleet, software or media figures, and is
  off the Watchlist and AOG count.
- Its software / media rows are read-only; new software updates dated after retirement are refused. Media reports for
  cycles closed before the date are unchanged. First use: ASI.

### v2.259.0 — 2026-12-16 — COMMISSION: public, with a status per aircraft
- **Status first** (user: the maintenance team must know at a glance which aircraft to skip): every aircraft carries one
  chip — ✓ COMPLETE · No action required (green), ⚠ LOAD REQUIRED · <tracks behind> (amber), ⛔ NOT AVAILABLE · <swNa
  reason> (grey). Desktop: a Status column + green-tinted rows + a coloured edge. Phone: the chip sits in the card head
  beside the tail, and the card itself is green / amber / grey with a thick left edge. Legend line + pills All · Load
  required · Complete · Not available. `swGroundStatus`, `swGroundChip`.
- **Public** (user: everything on the Software pages visible to all, signed in or not): new public node
  **`/commission/{tail}`** = `{sn, ecl, tid, chassis}` only — MAC, ESN, shop data stay locked in `/modmans`. It is a
  DERIVED copy: `syncCommissionPublic()` runs after every poll in an editor's browser and PATCHes only the tails that
  differ (null for a tail with no box on wing), so any `/modmans` change reaches it within one poll. In
  `AUDIT_SKIP_NODES` (the real change is audited on `/modmans`). Readers with register access render from `/modmans`
  directly (`commissionIdsOf`). Seeded as admin from `/modmans` (59 tails incl. the four A321XLR). Rules + backup /
  restore / verify lists updated; not added to Raj's feed (it already carries `/modmans`).

### v2.258.1 — 2026-12-16 — GROUND OPS renamed COMMISSION
Sub-tab label and heading only; the internal view id stays `ground` (remembered in localStorage).

### v2.258.0 — 2026-12-16 — Software › GROUND OPS + modem IDs reconciled
New **GROUND OPS** sub-tab (after SUMMARY) for the Saudia Technic engineers loading Taurus / Hughes / Thinkom on the
aircraft: tail + type pill in one cell, MODMAN S/N (Kontron + ECL pill), Taurus TID and Hughes Chassis ID from the
on-wing `/modmans` record (`modmanOnWing`), then the three track versions. The chassis digits that equal the TID are
bold (`swChassisHtml`), as is the TID. All / Needs update / Up to date pills + search (tail, S/N, TID, chassis). Under
640px each row is a card. Serial columns read 🔒 when signed out (`canReadRegisters`). SUMMARY matrix: Aircraft and
Type merged into one cell (`swTailCell`). ⚠️ `.aircraft-table` carries a 900px min-width — a card layout must reset it.
Data (admin, each change in `/audit` with Undo), reconciled against the Satcom team's MODMAN S/N tracking sheet of
2026-12-14 (active boxes only — 55 tails, all now match): one `/modmans` chassis typo fixed; `/aircraftModem` brought
in line with the register for 53 tails (15 had no record, 4 missing chassis, 4 wrong chassis, 1 stale TID from a
removed box, missing Hughes ESNs filled).

### v2.257.1 — 2026-12-07 — AOG pill on the Software lists

- `swAogPill(id)`: a small red AOG pill beside the registration on the Middleware table, every track table and the Summary matrix, read live from `ops.state === 'aog'` (only AOG — C-checks are not flagged). Today: AS65, ASI.
- Middleware table Comments min-width 156 → 118: it measured 1209px in 1178px at 1280 (+7px with the pill); now fits exactly.

### v2.257.0 — 2026-12-07 — Software N/A for out-of-service aircraft

- New `/aircraft/{tail}/swNa` (reason text, own rule + AC_MOVE_AC): one flag for every software track. An N/A aircraft still BEHIND is left out of the rollout count (cards, sub-menu badges, Home, highlight); one already on the current standard keeps counting.
- Track tables: N/A status pill, rows greyed and sorted last, Status filter gains N/A; in Edit mode a not-yet-updated row has a Pending ⇄ N/A switch. Rollout card lists the N/A tails. Summary: "· 2 N/A" on cards, N/A cells/score, N/A filter pill.
- ASI and AS65 tagged "AOG — out of service": Taurus/Hughes/Thinkom now count 53.

### v2.256.1 — 2026-12-07 — UGO previous version 6.3.0

- UGO releases are now 6.3.0 → 6.3.1. New track option `baseline` names the default for an aircraft with no record (UGO: 6.3.1, the fleet's actual load), so adding an older release does not turn unrecorded aircraft pending.

### v2.256.0 — 2026-12-07 — UGO track, Taurus merged, sub-menu reordered

- Order: Summary · Middleware (MODMAN) · UGO (IFE SERVER) · Taurus (MODEM #1) · Hughes (MODEM #2) · Thinkom (KANDU). KANDU's label is now Thinkom (fields stay `kandu*`).
- UGO 6.3.1 is a track that REUSES the Media tab's `ugoVersion` (one truth); `norm` folds `dev-6.3.1` onto 6.3.1 with a DEV tag (AQJ, AS64, AS67, AS72). New `ugoDate/ugoLocation/ugoNote` rules.
- Taurus is one track again: SE-IV and SE-IIc are operating modes loaded together. A release carries both 4-digit boot numbers + OPERs, stored `4054-3068` → `4063-3069`, shown `4063 · 3069`; the Summary card shows the two modes as one stacked pair. `taurus4*/taurus2c*` fields and rules removed; AQJ migrated.
- Summary cards share a fixed version-block height so every bar sits on one line; a complete track with no dated load says "On every aircraft".

### v2.255.4 — 2026-12-07 — Middleware pill reads MODMAN

- The Middleware card's host pill was "IFE server"; middleware runs on the MODMAN (user).

### v2.255.3 — 2026-12-07 — MODEM pill

- Hughes, Taurus SE-IV and Taurus SE-IIc cards read MODEM, not MODMAN (user).

### v2.255.2 — 2026-12-07 — Software tables centred

- Track tables and the Summary matrix take the Software table's cell rules by class (centred headers and cells, nowrap values, Comments left) — they had left-aligned headers over centred pills because those rules are written on `#aircraftTable`. AQJ software dates corrected to 06-Dec-2026.

### v2.255.1 — 2026-12-07 — Taurus split into SE-IV and SE-IIc

- Taurus is two tracks, each versioned by its 4-digit boot number with its OPER as a column: SE-IV 4054 → 4063 (OPER 400.1.0.43 → 400.2.0.79), SE-IIc 3068 → 3069 (OPER 56.14.15.17 → 56.15.15.20 — corrected from 56.5.15.20).
- No Service Bulletin (VSB) labels anywhere. Fields `taurus4*` / `taurus2c*` replace `taurus*` (rules + AC_MOVE_AC); AQJ migrated, old fields removed.

### v2.255.0 — 2026-12-07 — Software sub-menu: Summary · Middleware · Hughes · Taurus · KANDU

- Software tab is now a sub-menu like Hardware. MIDDLEWARE is the old page, unchanged. HUGHES, TAURUS and KANDU share one generic table driven by `SW_TRACKS` (releases oldest-first; the last is the current standard — add one and every view moves to it).
- Per aircraft, four flat fields per track on `/aircraft/{tail}`: `<id>Version`, `<id>Date` (DD-Mon-YYYY), `<id>Location`, `<id>Note`; 12 new `.validate` rules + `AC_MOVE_AC`. No record = baseline (releases[0]), shown with a quiet BASELINE tag.
- Taurus is tracked as a Vendor Service Bulletin standard (VSB-021 → VSB-027) with SE-IIc/SE-IV Boot + OPER columns; KANDU carries its part number (TKS4B-0003-4808 → TKS4A-0003-4809); Hughes 8.6.0.24 → 8.6.0.40.
- SUMMARY: one card per track (version, rollout bar, latest aircraft), Reference standard table, Recent updates, and a fleet matrix (one row per aircraft, All / Up to date / Needs update + search).
- Home: "Software standard" mini-cards under the profile strip, a 💾 rollout highlight, and Timeline software rows for every recorded load.
- Edit: choosing the current standard stamps today's date if none is set. HZ-AQJ recorded on all three new tracks, 07-Dec-2026.

### v2.254.0 — 2026-11-27 — Home profile strip

- New slim profile card above the Timeline for signed-in people: initials avatar, time-of-day greeting with first name, role pill (ADMIN / EDITOR / VIEWER), today's date and "Last visit N days ago" (per person, localStorage), and a Sign out button (icon-only below 700px).
- One-line highlight, ranked: live special flight > grounded aircraft > open IFC issues > new entries since your last visit > all clear / latest update. A "1/N ›" stepper walks through them; clicking jumps to Live Activity, opens the Watchlist, or scrolls to the day list.
- Signed out, the card is a quiet passcode invitation with a Sign in button.
- Timeline day headings are now day-first ("Wednesday, 25 November 2026"); they were month-first.

## v2.251.0–v2.253.0 — Passcode follow-ups and an admin access log (2026-11-27)
- **v2.251.0:** passcodes can store an optional `contactEmail` (with a rule). **✉️ Email invite** opens the editor's own
  mail app through `mailto:`, because the page has no mail server.
- **v2.252.0:** `/audit` is readable by **editors only** (the rules changed, and the Changes chip is hidden for
  viewers). Viewer-access entries show the passcode name. **v2.252.1:** for viewers, the sign-out confirm drops the
  Edit Mode warning.
- **v2.253.0:** a new **`/admins`** node, set from the CLI only (Rizwan). It unlocks two things:
  - **`/presence/{tabId}`**: every signed-in tab sends a heartbeat every 60 s using the server clock. A tab counts as
    live if it was seen in the last 2.5 min. A closed tab removes its own record on `pagehide`. The admin view deletes
    records left behind after 24 h.
  - **`/accessLog`**: signin, open (once per tab) and signout events.

  Both nodes are readable by admins only. The admin sees an **"N online"** chip, and the Change Log gets
  **Changes | Access** tabs. ⚠️ Visitors who are not signed in are not counted (that would need anonymous writes).
  ⚠️ `presence` and `accessLog` are in `AUDIT_SKIP_NODES`, or the heartbeats would flood the Change Log. Where each
  node is kept:
  - `accessLog`: in backup, restore and verify.
  - `admins`: in backup-secrets.
  - `presence`: not backed up (it is live data).
  - None of the three are in the Raj feed.

### v2.250.0 — Passcode sign-in for view-only access (2026-11-27)
The sign-in box now has two tabs: **Passcode** (the default) and **Team email** (unchanged). A passcode is a name plus
a 6-digit code that an editor hands out. It is entered on an on-screen keypad on a phone (the code field gets
`inputmode="none"`, so the system keyboard stays hidden) or typed and pasted on a computer. It signs in on its own once
the 6th digit is entered, remembers the name, and can keep the person signed in on that device (localStorage, passcode
viewers only). Underneath, each passcode is a normal Firebase email/password account: email
`v-<24 hex of SHA-256(name key)>@passcode.invalid`, password = the code, listed in `/viewers`. So the existing read
rules gate it with no change. Names match whatever the case, spacing or punctuation. A new editor-only
**`/passcodes/{uid}`** record (name, nameKey, code, email, active, note, createdAt, createdBy, lastSeen) feeds the
**Access** chip in the status bar (editors only). From there an editor can create (with 🎲 random and a weak-code
check), copy an invite, switch off or on, set a new code, or delete. Rules: editors may now write `/viewers/{uid}`
(only `true`) and only for uids that have a `/passcodes` record, so email viewers such as Raj cannot be touched; the
viewer itself may write only its own `lastSeen`. ⚠️ `passcodes` is in `AUDIT_SKIP_NODES`, because `/audit` is readable
by viewers and a code must never land there. The `/viewers` grant is still logged. The page re-checks access every 5
minutes and whenever the tab comes back into view. A new code ends old sessions within the hour (Firebase refuses to
renew the token). `/passcodes` is in `backup-secrets.sh`, NOT `backup.sh`, the restore script or the Raj feed
(deliberate: it holds codes). `verify-deployment.sh` checks it returns 401 to anonymous readers.

### v2.249.0 — Assets and frozen media-disk lists locked (2026-11-23)
`/assets` (media disks, USBs, laptops — NSG + maker serials) now needs an editor or viewer to read; Hardware › ASSETS
shows the sign-in notice. The disk list frozen at each media cycle's close moved from public `/mediaCycles/{c}/disks`
to the new locked **`/mediaCycleDisks/{c}`** (15 disks over 3 cycles, copied verbatim and compared identical, then
deleted from `/mediaCycles` and the `disks` rule removed; `disksSnapshotAt` stays public as the "locked" marker). The
snapshot writer saves disks to the locked node first, then the marker. Media Loading Reports keep every loading figure
for everyone; the disk table and count show a sign-in note when signed out. Live scan: no serial, ICCID or MAC in any
public node. ⚠️ Commit `version.json` with every page deploy — the page went live once without it, and open tabs
reload whenever the build they see in version.json differs from their own.

### v2.248.0 — Self-service password link (2026-11-23)
Sign-in box: "Forgot password, or first time here?" emails a Firebase set-password link to the typed address
(`sendPasswordReset` → `accounts:sendOobCode`). Firebase fixes reset-link expiry at ~1 hour (not configurable), so new
people request a fresh link when ready. EMAIL_NOT_FOUND reads as success (no account enumeration); 60 s cooldown. Box
retitled "Sign in" (viewers sign in too).

### v2.247.0 — Change Log with Undo (2026-11-23)
Status-bar **Changes** button (signed-in only) opens a Change Log: who, when (UTC), each changed field before → after,
search, and **↶ Undo** for editors. One hook wraps `window.fetch`, so every dashboard write (PATCH/PUT/DELETE with
`?auth=`, except `/audit` and `/visits`) is logged with no change to the 65 save sites: it reads the "before" (≤8 paths
individually, else the parent once), lets the write through, and on success POSTs to the new locked node **`/audit`**.
Rules: append-only (`!data.exists()`), editors write, editors + viewers read; `uid` must equal `auth.uid`, `email` must
equal `auth.token.email`, `ts` must equal the server's `now` (sent as `{".sv":"timestamp"}`), so entries cannot be
forged, back-dated, edited or deleted from the page. ⚠️ Values are stored as JSON strings — Firebase drops null fields,
and a null "before" must survive. Undo = one root multi-path PATCH of the "before" values, warns if a field changed again
since, and is logged with `undoOf`. NOT logged: writes outside the page (console, admin CLI scripts). New node → rules +
backup/restore/verify lists. ⚠️ restore.sh restores `/audit` like any node — restoring an old snapshot rewinds the log.

### Data — serials stripped from public records (2026-11-23, no page change)
Admin multi-path update after a private backup. Each value was confirmed held in a locked register before removal:
two SIM serials on an old R&R activity's `details.oldPart/newPart` (in `/units` via activityId); an old MODMAN R&R's
`details.newPart` (in that aircraft's `/modmans` notes); one activity note reworded without its MODMAN numbers (in
`/modmans`); one AVR detailedReport sentence without its KRFU serial (in `/units`). A live re-scan of every public node
finds no known serial, ICCID, MAC or "S/N" (`/assets` public by choice). ⚠️ Never quote serial values in this repo — it
is public.

### v2.246.0 — Legacy modem identifiers locked (2026-11-23)
`/aircraft/{tail}/modem` (Taurus MG ID/TID/SE4/SE2C, Hughes Chassis ID/ESN — 40 tails, public) moved verbatim to the new
locked node **`/aircraftModem/{tail}`** (read: editors + viewers), then deleted from `/aircraft` and its rule removed, so a
modem write to `/aircraft` is now rejected. Only the aircraft Edit modal used it: it reads `aircraftModemLive`, PATCHes
`aircraftModem/{tail}` (verified by intercepting the body), mirrors after save; rekey moves it; `AC_MOVE_AC` drops
`modem`. New node → rules + backup/restore/verify lists. Order: rules (additive) → admin copy (compared identical) → page
(hash) → delete + rule removal. Public scan after: only 2 pre-migration R&R activities (`details.oldPart/newPart`, 16/18-Aug)
and free-text notes (2 activity, 1 AVR) still mention serials.

### v2.245.0 — Serial registers locked to signed-in readers (2026-11-23)
Prompted by a request to restrict serials / MACs / SIM numbers on the public dashboard. `/units` and `/modmans` (every
serial, Hughes MAC/ESN/Chassis, Taurus TIDs/MG IDs, SIM ICCIDs) now need an editor OR a new read-only **`/viewers/{uid}`**
account to READ — the rules enforce it, the page only follows. Page: `nodeReadUrl()` adds `?auth=` for `LOCKED_NODES`
and returns null when signed out (⚠️ a 401 body fed to r.json() would store `{error:…}` as a fake unit — every read
checks `res.ok`); `signOut` → `clearLockedStores()`; sign-in re-polls at once; viewers may sign in read-only
(`canView`, `isSignedIn()` drives the status-bar chip). Hardware shows a 🔒 sign-in notice on every view but ASSETS.
Public effect: Home Timeline loses the unit-derived hardware rows (they print S/Ns); Fleet/Software/Media unchanged;
public AVR PDFs lose equipment tables. Deployed **page first, then rules** (reverse of usual). `backup.sh` falls back to
an admin CLI read for locked nodes; `backup-secrets.sh` captures `/viewers`; `verify-deployment.sh` asserts both nodes
401 anonymously. Real ICCIDs used as examples in code comments/placeholder and the handoff replaced with fakes (still in
git history). ⚠️ Still public: legacy `/aircraft/{tail}/modem` (Taurus TID/MG ID, Hughes chassis/ESN on 40 tails) and
free-text serials in 3 activities/AVR notes; `/assets` (media disk / USB / laptop serials) left public — the Media
Loading Report counts disks from it.

### v2.244.0 — Spare SIMs from Hardware › SIM (2026-11-20)
Add SIM gains "Spare — not on an aircraft": writes a `/units` record with no fitment (reads SPARE) and an optional
`earmark` tail (new unit-level rule). Spare rows show a "for TAIL" tag, editable in edit mode; the assign picker preselects
the earmark; fitting a spare clears it (`hwAssignSpare` now one PATCH). Other equipment types unchanged.

### v2.238.0 — OTA Patch #5 (2026-11-02)
New `otaPatch5UTC` on `/aircraft/{tail}` (rule added), built exactly like #4: Software table column after PATCH#4 (date/age/UTC
stack + edit input), fifth completion card, AVR Software row, Timeline event, `AC_MOVE_AC`. To keep 1280px fitting:
Comments min-width 168→156, `.sw-strip .media-widget` 270→224 (five cards).

### v2.237.0 — Fleet: Commercial first by newest activation, every other status last (2026-10-30)
User: the Fleet table should open on Commercial aircraft, newest activation first, with the other statuses at the end.
- Activation Date `data-sort` is now two tiers (`actSortKey` in `populateFleetTable`): Commercial + activation date →
  the real 8-digit date key; every other status → `phase × 1e6 + YYMMDD` (always below a real date), so under the
  newest-first default they fall to the bottom as Commissioned → SW Loading → Power ON/Delivered → Power OFF → none,
  newest date (activation, else Mod start) first within each.
- Reverses v2.223's "pre-service tails on top" (`'9999999' + phase`).

### v2.236.0 — Design system v3: one look on every page (2026-10-30)
User: bring every page up to the newer Hardware/Home standard so the dashboard reads as one product.
- **One block, last in the main stylesheet** ("Design system v3"): tokens on `:root` (`--ds-*`), class-scoped
  so frozen-head copies match. No layout logic changed.
- **Font**: `-apple-system, BlinkMacSystemFont, 'Segoe UI', …` — SF Pro on Mac (the old stack fell to Tahoma),
  Windows unchanged. Buttons/inputs now inherit it. Tables use tabular figures (Fleet excepted, see below).
- **Tables**: every `.aircraft-table` (Software, Media, Fleet, dormant SIM) takes the `.hw-reg-table` look —
  pale `#f7f9fb` head, 10.5px grey capitals, 2px head rule, hairline rows, `#f8fbfd` hover; the dark-green head,
  its hover and the green pinned-head foot line are gone. Fleet's group heads are tinted bands in their own hue
  with a 2px underline. Green row wash on "completed"/"latest" rows removed (the pill says it). Tail 14px.
- **Pills**: solid filled status pills → soft tints with an inset 1px ring, same hues (Completed/latest/Commercial
  green, previous blue, older/in-retrofit amber, light-media violet, none grey). AOG and an open maintenance issue
  stay the only SOLID pills. Round = status; rounded-rect chips = values. Measured: no row has mismatched pill
  heights on any page (Software/Media 18px, registers 15px, timeline 20px). Hardware SIM roaming pills now match
  ON WING; `.sr-state` round.
- **Fleet still fits 1280**: SF Pro made it 1222px in 1178px; back to 1172px natural via 4px side padding,
  proportional figures, 0.15px pill tracking, 100px comment clip.
- **Filter bars**: every control 30px with one `#d7dee5` border (was 26.5–31px, Fleet at 11px text).
- **Media dates day-first**: Loading Date was `2026-10-29 10:31 UTC`; now `29-Oct-2026` with age + time beneath,
  the Software OTA layout. `fmtMediaDate()` returns day-first too.
- **Header title** fitter steps down until it truly fits (last S sat under the clock at 375px).

### v2.235.0 — AIRCRAFT header: white card, site on the timeline, 30-day mod progress (2026-10-30)
User: the dark theme was an eyesore; pills were mismatched; location should be prominent and central.
- **White card** again (`.hw-ac-block` hairline border, soft hover lift); dark band and glass re-tones removed.
- **Hierarchy**: tail 19px/800 is the largest thing on the row. Type + fit are a matched pair of `.hw-tag`s
  (20px tall, 10px/800, radius 6, sized to text — type keeps its case "A321neo") in a fixed 164px slot so
  every timeline still starts at the same x. Counts 22px pills, right corner.
- **Install site on the timeline**: `hwSiteChip()` joined to the window length — `[📍 Jeddah | 13d mod]` —
  centred on the mod window. Jeddah muted grey; any other site warm amber with a soft shadow; blank
  dashed "—" (ASW has no install site recorded). `hwMsFit()` lifts it above the rail when it would cover a
  dot (short windows, or an in-window activation — ASF), drops the day count, then re-anchors the Activated
  caption around its dot if they still clash. Linefit rows show the chip beside the Activated date.
- **In-mod progress against a nominal 30-day mod** (`HW_MOD_NOMINAL_DAYS`, internal only): window drawn to
  the 30-day mark (80% of the track, pale dashed), amber marching bar fills days/30 of it (6d → short bar);
  past 33d (`HW_MOD_OVERRUN_DAYS`) the bar, today dot, caption and tile turn coral. In-mod site chip always
  sits above the bar, centred on the 30-day window.
- Re-fit on layout change via ResizeObserver + window resize backstop (timers only — rAF/RO don't run in a
  hidden tab, which is also why headless resize emulation never re-fits: it sends no resize event).

### v2.234.0 — AIRCRAFT header: mirrored Mod end, install site for all, days tile (2026-10-30)
- **Mod end mirrored** — date, then label — and pinned to its dot's right edge; Mod start pinned to its dot's
  left edge. Each caption is its own absolutely-placed box of fixed width (`--w1/--w2/--w3` on `.hw-ms-track`),
  the end one kept clear of the start one with CSS `max()`. A window too short for both: `hwMsFit()` (runs
  after `renderHwContent` and on resize) flips Mod end to START at its dot; if even that would touch Mod
  start, it stays slid just clear (only AS61 at desktop widths). The old one-strip layout shoved short-window
  end captions up to 150px off their dot.
- **Install site under the tail on every aircraft** (`.hw-ac-id` stack: reg + 📍 site) — no more gaps where the
  non-Jeddah pill used to be. Blank site shows "—" (AQG), never a guessed Jeddah.
- **Counts right-aligned** in the corner; location pill removed from that group.
- **Days in service is a rounded tile** (green when live, amber in mod) instead of a ruled-off column;
  phones show a compact "158d" chip.

### v2.233.0 — AIRCRAFT header as one dark surface (2026-10-30)
User: the dark timeline box inside a white header read as two different themes. Now the WHOLE header
row is the navy→teal flight band (with sky haze, hover brighten, focus ring) and the milestone timeline
sits straight on it — no box, border or shadow of its own. Type pill, fit badge (retrofit sky / linefit
lilac / in-retrofit amber), On-Wing / Removed counts, location pill and the linefit Activated label are
re-toned as translucent glass. Timeline centred: the counts now sit at the START of their fixed slot
(location pill trails), so the gap either side of the band is equal (19px) and every row still aligns.
Expanded aircraft keep the white equipment tables under the dark title bar.

### v2.232.0 — AIRCRAFT header milestone band redesign (2026-10-30)
The v2.231 track remade in the delivery-flight card's language: a navy→teal band per aircraft with a sky
glowing rail for the mod window, amber marching rail + pulsing "today" point while in mod, dashed wait to
service, green live rail, and an **activation beacon** (glowing green core + two radar rings, each tail's
phase offset by a hash of its reg so rows don't pulse in step; off under prefers-reduced-motion).
Captions are now FIXED by role (user): **Mod start / Mod end always below** — one strip spanning the
window, start pinned left, end pinned right, so they pack side by side and never collide — and
**Activated (✈) always above**, or "Activation pending" over a dotted stub. Durations ride on the rail as
chips when the stretch is ≥24% wide. Right edge: stat panel — days in service (green), days in mod
(amber) or "not yet live". The separate days pill is gone. Below 1180px the band drops to its own
full-width line under the tail; phones drop the century from years.

### v2.231.0 — Hardware › AIRCRAFT header milestone track (2026-10-30)
The AIRCRAFT header's lone "Activated" date became a compact proportional track (`hwAcMilestoneTrack`): Mod start,
Mod end and Activated as dots at their true dates (each tail on its own scale), in date order — an activation inside
the mod window sits inside it. Navy = mod window, amber dashed = ongoing (drawn to today, "Nd so far"), grey dashed =
wait for service, green = live; pending activation gets an 18% stub. First caption below-left, last below-right,
middle above, so captions never collide; distinct dates kept ≥7% apart. Tail/type/fit cells and the right group got
fixed widths so every track lines up in one column; days-in-service pill sits in a fixed slot after it; tooltip gives
window length, gap to service and days in service. Linefit / no Mod start keep the plain Activated label. Phones: the
track wraps to its own line and drops the century (04-Feb-25).

### v2.230.1 — Timeline rows inside a day follow newest-first (2026-10-30)
Rows within one day were in tail order. They now follow the Newest/Oldest toggle: rows with a UTC time
(`hm` — OTA patch stamps, flight departures) sort by it, date-only rows follow in tail order. Shared
`timelineInDayCmp(dir)` also orders the Maintenance activity repository (always newest first).

### v2.230.0 — Hardware › REMOVALS reliability dashboard (2026-10-29)
New **REMOVALS** sub-tab between AIRCRAFT and ASSETS. Scope: retrofit **Eclipse** aircraft in the programme
(`rmScopeFleet`, 52), equipment split **Thinkom** (KANDU, KRFU, RX/TX antenna) vs **Kontron** (MODMAN, IFE server,
CWAP); SIM and passive parts excluded. Rows are DERIVED (`rmDataset`) from removed `/units` fitments + removed
`/modmans` records via `satcomRows()` — no new node. Page: supplier switch + period, KPI tiles (removals, fleet
MTBUR, last-90 vs prior-90, shop-report coverage, NFF rate, open at shop, repeat positions), auto "What stands out"
callouts, per-supplier scoreboards (removals, MTBUR, NFF, shop-outcome stack), monthly stacked trend (SVG drawn at the
card's pixel width, redrawn on resize), shop pipeline, reason + finding category bars with recurring-finding
clusters, aircraft × equipment heat map, and a sortable/searchable removal register (CSV). Everything cross-filters
(`rmF`; a chart skips its own dimension). **MTBUR** = fleet unit-days in service (clock from `retrofitEnd`, else
`activatedDate`, × `lruQtyFor` positions) ÷ removals. **Categories**: reason (`RM_REASON_CATS`, first regex wins) and
finding (`rmAutoFinding`) are auto-classified from the text; editors override per record with new optional fields
**`reasonCat` / `findingCat`** (rules added on `/units/*/fitments/*` and `/modmans/*`, both `$other:false`; exposed in
`satcomRows`' field list). The record editor (`openRmRecord` / `saveRmRecord`) edits reason, shop status/ref, finding
and both categories, PATCHes ONLY changed fields (a legacy >200-char reason is never re-sent) and mirrors locally.

### v2.229.3 — MODMAN removal date sets status; reason editable in Unit History (2026-10-29)
A removal date typed into **Hardware › MODMAN** (`saveModmanField`) wrote only the date — AS79 m055 (486862002) sat
`removalDate` 29-Oct + raw `status: active`, so it never reached the Removed / Shop queue, the only place its Reason
for removal could be typed. Now the date also PATCHes `status: removed` (clearing it → `active`), and any MODMAN field
save self-heals a record with a removal date but stale status. The MODMAN removal queue and its "Replaced by" lookup
read `removalDate` as well as raw status. **Unit History** shows an editable Reason for removal to editors (MODMAN →
`/modmans` via `saveModmanField`, other LRUs → `/units` fitment via `saveRemovalReason`); both saves repaint the open
modal (`unitHistOpenId`). Data (backups `2026-10-29-as79-activity`, `-as79-reason`): logged the missing Maintenance
entry `amvtp7isl0qi2n` (AS79 hardware_rr modman, 29-Oct, both serials in notes) and wrote the user's reason (IRS 3 no
data, short at MODMAN ARINC pin G11) to m055 + the activity; m055 status → removed. ⚠️ Register edits (a date, ↻ Refit)
log NO Maintenance activity — only a Maintenance R&R does.

### v2.229.2 — Maintenance MODMAN R&R writes the MODMAN register directly (2026-10-29)
A NEW hardware R&R on `modman`/`lf_modman` builds `modmanSwapPlan()` before any write and, after the activity
saves, sends one multi-path PATCH to `/modmans.json`: the **Removed S/N must be the box on wing** (gains
`removalDate` = activity date, `removalReason`, `status: removed`); the **Fitted S/N** is a spare (fitted in place), a
box back from the shop (new record via the shared `modmanRefitBody`, same as ↻ Refit; 🟡 warn if shop report not
Repaired/NFF), or a serial never seen (new record + 🟡 add IDs). **Blocks:** removed S/N not the on-wing box, no box on
wing, fit onto an occupied tail without a removal, box on wing elsewhere, scrapped, fitted before its removal, supplier
mismatch (Astronics ↔ A321XLR). Serial match accepts Kontron / Astronics / Eclipse (SN_/ECL prefix ignored).
`onWingUnitFor` reads `/modmans` for MODMAN, so the on-wing hint + Removed S/N prefill work. `modmanIsAstroBox` treats
placeholder `kontronSn` '0'/'N/A' as absent (ASBA read as a legacy box). Editing a logged MODMAN swap still does not
re-write the register (no link stored) — 🟡 note says correct it on Hardware › MODMAN.

### v2.229.1 — Maintenance MODMAN swaps no longer write /units; stray records removed (2026-10-29)
`unitWritesForActivity` returns null for `modman`/`lf_modman`: the AS76 "Modman Replaced" R&R (21-Sep-2026) had minted
two stray `/units` MODMAN records (484230004 removed, 483704002 fitted) duplicating `/modmans` m003/m005. Data fix
(backup `2026-10-29-before-units-modman-strays`): m003 gained the stray's `removalReason` and stored `status: removed`
(it had `removalDate` but raw `active`, so it was missing from the MODMAN Removed / Shop queue, which filters raw
status); both strays deleted (`/units` 243 → 241, 0 MODMAN). A MODMAN R&R with serials now saves with a 🟡 note to
update Hardware › MODMAN. Open: have the R&R write `/modmans` directly.

### v2.229.0 — Refit a repaired box on another aircraft, MODMAN first, every LRU (2026-10-29)
A removed box whose shop report reads **Repaired / No Fault Found** now reads **SERVICEABLE** (blue) and, in Hardware
Edit mode, its row carries **↻ Refit on [tail] [dd-mm-yyyy]**. **MODMAN** (`hwRefitModman`): a serviceable box gets a
**new `/modmans` record** on the new tail (one record per fitment, as `modmanUnit` already assumed) carrying Kontron /
Eclipse / Astronics S/N, Taurus MG-ID/TID and Hughes chassis/ESN/MAC; Taurus + Hughes commissioning start **To-Do**;
the old record stays `ex-TAIL` with its shop report and reads **↻ refitted TAIL · date** (also on its Removed card).
Never-fitted spares get the same picker (assigned in place). `satcomRows()` derives `refittedTo` / `serviceable`;
`modmanBoxRows()` (one per physical box) feeds the Satcom widgets, sub-tab badge and "On wing / total". Picker offers
only in-programme tails of the box's supplier (Astronics → A321XLR) with no MODMAN on wing. **Every other LRU**
(`/units`): the box's last removal row reads SERVICEABLE and refits via the generalised `hwAssignSpare` (now gated by
`serialReuse`, supports CWAP positions as `TAIL|POS`). Add MODMAN's duplicate-serial error points at Refit. No rules
change. Picker + date stack so every equipment table still fits at 1024px.

### v2.228.0 — Auto-deliver a Future aircraft once its delivery flight lands (2026-10-27)
`autoDeliverLanded()`: a `/fleet` tail with `delivered: false` whose delivery flight (`deliveryPhase`) has
**landed** reads as delivered for every viewer at once (local mirror), and a signed-in editor's page writes it once:
`/fleet` `delivered` cleared, `fit` → linefit and `fleetStatus` → Delivered **only if blank**, and
`/fleetSpecs` `deliveryDate` = the flight's date **only if none is recorded**. Runs in `renderAll`,
`rebuildAircraftData` and after every low-traffic poll (the initial fetch and poll bypass `renderAll`, so hooking it
there alone missed the first load). Unsaved flips stay pending until an editor is signed in; a failed write is dropped
and re-queued by the next `/fleet` load, never retried per redraw. Trigger: ASBF sat on FUTURE after its 26-Oct
delivery flight. ⚠️ Setting a landed tail back to Future is undone by the next editor page load.

### v2.227.0 — OTA Patch #4 (2026-10-21)
New `otaPatch4UTC` on `/aircraft/{tail}` (rule added): Software table column after PATCH#3 (same date/age/UTC
stack + edit input), fourth completion card, AVR Software row, Timeline event, `AC_MOVE_AC`. To keep 1280px
fitting: Comments min-width 180→168, `.sw-strip .media-widget` 320→270.

### v2.226.0 — HBC+ software reads Software Update activities (2026-10-07)
`hbcSoftwareOf` merges `/aircraft` FLS6/SBC/Local with the latest matching `software_update` activity (newer
wins); `hbcSbcDone` for the Home SBC widget + profile. ASBA/ASBC SBC A.27 + Local 006 now show.

### v2.225.0–v2.225.2 — Flight form redesign; FR24 buttons (2026-10-06)
Kind chips (default First Connected), type-to-search aircraft, auto callsign, DEPARTURE/ARRIVAL cards with
optional arrival date, most-used airport chips + datalist, auto great-circle distance, live summary. AVR: FCF
row ends in the bare FR24 mark; delivery panel keeps the labelled pill; no callsign on the report.

### v2.224.0–v2.224.1 — AVR delivery flight in the Live Activity theme (2026-10-06)
Dark navy→teal band, green→sky arc, glowing plane; status pills removed from it and from the FCF row.

### v2.223.1–v2.223.2 — Fleet widget notes on one line (2026-10-06)
IFC Fleet = retrofit tails only, "Powered OFF" wording on the widget; IFC System = latest HBC+ induction + NEW.

### v2.223.0 — Linefit journey: Delivered → Commissioned → Commercial (2026-10-06)
New status `Delivered` (linefit only, phase 2 — system on, editable, not in service). `statusOptionsFor(a)` gives
linefit Delivered/Commissioned/Commercial and retrofit its five, in the Fleet table select. Activation ⇒ Commissioned now
applies to linefit too. `isRetrofitPhase` excludes linefit (Fit column never reads In Retrofit for one); new
`isPreService` (programme, not Commercial) drives the IFC Fleet right half — renamed **In Progress** — and the activity
picker tag. HBC+ (IFC System card + HBC+ pill) = HBC+ tails in the programme, so a Delivered linefit still counts.
Fleet table default sort: pre-service tails float to the top (sentinel `9999999<phase>`, most advanced first). AVR:
the v2.219 First Connected Flight bar already sits beside a linefit's delivery-flight strip — verified on ASBE.
Data: ASBC → Delivered.

### v2.222.0 — Phased connectivity status: Power OFF → Power ON → Software Loading → Commissioned → Commercial (2026-10-06)
`FLEET_STATUSES` replaced (Planned/Installed/Decommissioned/Active/In Retrofit retired; legacy values read through
`normFleetStatus`). Three gates, one helper each: `isCommercial` (in-service COUNTS — IFC Fleet, SSID, HBC+ active,
KPIs; `commercialFleet()`), `isSystemOn` (Power ON onward — every EDITING page: Software, Media, Hardware,
Maintenance, Timeline; `activeFleet()` renamed `systemOnFleet()`), `isRetrofitPhase` (Power OFF…Commissioned — on
ground). Activation date ⇒ Commissioned, forward only (`statusAfterActivation`) on all three save paths (Fleet table —
staged visibly; Edit modal; Maintenance page). Fleet table: one coloured badge per phase (grey/amber/blue/teal/green),
Status filter lists the phases, sort by phase. IFC Fleet card: Commercial vs In Retrofit, note grouped by phase.
Activity picker tag shows the phase. Migration: Active→Commercial (48), AS73→Commissioned, AQK/ASP/ASU→Power OFF.
⚠️ Fleet table at 1280px was already 14px over its wrapper; COMMISSIONED adds ~19px more (scrolls).

### v2.221.0 — IFC System note: only what matters (2026-10-06)
Note under the Eclipse | HBC+ split is one line: the HBC+ tails oldest → newest by induction (activation, else
delivery date), the newest flagged with a purple `NEW · 05-Oct` pill when inducted ≤ 30 days ago. Past 4 HBC+ tails it
collapses to "Newest ASBx · inducted DD-Mon-YYYY". The Eclipse In-Retrofit text was dropped (IFC Fleet shows it).

### v2.220.0 — Fleet Composition: card restyle + IFC System (Eclipse | HBC+) split (2026-10-06)
⚠️ Root cause of the black borders: the shared `.media-widget { border: 1px solid }` (no colour) sits after
`.fleet-total`/`.fleet-ssid` and reset their tints to currentColor. Fleet cards now styled under `#fleetWidgets`
(tinted borders + 4px accent, 12px radius, soft shadow, 316px equal width, roomier figures, 2px seam in the split bar,
pills tinted per card). New **IFC System** card between IFC Fleet and SSID: Eclipse = programme tails (Active + In
Retrofit) not HBC+, HBC+ = Active HBC+ tails (`isHbcAircraft`); Fleet-table system colours (#2f5f8a / #59468a); note
names the HBC+ tails and the Eclipse In-Retrofit count.

### v2.219.0 — First Connected Flight: install-site From, airport quick picks, AVR flight bar (2026-10-06)
Flight editor: JED · RUH · DXB chips under From and To fill city + IATA (`FLT_AIRPORTS`, `fltPickAirport`). For kind
`connected`, From auto-fills from the tail's install site (`retrofitLocation`: Jeddah/Toulouse/Malta/Qatar→DOH/
Jordan→AMM/Hamburg→HAM), Jeddah when none, on type or aircraft change — never over a From the user typed or picked
(`fltFrom.dataset.auto`). AVR report: a dark single-line **First Connected Flight** bar under the Modems card in the
Live Activity palette — kind chip · flight · FROM dep ━✈━ arr TO · date · duration · Completed/In flight/Scheduled; no
header, no tail; drawn only when the tail has a `connected` flight.

### v2.218.0 — Flights: 📶 First Connected Flight kind (2026-10-06)
New `/flights` kind `connected` — the first flight after the connectivity mod. Rules regex extended (deployed first),
`FLIGHT_KINDS` entry (label + 📶), so the Add Flight dropdown, Timeline, Live Activity bar and flight card pick it up.

### v2.217.0 — Media loaded: accept the portal's Light Media string as pasted (2026-10-06)
`parseMediaEntry` takes "2026-10-06 03:56:13 (ME-SVA-UGO-0526-LIGHTCONTENT)" and stores the plain
`ME-SVA-UGO-0526` (suffix `-LIGHT…` stripped, case-insensitive, only when the cycle IS the Light Media cycle), so
cycle matching and every reader are unchanged. A monthly cycle with that suffix still errors.

### v2.216.0 — AVR report: Modems bar wording + OTA date alignment (2026-10-06)
Strip renamed **Modems**. Reader-facing states only: Taurus/Hughes Commissioned · Pending (register `todo` shown as
Pending), 4G SIM Active · Faulty. OTA rows keep the date in the right-hand corner, in line with the other dates, with the
UTC time small (10px, weight 400, muted) just before it.

### v2.215.0 — AVR report: OTA times + Connectivity strip (2026-10-06)
OTA Patch #2/#3 rows read "05-Oct-2026 · 22:44 UTC" (`otaWithTime` in `avrDossierRows`, so the on-screen dossier gets
it too; the report mutes the time and keeps it on one line). New full-width single-line **Connectivity** card under
the 2×2 spec cards: Taurus · Hughes commissioning from the MODEM register (`commTaurus`/`commHughes`: done→green
Commissioned, todo→amber To-Do, na→grey) and 4G SIM (green On wing while a card is fitted, red Fault if the fitted card
is flagged faulty, grey Not fitted), with an "N of 3 active" summary in the head. Not drawn for HBC+.

### v2.214.0 — Add Activity: software quick picks (2026-10-06)
Chips under Software Name/Version fill both fields in one tap. Data-driven (`actSoftwarePicks`): the distinct
name+version pairs already logged on software_update activities, most recently logged first, max 3 — a new release
appears by itself once entered once; `Middleware 2.1.0` is the fallback with no history. Lit when they match.

### v2.213.0 — Add Activity form: faster entry (2026-10-06)
Aircraft list = Active + In Retrofit (`hwAircraftFleet()`, this form only — `maintenanceFleet()` unchanged), picked by a
type-to-find box (`initActAircraftPicker`) over the now-hidden `#addActAircraft` select, which stays the single source
(starts-with first, IN RETROFIT tag, ↑↓/Enter/Esc, blur snaps to an exact tail or back). Yesterday/Today chips under
Date, Jeddah/Riyadh (`AVR_STATION_PICKS`) under Location, lit when they match (`syncActPicks`). Title optional — every
reader already falls back to the category label, so "Software Update · Middleware 2.1.0" is a complete entry.

### v2.212.1 — Flight rows: right-aligned 🎫 Flight card button (2026-10-06)
Same place and shape as the AVR report pill, in flight blue; opens the flight card.

### v2.212.0 — Timeline/Activity: Flight rows as a boarding-pass line that opens the flight card (2026-10-06)
`flightRowMainHTML(x)`: [✈ FLIGHT chip] kind · FROM time ━✈━ time TO · duration · status (Scheduled / In flight /
Delivered|Landed) · FR24. The chip and the route are `.flt-trigger`s that open the v2.211 flight card for THAT flight
(`dlvCardHTML(tail, flightId)` — any kind, not only deliveries). In the air the route line carries the gliding plane.
Narrow screens keep chip · route · status. `tlDeliveryLive` retired (folded into the row).

### v2.211.0 — Fleet: delivery flight card on the Delivery date (2026-10-06)
A delivery date whose tail has a recorded delivery flight (`deliveryFlightOf`) gets a dotted underline + ✈ and opens a
flight-tracker card (`dlvCardHTML` / `dlvCardShow`) on hover — or click/Enter for touch and keyboard: navy band with
kind, status (Scheduled / In flight / Delivered), flight + callsign + date, big FROM → TO with UTC times, duration,
distance and progress line; body with aircraft, MSN, average speed, entered service (+days after arrival), note;
FR24 "Flight playback" button and ✏️ Edit for editors. Closes on outside click, Escape or scroll. Any tail given a
delivery flight via ✈️ Add Flight gets the card automatically.

### v2.210.0 — Special flights: /flights node, Flight category, Live Activity bar, Add Flight form (2026-10-05)
- **New node `/flights/{id}`** `{ tail, kind (delivery|test|vip|ferry|other), flight, callsign, date, dep (UTC), durMin,
  from/fromIata, to/toIata, distanceKm, fr24Id, note, loggedAt, loggedBy }` — rules (`$other:false`), backup/restore/
  verify lists. Seeded with the four HBC+ deliveries (ASBA SV9010, ASBB SV9016, ASBE SV9020, ASBC SV9022).
- **Flight** is its own Timeline / Activity kind (Show filter + Activity Kind filter), replacing the Operational
  "Aircraft Delivered" row for any tail with a recorded delivery flight. Title follows the clock (scheduled → in
  flight → done), FR24 playback link on every row, live strip while airborne, ✏️ edit in Activity.
- **Live Activity** bar under the Watchlist (`renderLiveActivity`), shown only while a flight is in the air: LIVE ·
  kind · flight · HZ-tail/type · DEP time ━✈━ ARR time · time left · FR24; click for details (route, departed,
  arrives, flight time, progress, distance, MSN, callsign, note). Redrawn every 30 s; one line, Watchlist height.
- **＋ Add → ✈️ Add Flight** form (UTC dep + arrival → durMin, next-day aware; SV#### → SVA#### callsign; FR24 link
  parsed to its #id). `deliveryFlightOf(tail)` prefers /flights and falls back to /fleetSpecs deliveryFlight (kept).

### v2.209.0 — Live delivery flight on Fleet, Timeline and Activity, with FR24 link (2026-10-05)
Shared `deliveryLiveHTML(tail, d)`: TLS ──✈── JED with the CSS-glided plane plus the Flightradar24 icon linking to
the flight's playback (`fr24Url(tail)#fr24Id`, `deliveryFr24Link`). Fleet Operations cell uses it under DELIVERY IN
FLIGHT (with dep/ETA); Home Timeline and Activity rows append it via `tlDeliveryLive(x)` while the flight is in the
air (just the FR24 link while scheduled), and the row mark is ✈️ until it lands. Data: ASBC SV9022 ATD 14:38Z,
ETA 20:34Z (durMin 356), fr24Id 41fb9ee5 — written to /fleetSpecs/ASBC/deliveryFlight.

### v2.208.5 — MLR timeline: start label reads "DAY 1 · LOADING START" (2026-10-05)
The day leads on the left corner so it reads first.

### v2.208.4 — Media journey: "Content uploaded" → "Media uploaded" (2026-10-05)
User's wording; narrative and the Media Cycle form follow.

### v2.208.3 — Media journey: "Content delivered" → "Content uploaded" (2026-10-05)
The first journey step is a digital hand-off — the Paris media team uploads the media to AWS, ready for the Jeddah
media station to download — so it reads **Content uploaded** with a 🌐 icon (pairs with "Media downloaded").
Narrative and the Media Cycle form label/hint follow. Stored field `contentDelivered` unchanged.

### v2.208.2 — MLR timeline: TODAY circle marker; forecast facts replace first/typical (2026-10-05)
TODAY uses the milestones' circle-and-stem (filled navy with a soft halo) on the centre of today's segment, not a bar.
Facts line: "First aircraft" and "Typical load" removed (loading always starts day 1). Open cycle: Pace · At this
pace 90% by day N · date · previous cycle's share by the same day · Busiest day. Closed cycle: Average pace ·
Busiest day · Busiest week · Loaded late. No straight-line "all aircraft by" forecast — the tail always trails.

### v2.208.1 — MLR timeline: TODAY above the rail, collision-free marker labels (2026-10-05)
TODAY joins 50% / 90% / Expected-90% as a point marker ABOVE the rail; Start and Close own the bottom corners.
Markers whose captions would touch form a cluster drawn as a staircase — each caption hangs off the same side of
its own stem, one tier apart — so no stem crosses a caption; the rail drops to make room for the tiers used.

### v2.208.0 — Media Loading Report: richer charts while a cycle is open (2026-10-05)
- **Roll-out curve** draws the two previous cycles as muted references (`mlrPrevs`, `MLR_REF_STYLES`: slate dashed,
  sand dotted) — the current cycle stays the bold green line.
- **Daily loads** prints the count on top of every bar.
- **Week by week** always lists at least four dated weeks; while open, weeks not started are greyed (`tr.fut`) and
  the current week carries a "now" tag — so it matches the By-type table's height.
- **Loading timeline** is one segment per day, shaded by loads (count above); an open cycle shows at least a week
  and runs to the **expected close** (`mlrExpect`: the last two closed cycles' average window), with today marked,
  days ahead dashed, and an Expected-90% ghost marker. New facts: loading pace and "at this pace, 90% by day N".

### v2.207.0 — Fleet: live delivery-flight status for linefit deliveries (2026-10-05)
`deliveryPhase(id)` reads `/fleetSpecs/{tail}/deliveryFlight` (date + dep UTC + durMin) against the clock:
before departure the Operations cell shows a dashed blue **DELIVERY SCHEDULED** (flight · route · dep), in the
air a **DELIVERY IN FLIGHT** badge with a pulsing dot and a plane gliding along a TLS→JED track (pure CSS —
negative animation-delay = elapsed, duration = block time), and from arrival the normal IN SERVICE. The delivery
age pill and the Timeline "Aircraft Delivered" title wait for arrival too. `scheduleDeliveryTick()` re-renders at
the next dep/arrival so an open page flips on its own. First used for ASBC (SV9022, 05-Oct-2026).

### v2.206.3 — Media Download menu: uniform rows (2026-10-04)
Every report row now has the same shape: a status icon (green ✓ completed, pulsing amber dot in progress), the month
on one line with "Completed" / "In progress" beneath it, then the MLR ref pill. The old inline RUNNING tag pushed the
running month onto two lines.

### v2.206.2 — Timeline: Light Media title no longer doubled (2026-09-29)
A 0526 (Light Media baseline) load read "Media Light Media" on the Timeline; it now reads "Light Media".

### v2.206.1 — Media: no "late" remark on the Timeline; MLR measures roll-out in-window (2026-09-29)
A load after the cycle closed (ASAA, Sep 2026, loaded 29-Sep) no longer shows `· late` on the Timeline — it
belongs to that cycle and is reported in its MLR. The MLR still counts it towards completion and tags it Late in
the log, but Last aircraft / Roll-out / Content-to-last-aircraft now use the last load WITHIN the window, and the
Finish narrative names each post-close load by tail and date.

### v2.206.0 — Home Watchlist: AOG vs Planned ground time (2026-09-29)
Grounded splits into **🚨 AOG — Unplanned** (red band, first) and **🛬 Planned ground time** (checks, mods,
storage, painting — purple band); Maintenance unchanged. Empty groups are not drawn.

### v2.205.0 — Hardware: assign a spare SIM to an aircraft (2026-09-29)
In edit mode a spare row's TAIL cell is a picker of aircraft with an EMPTY slot for its LRU, and Fitted takes
the date; both set → `hwAssignSpare` adds an on-wing fitment to the spare's OWN record, carrying its roaming.
The typed-serial path (`hwCreateFromRow` reuse) now carries the unit's roaming too. Data: ASAA SIM …35915
fitment `roaming=global` (the user had fitted it by typing the serial; the plan had not followed).

### v2.204.2 — Satcom: IPHO editable when a retrofit tail has no stored fit (2026-09-29)
`satcomRows` gated IPHO on the raw `/fleet` `fit`; ASAA and AS73 were In Retrofit with none, so IPHO sat N/A.
Now `fitOf(ac)`. Data: `fit=retrofit` set on `/fleet/ASAA` and `/fleet/AS73`.

### v2.204.1 — HBC+ MODMAN reads ASTRONICS + S/N pill; delivery flight drops nm (2026-09-29)
An Airbus HBC+ box has one identity: "ASTRONICS [226]". The placeholder Kontron values stored on those
records ('0' ASBA, 'N/A' ASBB) are never shown; the dossier's Kontron row is suppressed for Astronics.

### v2.204.0 — AVR: linefit aircraft draw their delivery flight (2026-09-29)
Where a retrofit shows its mod window, ASBA/ASBB/ASBE show the TLS→JED ferry flight: flight no. + callsign,
departure and derived arrival (UTC), flight time, km, average speed, an arc with the aircraft at its apex,
activation gap after arrival, and a Flightradar24 playback link. New `/fleetSpecs/{tail}/deliveryFlight`
(rules first). Phone layout moves the stats below the arc.

### v2.203.0 — New Aircraft Visit defaults to Jeddah (2026-09-28)
Airport/station was filled on aircraft change from the tail's completion/install site (Toulouse for a linefit).
A new Aircraft Visit now starts at Jeddah; other types blank; Jeddah · Riyadh quick picks; an untouched
default follows the report type; existing reports keep their location.

### v2.202.2 — Removed equipment shows Reason for removal AND Shop finding (2026-09-28)
Hardware Aircraft view showed only the finding; the AVR showed one or the other for earlier removals. Both now
list the reason, then the finding, each when recorded.

### v2.202.1 — MODMAN serials open Unit History (2026-09-28)
`modmanUnit()` folds every `/modmans` record sharing the primary serial into a unit-shaped object
(`'mm:<id>'`) that `openUnitHistory` and the ↻ chip read as-is. Linked in the Aircraft view and MODMAN tab.

### v2.202.0 — AVR form: quick-add people chips (2026-09-28)
Technician (Saudia Technic), Murtuza (NSG), Rizwan (NSG) pinned, then up to 5 regulars (2+ reports) by
frequency — derived from `/avr` attendees, no stored list. A chip fills the blank row with name, company,
usual role and usual mode, and hides while that person is listed.

### v2.201.1 — AVR: MODMAN Reason for removal shows (2026-09-28)
`satcomRows()` builds rows from a fixed field list and never exposed `removalReason`, so the report's MODMAN
path read it blank. Added.

### v2.201.0 — HBC+ software: FLS6 / SBC config / Local config (2026-09-27)
New `/aircraft` fields `fls6Version`, `sbcConfig`, `localConfig` (+ `*Date`), rules added. AVR report for
HBC+: "SBC config Pending" dropped from the config strip; one full-width **Software & Connectivity** card,
two-up (FLS6 · SBC Config / Local Config · WiFi Visibility), version mono + load date, SBC falling back to a
Done/Pending pill from `beamcfgStatus`; no OTA/Media/UGO/SIM rows. AVR form gains an HBC+ Software block
(HBC+ only) that writes changed versions to the aircraft dated the visit end; SBC recorded → `beamcfgStatus
= done`. Fleet ✎ editor has the fields. Retrofit reports unchanged.

### v2.200.0 — AVR: swapped-this-visit tags + Reason for removal (2026-09-25)
Equipment fitted inside the report's own `dateStart → dateEnd` gets a green **INSTALLED** tag + faint green
row/edge; removed inside it, a red **REMOVED** tag + faint red row/edge and a **Reason for removal** line
(shop finding added if any). Earlier removals keep Shop finding, falling back to the reason. `removedUnits`
now carry `reason`. Derived from report dates, so every past/future AVR gets it.

### v2.199.0 — Unit lifecycle: a returning serial re-fits the same box (2026-09-25)
A repaired / NFF box fitted again gains a fitment on its existing `/units` record instead of being blocked
as a duplicate. `serialReuse` gate on every install path (blocks only on-wing-elsewhere, scrapped, dates
backwards, alt mismatch); merge-on-rename; Unit History modal + ↻ chip. Data: "483220010 EX / 050 EX" (ASL)
merged into 483220010 / ECL 050 (ex-AS61). Backup `2026-09-25-pre-serial-merge`.

### v2.198.1 — Hardware menu icon 🗄️ (2026-09-25)
User: the 🔧 wrench read as a tool and sat too close to Maintenance 🛠️. Tried 🖥️ in v2.198.0, then
settled on 🗄️ (an equipment rack). The icon appears only on the menu button.

### v2.197.0 — Media filter bar: Download menu of Media Loading Reports (2026-09-25)
User: an always-present ⤓ Download button (inline SVG arrow-to-tray) left of ＋ Add, public. It opens a
menu listing every released cycle's report (`mediaReportCycles()`, newest first; `MLR-YYYY-MM` pill,
"running" tag while a cycle is open). Each item is an `<a target="_blank">` to `#mlr=MMYY`, the same
soft-link mechanism as the timeline AVR pill. It replaces v2.196.0's pill, which only appeared while a
released month was the Cycle view. ⚠️ The menu closes on a timeout (`closeAssignMenuSoon`): an anchor
removed during its own click is disconnected and will not navigate.

### v2.196.0 — Media filter bar: MLR link for the viewed cycle (2026-09-25)
Superseded by v2.197.0 the same day: a green `MLR-YYYY-MM` pill shown only while a released month was
the Cycle view.

### v2.195.0 — Media widgets: released months show the cycle result (2026-09-25)
User: a released month's card shows loaded / eligible (the report's figures): Aug 35/39 · 89.7%, Sep
41/42 · 97.6%. It used to show the live count against today's fleet (Aug 1/42 · 2.4%, which read as a
failure). Once a newer month is the fleet's media, a small "N still on it" pill carries the live count.
Upcoming months, Light Media and No Media keep the live count / today's fleet, because they are current
states, not results. Light Media lost its lifetime "N loaded" pill.

### v2.194.0 — Eligible fleet per cycle: in service by close; editable override (2026-09-25)
User: a cycle's eligible aircraft = programme aircraft IN SERVICE by the cycle's close date —
`activatedDate`, else `retrofitEnd`. No date, or still in modification = NOT eligible (it used to count
an undated aircraft). One that loaded anyway always counts. The report's Fleet paragraph and Method now
name the aircraft left out (Aug: 39 of 42 — AQB 24-Aug, ASD 31-Aug, ASO 08-Sep; Sep: 42 of 42). New
optional `eligible` (integer, rules-validated) on a month overrides the count. The form's new Fleet
block shows loaded / eligible / % plus the calculation, and each month row shows "35/39 loaded".

### v2.193.0 — Light Media / No Media part numbers editable (2026-09-25)
User: both part numbers were hard-coded (`0526`, `/DEV$/`). They are now `partNumber` on
`/mediaCycles/light` and `/mediaCycles/none`, edited in the Media Widgets & Cycles form, with the
constants as defaults. Light Media's cycle = the trailing MMYY of its part number (`lightMediaCycle()`,
read by `isLightMediaCycle()`). The form refuses a code that is already a monthly cycle, or one that
counts as No Media. No Media = a source equal to its configured part number (`isNoMediaSource()`, used
by `parseMediaEntry` and `loadIsDev`). ⚠️ A source ending in DEV ALWAYS stays No Media, so older loads
never change meaning. The form list shows each one's part number.

### v2.192.0 — Media page ＋ Add: Media Widgets & Cycles form (2026-09-25)
User: a ＋ Add button on the Media page (shared add-btn/icon-btn, editor-only via updateMediaEditUI,
so it follows updateAuthUI). It opens one form listing every widget on the page — each month, Light
Media and No Media — with a Show/Hide switch and Edit. Months edit as before; Light Media edits its size
only (`/mediaCycles/light`); No Media has visibility only (`/mediaCycles/none`). Hidden = `hidden: true`.
Save is ONE multi-path PATCH on /mediaCycles: the selected record whole (disk snapshot carried) plus
`<other>/hidden` for any other switch that moved (never `x` + `x/hidden`). Rules: `$cycle` also accepts
`light`/`none` (no size required) and a boolean `hidden`. `rebuildMediaCycles()` ignores the two
non-month keys. The size is stored exact and every pill rounds it via `roundedSizeLabel()`.

### v2.191.0 — Media disks locked at cycle close (2026-09-25)
User: a disk's `content` tag is changed when the disk is re-used next month, so a closed cycle must
never read /assets live. `/mediaCycles/{c}` gains `disks/{id}` (nsgSerial, type, make, mfrSerial,
totalSize, location, custodian, content) + `disksSnapshotAt`. `autoSnapshotClosedCycles()` runs after
the initial load and every poll. For each cycle whose close date has PASSED (the day after `end`) and
that has no snapshot, it PATCHes the live match once. Only an editor can write, so it waits for a
signed-in editor. The rule makes `disksSnapshotAt` write-once. `saveMediaCycle` carries the snapshot
forward (its whole-record PUT would otherwise drop it). The report reads the snapshot only and captions
it "Locked at cycle close". Aug (4 disks) and Sep (6) were locked on 25-Sep-2026.

### v2.190.0 — Media report: no target, % on the bar, loading measured from disk delivery (2026-09-25)
User: every mention of the 95% target is removed (constant, curve line, bar marker, narrative, method),
and the verdict pill is now just Cycle closed / In progress. The fleet % rides at the end of the progress
fill. Journey labels are now **Media downloaded** and **Disks delivered** (the field stays `disksToTeam`).
⚠️ **Loading starts when the disks reach the loading team (Saudia Technic), not at "release".** The
Start paragraph measures the first load from `disksToTeam` when it is set (Sep: delivered 23-Aug, first
load 25-Aug = 2 days later), and falls back to the loading-window opening. The new "Disks to first load"
duration shows the same gap. The window's `start` is now called **Loading start** everywhere.

### v2.189.0 — Media Cycle form + /mediaCycles; Media Loading Report redesign (2026-09-25)
At the user's instruction. **New node `/mediaCycles/{MMYY}`**: `size` (exact, e.g. `799.7 GB`),
`partNumber` (optional), `start`, `end`, `contentDelivered`, `downloaded`, `disksDuplicated`,
`disksToTeam` (all DD-Mon-YYYY), `notes`, `updatedAt`. Four edits made (rules, backup, restore,
verify). Seeded with Aug/Sep/Oct. `MEDIA_CYCLES` is now rebuilt IN PLACE from it
(`rebuildMediaCycles()`), with the code seed as the offline fallback. A cycle in the node
replaces its seed entry whole. Polled, in the initial fetch.
**Media Cycle form** (Activity › ＋ Add › Add / Edit Media Cycle, or ✏️ Edit cycle on a report)
creates a new month (defaults to the one after the newest) or edits any cycle, and saves with a
whole-record PUT. The widget pill rounds the size (799.7 → 800 GB).
**Report redesign**: identity row (cycle · size · part number), a fleet progress bar with the
target marker plus a proportional milestone strip, and a media journey (4 entered dates +
first/last aircraft, with ground lead / roll-out / end-to-end durations). Page 1 is the
executive one-pager; page 2 onwards is the detail, which gains a **Media disks** table (Hardware ›
Assets `media_disk` whose `content` names the month, e.g. "Media Sep 2026"). "Data delivered"
was removed at the user's request. A released-but-open cycle now gets an "In progress" report.

### v2.188.0 — October 2026 widget, cycle close dates, Media Loading Reports (2026-09-25)
Explicit cycle `end` (Aug 20-Aug, Sep 19-Sep) and October declared as upcoming. Derived Media Loading
Report per cycle in the Reports feed (MLR-YYYY-MM, `#mlr=MMYY`), rule-generated summary, 95% target.

### v2.187.0 — Menu reshuffle: Hardware public, Satcom → Hardware > MODEM (2026-09-24)
User-requested (agreed in chat before building). Main menu is now Home · Software · Hardware ·
Media · Maintenance · Fleet. **4G SIM and Satcom left the menu**:
- **Hardware is public**: `RESTRICTED_TABS = []`, so every sub-tab is readable signed out.
  Edit/Add still need sign-in. No rules change: /units and /assets were already public-read.
- **Satcom moved whole into Hardware > MODEM**, a new sub-tab after SIM:
  AIRCRAFT · ASSETS · SIM · MODEM · MODMAN · SERVER … Its markup moved into `#hwModem` inside
  `#hardware` with the same ids, so `populateSatcomTable`, the `satcom` fb bar, edit and
  Add MODMAN run unchanged. When `hwView === 'modem'`, `renderHwContent` hides the shared
  hw head/bar/content and shows `#hwModem`. It skips the repaint in `satcomEditMode`, the same
  guard the poll keeps. Hardware framing: a `MODEM` title with an "N/49 on wing" pill, the widget
  strip, a rounded `hw-filterbar`, and light Hardware table colours via class `.hw-modem-table`
  (so the frozen-head copy inherits it). Grouped heads are kept, recoloured.
- **Old names redirect**: `switchTab('sim')` → Hardware > SIM, `switchTab('satcom')` →
  Hardware > MODEM. The `#sim` page markup/code is kept dormant (user: redirect, keep code).
- Hardware > MODMAN (the /units serial view) is untouched. Nothing deleted, no data touched.

### v2.186.0 — Fleet HBC+ pill = Active only (2026-09-24)
User-requested: the HBC+ quick pill counted and showed all 8 HBC+ aircraft, including the five
FUTURE / In-Scope A321XLRs. It now shows Active HBC+ only (3 today: ASBA, ASBB, ASBE). New
`fleetSystemPillValue(system, status)` feeds both the hidden `system` axis and
`fleetSystemCount`, giving a non-Active HBC+ row a value no pill selects. Eclipse is unchanged.

### v2.185.0 — Fleet count: one programme definition (2026-09-24)
User-reported: the nav Fleet badge read 47 while the IFC Fleet widget read 49 (45 Active + 4 In
Retrofit). Cause: `programmeFleet()` counted aircraft with a `fit` on record, and two In-Retrofit
tails (ASAA, AS73) have no `fit`; the widget counted `fleetStatus` instead. Now one helper,
`inProgramme(a)` = fleetStatus Active or In Retrofit, drives `programmeFleet()`/`projectScope()`
(nav badge, status-bar count, Watchlist "of N", Aircraft in Scope), the IFC Fleet widget total
and `hwAircraftFleet()`. Active = retrofit 42 + linefit 3; programme = 49.

### v2.184.0 — AVR report: one-line Engagement & People bar (2026-09-24)
User-requested: the Engagement & People box (mode strip + group header + two-line person cards,
~130px) is now a single ~40px bar (`.ep-bar`): the engagement mode as a coloured pill (On-site
green, Remote blue, OTA navy, Monitoring amber), then each group as a small-caps caption
("ON AIRCRAFT · 2", "REMOTE · 1") followed by one-line chips "**Name** Company · Role"; the two
groups split by a hairline. Wraps only for long attendee lists. Old `.ep-box` CSS removed.

### v2.183.0 — AVR report: three leading facts under the masthead (2026-09-24)
User rejected v2.182's five equal columns: **Registration, Visit Date and Location** are the
three leading facts; Type and Config are supporting detail of the registration, not peers. The
white row under the navy band is now three free-standing items spread edge to edge — no boxes,
no dividers — each an icon (plane / calendar / pin) + label / large value / supporting line.
The registration is largest (25px, navy icon) with **Type** and **Config** as small labelled
pills attached directly beneath it; the date carries its weekday (or span), the location its
Line/Hangar bay. Navy title band + framed Report Reference unchanged.

### v2.182.0 — AVR report: masthead redesign (2026-09-24)
User-requested full redesign of the title + identity band ("unorganised and chaotic"). The loose
kicker/title row, the floating green reference and the mixed-style band (navy plate + light cells
+ outlined/green pills) are replaced by ONE masthead card (`.mast`):
- **Navy top band** — "Saudia Connectivity · IFEC Programme" kicker + the report title (e.g.
  "Aircraft Visit Report"; "Report" appended unless the type already says it; Draft flag
  beside it) on the left; the **Report Reference** as a framed, labelled block on the right.
- **White facts row** on one 5-column grid — Registration · Aircraft Type · Config · Visit
  Date · Location. Every cell: small-caps label / value / optional muted sub-line (weekday or
  "N days"; the Line/Hangar bay). Values bottom-aligned to one baseline, registration alone
  set larger. No pills — uniform typography carries the grouping. A cross-month range
  shows the start date with "→ end · N days" beneath. Wraps to 2-up under 640px.
Old `.rpt-titleband`/`.rpt-meta`/plate/pill CSS removed.

### v2.181.2 — AVR report: labelled Type / Config pills on the plate (2026-09-24)
User-requested: the registration plate's sub-line now reads **TYPE** `A320-214` · **CONFIG** `32N` —
each a small caption followed by its value in an outlined pill — so the values say what they are.

### v2.181.1 — AVR report: plain "Mod end" caption (2026-09-24)
User-requested: the in-window track's end caption is just **Mod end** (the "· back in service"
helper text removed) — Mod start / Mod end are label + date only, in every AVR.

### v2.181.0 — AVR report: activation pinned inside the mod window (2026-09-24)
User-reported: the official **Mod end is the return to commercial service**, so most aircraft
(20 of the fleet today — AQA, AQB, AQJ, AS55…) are **activated a few days BEFORE mod end**. The
milestone strip drew Activated after Mod end regardless, out of date order. Now, when
`activatedDate` falls inside [retrofitStart, retrofitEnd) the strip draws a **proportional
track** (`.ms-prop`): Mod start left, **Mod end · back in service** right, and the activation
dot pinned at its real date position, the bar turning green from activation onward. The
activation caption rides ABOVE the bar ("Activated · 3 days before mod end", aligned
left/centre/right by position) so it never collides with the Mod end caption; the window
length ("30 days mod window") sits centred beneath. An activation during a still-open window
uses today as the end (amber, "so far"). Activation after mod end keeps the three-node
"N days to service" layout.

### v2.180.0 — AVR report: identity band redesign + spec-card refinements (2026-09-24)
User-requested follow-up to v2.179.
- **Identity band** rebuilt: the Aircraft cell is a navy registration plate (HZ-AS61) with type +
  cabin-config pill on a sub-line; **Visit Date** carries the weekday (or "N days" for a
  multi-day visit); **Location** is the station with the Line/Hangar bay as a green pill.
- **MODMAN S/N** is one row: Kontron serial + a blue `ECL 041` pill (`AST …` for Astronics), so
  MODMAN and Airframe are both five rows and level.
- Labels Title Case on the report only (via `RPT_LABEL`; `avrDossierRows` untouched):
  Delivery / Age, IFE System, **Middleware Version**, Middleware Loaded, Media Cycle, WiFi
  Visibility, SIM Roaming, Hughes Chassis ID, **Taurus IPHO Mode**.
- **Seats**: "Business 12 · Economy 132" as text + a navy `144 seats` total pill.
- **Install site**: "Installed at 📍 Qatar" as a pill — red when abroad, grey at base/linefit.
- `kvRow` gained a `'raw'` hint for pre-escaped HTML values.

### v2.179.0 — AVR report: compact spec sheet + milestone strip (2026-09-24)
User-requested redesign of the four boxed spec sections on the AVR PDF (`buildAvrReportDoc`),
which spent ~50px per fact in 3/4-across label-over-value cells. They are now ONE section,
**Aircraft & Configuration**:
- a **milestone strip**: IFC system / fit pills + install site (red when abroad; never for a
  linefit's factory) + last heartbeat / previous IFC as chips, over a dot-to-dot track
  Mod start ━ *window* ━ Mod end ┄ *N days to service* ┄ ◉ Activated (date · site). Ongoing
  retrofit draws an amber dashed "Xd so far" to an open node; retrofit ended but not active
  draws a grey "Activation · Pending"; a lone milestone (linefit SBC config) is a chip, not a track.
- a **2 × 2 grid of label ⟷ value cards**: Airframe · MODMAN & Commissioning · Software ·
  Media & Connectivity. Serials/MSN in mono; IPHO becomes a green/red pill. Stacks to one
  column under 600px.
The section is ~25% shorter for AS61 and reads as a spec sheet. `rptPanel`/`dossierGrid` and the
`.rpt-panel`/`.rpt-grid` CSS were removed (no other users). The whole report now prints with
`print-color-adjust:exact`, so pills, header fills and the milestone dots survive in the PDF.
`avrDossierRows()` is unchanged — the on-screen dossier is untouched.

### v2.178.0 — AVR report: Work Carried Out table carded too (2026-09-24)
User-requested. The **Work Carried Out** table now gets the same `.tbl-card` shell as the
equipment tables (rounded border, soft-fill header), so every block on the report reads as a
card. The soft header fill was broadened from `.eqtbl` to any carded `.tbl`. Print safety:
carded tables switch to `overflow:visible` under `@media print` so a long, multi-page Work
Carried Out table FLOWS across pages (the on-screen `overflow:hidden` used for rounded
corners would otherwise suppress fragmentation and clip it); rows still stay whole.

### v2.177.0 — AVR report: bordered spec panels + carded equipment tables (2026-09-24)
User-requested visual pass on the AVR PDF (`buildAvrReportDoc`). The four spec sections —
**Aircraft, Specifications, MODMAN & Commissioning, Software & Media** — that were loose
3/4-column label stacks are now **bordered cards** matching the identity band and Engagement
box: white cells on a 1px hairline grid, via a new `rptPanel(rows, cols, tailCells, tailSpan)`
helper. The last row is padded with `.di-fill` blanks so the gridlines stay clean with no
coloured gap; the Aircraft seat-config LOPA rides as a span-2 tail cell. Accents preserved
(Install-site alert red, Activation green, WiFi/roaming pills). The **Installed / Removed
Equipment** tables are wrapped in a matching `.tbl-card` (rounded border, soft header fill).
Small panels get `break-inside: avoid` in print; the equipment cards flow so a long list
still paginates. New CSS: `.rpt-panel` / `.rpt-panel.cols-4` / `.tbl-card`.

### v2.176.0 — AVR report: removed equipment sorted oldest-first (2026-09-24)
User-requested. The **Removed Equipment** table in the AVR PDF report (`buildAvrReportDoc`)
now reads as a chronological removals log — **oldest removal at the top, newest at the
bottom** — instead of grouped by equipment type. `equipRemoved` is sorted by `removedDate`
ascending (via `dateSortKey(toISODate(...))`), tie-broken on install date then serial;
an undated removal sorts last. Installed Equipment and the on-screen card summary unchanged.

### v2.175.0 — Fix: KANDU serial mix-up + safer R&R serial entry (2026-09-24)
User-reported: AS61's KANDU history was wrong — 710342 showed two fitments and the middle
box **710350 was missing** (data corrected in the DB, not by code).

- **Root cause** — the Add-Activity R&R form takes *Removed S/N* as free text and never
  checked it against the box actually on wing. A swap logged 23-Sep-2026 typed the removed
  serial as **710342** (already off since 14-Apr), so `unitWritesForActivity` attached the
  removal to 710342 (a stray second fitment) and 710350 was never created; its earlier fit
  had been logged with a blank serial, leaving a serial-less KANDU on wing.
- **Data fix** — AS61 KANDU is now 710342 (29-Dec-2025→14-Apr-2026), 710350
  (14-Apr→23-Sep-2026, "Modem unable to Transmit any data", linked to the R&R), 710335
  (23-Sep-2026→on-wing). The phantom fitment was deleted and the blank unit became 710350.
- **Prevention (better entry)** — the Removed S/N field now shows a live hint of what is on
  wing (`onWingUnitFor`), **prefills** that serial on a new R&R, and a **pre-save guard**
  warns (confirm) when the typed removed serial is not the box currently fitted on that
  aircraft, before anything is written. Editing an existing activity keeps its own reconcile
  path. New fns: `onWingUnitFor` / `actSwapContext` / `syncActRemovedHint` /
  `prefillRemovedFromOnWing` / `onActPartChange`.

### v2.174.0 — Fix: LRU R&R double-listed on AVR reports (2026-09-22)
User-reported: the ASAD report showed **KRFU fitted / KRFU removed twice** (10 entries, not 8).

- **Root cause** — `avrReportMembers()` had two overlapping sources for component fit/remove.
  `base` (from `timelineRepoEntries()`) already carries every LRU fit/remove since **v2.172**
  made the Timeline unit pass whole-roster; a *second* pass over `/units` in
  `avrReportMembers` then re-listed the same swaps. Non-SIM/MODMAN LRUs (KRFU, IFE server,
  KANDU, antennas, CWAP, coax) appeared twice; MODMAN — skipped in that second pass — appeared
  once, which is exactly the asymmetry the user saw. Not a data duplicate: ASAD legitimately
  has three distinct KRFU fitments (S/N 37847 / 37181 / 37378).
- **Fix** — removed the now-redundant `/units` pass from `avrReportMembers`. The R&R still
  shows (via `base`), once, in its richer derived form (e.g. the IFE server's Eclipse `ECL`
  pill). Verified fleet-wide: 0 duplicate rows across all 23 reports; ASAD-2026-003 back to
  8 entries.

### v2.173.0 — Aircraft delivery events on the Timeline (2026-09-22)
User-directed. Aircraft **deliveries** now surface on the Overview Timeline + Activity feed,
filed under the existing **Operational** kind.

- **Derived, never stored** — a whole-roster pass in `timelineActivities()` reads
  `/fleetSpecs/{tail}.deliveryDate` (via `deliveryDateOf`) and emits an `Aircraft Delivered`
  row (`kind: 'operational'`, `delivery: true`). Like Activation/Modification, nothing is
  written and nothing is backfilled — the same delivery date shown on the Fleet page drives
  the row, so a correction there corrects the Timeline. Not Active-only: a just-delivered
  airframe still Installed (e.g. **ASBE**, delivered 21-Sep-2026) shows its delivery.
- **Scope gate** — `DELIVERY_TIMELINE_FROM = '2024-01-01'`: only 2024-onward deliveries
  (11 aircraft) render, so the older fleet does not bury the recent, relevant hand-overs.
  Widen or drop the constant to show more history.
- **Renders as a milestone, not an outage** — a delivery row carries a 🛬 mark and **no**
  `tl-ops-out` red accent (branch on `x.delivery` in `renderRow`/`renderRepoRow`); the repo
  source tag reads **Fleet**. No location pill: `deliveryDate` stores no place and
  `retrofitLocation` is the install site, not where the aircraft was handed over.

### v2.170.0–v2.172.0 — Dual-serial + full unit fit/remove on the Timeline (2026-09-21)
User-directed, three increments on `timelineActivities()` (Overview Timeline + Activity feed).

- **v2.170.0 — MODMAN dual serial.** MODMAN fit/remove rows read the Hardware way: the
  **Kontron S/N in the `sub` text** and the **Eclipse S/N as a blue `ECL 000` pill**. New
  item field `ecl` (raw `m.eclipseSn`) + new `tlEclPill()` helper (reuses `.hw-ecl-pill`,
  adds `.tl-ecl-pill` margin); rendered in both `renderRow` (Home) and `renderRepoRow`
  (Activity). Eclipse S/N kept searchable via the search haystacks (`eclipseSnDisplay(x.ecl)`
  added at both `renderMaintenanceRepo` filter and `timelineHaystack`). A321XLR Astronics
  boxes keep the single `S/N nnn`, no pill.
- **v2.171.0 — IFE server R&R (superseded).** `isDualEclipseLru()` helper; injected the
  server's Kontron+Eclipse onto the `hardware_rr` **activity** row (looked up from `/units`
  by the R&R's `newPart`/`oldPart` Kontron serial). **Reverted in v2.172** — see below.
- **v2.172.0 — all LRUs from `/units`.** Generalised the MODMAN pass to the whole unit
  register: a pass over `unitEntries()` (skipping `SIM_LRU_IDS` + `modman`/`lf_modman`)
  emits `{label} fitted`/`{label} removed` per fitment on its `fittedDate`/`removedDate` —
  IFE server, KANDU, KRFU, RX/TX antennas, CWAP, waveguide, coax. `sub = S/N {u.serial}`;
  dual-identity LRUs (server) also set `ecl = u.altSerial` for the pill; multi-position
  units carry the slot (`CWAP 1 fitted`). Every past fitment imported on its own date;
  future R&Rs appear automatically (an R&R writes the `/units` fitment). The v2.171
  activity-row injection was reverted here so the serial lives only on the derived rows,
  not shown twice. ~95 rows across roster history; `isBaselineRecord()` guards only the
  `/activities` pass, so baseline fits DO appear here.

### v2.169.0 — Shop Report status + finding on removed equipment (2026-09-20)
User-directed. Hardware **Aircraft** view and the **AVR PDF/report**, in parallel.

- **Aircraft view (`renderHwByAircraft`)** — the one merged equipment table is now **two labelled
  tables**: *Installed Equipment* (unchanged 6 cols) and *Removed Equipment*, which swaps the
  always-`REMOVED` Status column for a **Shop Report** status pill (`.status-badge.shop-badge`,
  `shopStatusLabel`) and hangs the full **shop finding** on a muted `↳` second line
  (`.hw-shop-finding-row` / `.hw-finding-cell`) beneath each removed LRU when one is recorded.
  Editable → the pill is a `.hw-shop-cell-btn` that opens `openShopReport` / `openShopReportMm`.
- **AVR PDF/report (`printAvr` template)** — Removed Equipment table gains a **Shop Report** column
  (`.pill` + new `.pill-amber` for Awaiting; `shopShort`/`shopPill` local maps → Awaiting / In Shop /
  Repaired / NFF / Scrapped) and a `Shop finding:` continuation row. Each unit wrapped in its own
  `<tbody class="eq-grp">` (`break-inside:avoid`) so the finding stays with its row across a page break.
- **Data** — `satcomRows()` and `aircraftFitment().removedUnits` now carry `shopStatus`/`shopFinding`
  (MODMAN from `/modmans`, other LRUs from the `/units` fitment). No new node, no rules change —
  both views read the existing shop-report fields (`openShopReport` already wrote them).

### v2.166.0–v2.168.0 — Home timeline AVR pill + AVR PDF fixed (2026-09-19)
User-directed. See [[avr-pill-and-pdf-print-fix-v2166-2168]] and Where-things-stand.

- **v2.166.0** — Home timeline AVR reference restyled from plain green text into the green
  `.repo-visit-chip` pill (with `📋`); still the `#avr=<id>` deep-link anchor.
- **v2.167.0** — first pass at the blank PDF: inverted the print default (inline header for all,
  running bars only for Blink) after finding the v2.161 `is-webkit-print` script never runs on the
  `#avr` deep-link path.
- **v2.168.0** — removed the `position:fixed` running header/footer **entirely** (Chrome clipped the
  margin-offset head → logos vanished; WebKit blanks any fixed element). One inline header/footer
  with real `<img>` logos for every engine; dropped `is-webkit-print`/`print-blink`/`isPrintBlink`.
  Notes `break-inside:auto` (text flows across pages); `.rpt-meta` columns `1.55/0.95/1.25` +
  `.mv-lead { white-space:nowrap }` (aircraft tail·type·config on one line).

### v2.147.0 — Activation-location default is retrofit-aware; exceptions set
User-directed (2026-09-13). Encodes the rule "all other retrofits have the same install
site and activation" and records the exceptions.

- `activationLocationOf()` default is now retrofit-aware: explicit `activationLocation` wins;
  a **retrofit** falls back to its install site (`retrofitLocation`) — install == activation for
  every Jeddah retrofit; a **linefit** falls back to the Jeddah base (its install site is the
  delivery factory, never its activation).
- **Retrofit exceptions set to Jeddah** (abroad install, activated at base): AS59 (Jordan),
  AQL + AS60 (Malta), AS61 + AS67 (Qatar). These are the only abroad-install retrofits.
- **Linefits set to Jeddah:** ASBA, ASBB (Toulouse).

### v2.146.0 — Activation location is its own field; middleware site relabelled
User-directed (2026-09-13). Three concepts were sharing two fields; this separates them.

- **New `activationLocation` field** (rules leaf, ≤60, editable under Activation &
  Connectivity). Where the aircraft ENTERED SERVICE — independent of the install site
  (`retrofitLocation`, which may be abroad) and the middleware station (`completionLocation`).
  `activationLocationOf()` defaults to the **Jeddah** base until a tail overrides it, and both
  the report's Activation row and the Timeline "Entered Service" event now use it. Added to
  the re-key move list and the promote whitelist so it survives an UNKNOWN→tail promotion.
  Example that forced this out: **AS61** — install site **Qatar**, activation **Jeddah**
  (set explicitly).
- **`completionLocation` relabelled to "Middleware Site"** everywhere it shows (Software-tab
  column header — was misleadingly "Install Location" — the aircraft profile card, and the
  editor). It records only where the one-off middleware software load happened (Jeddah/Riyadh)
  and must never read as an airframe location. Data untouched.

### v2.145.0 — AVR report: activation ≠ Riyadh, Specifications 3-per-line, wrapped notes; degraded ≠ down
User-directed (2026-09-13). Four fixes to the printed AVR and the maintenance issue card.

- **Work Carried Out wraps in the page.** The Details sub-line no longer carries
  `white-space:nowrap` (it only ever suited a short S/N); a long service note — the
  MODMAN-failure text — was running off the right edge. Removed it and gave `table.tbl td`
  `overflow-wrap:anywhere` as the safety net for an unbreakable token.
- **Specifications reflowed three-to-a-line:** IFC / IFE / Fit · Mod start / Mod end /
  Mod window · Install site / Activation. Previous IFC trails the block so it never disturbs
  the grouping when present.
- **Activation no longer shows Riyadh.** The row derived from `completionLocation` +
  `completionDate` — but `completionLocation` records only the one-off middleware software-load
  station (Riyadh), not the airframe. Now it derives from `retrofitLocation` + `activatedDate`
  (Jeddah · date), agreeing with the Timeline "Entered Service" event. `completionLocation`
  data is untouched (still correct for the Software "Completion" cell and the middleware event).
- **Degraded ≠ down.** A degraded service issue now reads "Degraded N days" / "Degraded from"
  instead of "Down N days" / "Inoperative from" — degraded is intermittent, not a full outage.

### v2.144.0 — Hardware: full-edit rows, SIM master (roaming+spares), MODMAN shop queue, sub-menu
User-directed (2026-09-13). Four fixes toward the Hardware page being the single master.

- **Sub-menu** is now a row of INDIVIDUAL pill buttons that scroll in one row on a narrow
  phone (was a fused segmented bar). Count badges are house green + white, not red — red is
  for critical states only. ⚠️ Bug fixed: the container rules must be `.avr-viewtoggle.hw-viewtoggle`
  (two classes); the base `.avr-viewtoggle` is declared LATER in the sheet, so at equal
  specificity it won and its `overflow:hidden` clipped the scroll.
- **Full-edit blank rows**: every equipment blank row exposes ALL columns as editable boxes —
  serial, Eclipse alt, roaming (SIM), Fitted, Removed — via one unified creator `hwCreateFromRow`
  (replaced `hwCreateUnitFromField` + `hwCreateDualFromField`). Type a whole record at once.
- **SIM view** gains a Roaming column (edited inline to the SAME `/units` path the 4G SIM tab
  writes — `fitment.roaming`, or `unit.roaming` for a spare) and shows SPARE cards (SIMs with no
  tail on any fitment). Hardware can be the SIM master with no data lost when 4G SIM retires.
- **MODMAN** section gains the Removed / Shop Queue card list (from `/modmans` removed boxes) with
  an editable Reason for removal via `saveModmanField`. New `/modmans` `removalReason` field.

### v2.143.0 — Retire /units MODMAN: /modmans is the sole source
User-directed. `aircraftFitment()` now sources MODMAN from `/modmans` (so the Maintenance dossier,
report and baseline tool read it too); deleted all 43 `/units` MODMAN records (42 modman + 1
lf_modman), each verified to have a `/modmans` equivalent. `/units` 127→84.

### v2.142.0 — Hardware By-Aircraft: MODMAN reads /modmans
The By-Aircraft view was the last place reading the stale `/units` MODMAN copy; now `/modmans`,
editable inline via `saveModmanField`, with swap history. Self-corrected stale tails (e.g. ASC).

### v2.141.0 — Activation location = retrofit site, not the software-load station
Activation "Entered Service" now derives location from `retrofitLocation`, not `completionLocation`.
completionLocation records only where the one-off middleware 2.1.0 load happened (e.g. Riyadh) and
belongs on the Software event, not the airframe. 17 tails retrofitted in Jeddah were showing RUH.

### v2.140.0 — Hardware By-Aircraft: removed units shown alongside on-wing
Each slot shows its whole history — current box first, then removed boxes (muted "↳ label" rows).

### v2.139.0 — Hardware: editable Reason for Removal + Eclipse S/N on blank rows
Inline Reason-for-removal editor on the Removed / Shop Queue cards (`hwReasonField` +
`saveRemovalReason`). Dual blank rows get an Eclipse "type to add" (unified into `hwCreateFromRow`
in v2.144.0). Add SERVER modal accepts an Eclipse-only entry.

### v2.138.1–2.138.3 — Permission-denied fix + modals stop closing on backdrop click
- **2.138.1** ⚠️ Add-equipment "Permission denied" was a millisecond stamp: `addedAt`/`loggedAt`
  used bare `toISOString()` (…SS.mmmZ) but the rules require `…SSZ`. Every other write already
  strips millis with `.replace(/\.\d{3}Z$/, 'Z')`; these two flows had missed it.
- **2.138.2 / 2.138.3** — the Add-Activity modal, then EVERY modal, no longer close on a stray
  backdrop click (only Cancel/Save/Close). The small assign-menu popovers keep click-away.

### v2.138.0 — Hardware: Add-equipment flow, Days in By-Aircraft, Reset button
User-directed (2026-09-12). Additive.

- **Add button** in the Hardware filter bar (next to Edit), editor-only. On an equipment
  tab it opens that unit's Add form directly; in By-Aircraft view it first offers a menu
  to pick which equipment to add. **MODMAN routes to the Satcom Add MODMAN modal** (MODMAN
  lives in `/modmans`, not `/units`).
- **New Add-Equipment modal** (a `/units` unit): pick aircraft (+ position for CWAP,
  RX/TX for antenna). It reads the slot's fitment history and shows the previous box, so a
  new one **follows a previous removal** — it **pre-fills the install date from that
  removal date**. When a box is still on wing there, a checkbox records it as removed on
  the same date (a **swap**, one multi-path PATCH to `/units`). Dual units (SERVER) take
  both serials; dedup on same-LRU serial. `openHwAddModal` / `hwAddSyncSlot` / `saveHwAdd`.
- **Reset button** at the end of the actions row with the shared reset⇄back-to-top
  behaviour; `resetHardwarePage` clears search, type filter and expanded aircraft.
- **Days column added to the By-Aircraft table** (was missing).

### v2.137.0 — Hardware polish (all-caps tabs, MODMAN from /modmans, collapsible By-Aircraft) + Watchlist row format
User-directed (2026-09-12).

- Equipment tabs all-caps + renamed: **MODMAN, SERVER, KANDU, KRFU, ANTENNA, CWAP, SIM**.
- **MODMAN tab now reads `/modmans`** (the Satcom register) — every box incl. never-installed
  spares, with Kontron/Eclipse (Astronics on an XLR), install/removal dates, on-wing status
  and days. Edits write to `/modmans` (`saveModmanField`); badge = modman count.
- Record Installed / Removed buttons **removed from Hardware** (inline edit covers it). ⚠️ The
  bulk modal is still wired to the **Fleet tab's "Record Serials"** button — not deleted.
- Equipment tables: **Type column dropped, "Aircraft"→"TAIL"**; universal search matches tail
  · serial · alt-serial · **part number** (serial search fixed).
- **By-Aircraft is collapsible** (`hwExpandedAc` / `toggleHwAc`): header shows tail, type, fit,
  "N recorded"; adds a **Type filter** shown only in that view; rounded pill search.
- Sub-tab row: single line, smaller/tighter, scrolls sideways (added to `HSCROLL_SELECTOR` +
  the any-pointer scrollbar rules) instead of wrapping.
- **Watchlist:** per-row 🛬/🔧 emoji removed (group headers keep theirs); Maintenance rows now
  match Grounded — TAIL · type · status pill · `since <informedDate>` · days · detail. The
  `.tl-pinned-items .tl-grid` status column is content-width (mark cell hidden) so there is no
  dead gap between the type pill and the status.

### v2.136.0 / v2.136.1 — Serials tab merged into Hardware: one editable `/units` register
User-directed (2026-09-12). Removes a tab (authorised) — no data change; `/units` unchanged.

- **The Serials tab is gone.** Hardware is now the single unit register over `/units`. A
  centred equipment sub-tab row (same segmented `.avr-viewtoggle` as Maintenance) + a By-Aircraft
  view. `renderHardwarePage` → `renderHwToggle` + `renderHwContent` → `renderHwGroup` /
  `renderHwByAircraft`. `renderSerialsPage` is now an alias to `renderHardwarePage`; `RESTRICTED_TABS`
  dropped `'serials'`.
- **Everything editable in place** (v2.136.1): primary serial (`saveUnitSerial`, dedup guard),
  alt serial, position, and **Fitted + Removed dates**. Uniform ROW-PER-UNIT table (a swapped-out
  box stays as its own REMOVED row); a blank slot is an editable create-row (`hwCreateUnitFromField`).
  Entering a **Removed date flips the row to REMOVED** (`saveFitmentDate` sets `fitment.state`);
  Status + Days derive from it. MODMAN gained Kontron/Eclipse paired labels (an XLR box is Astronics).
- ⚠️ Dead code left as guarded no-ops (their DOM is gone): `renderHwList`, `renderHwDetail`, the old
  `renderSerialsPage` body, `hwSlotCell`/`hwSlotMatches`. A follow-up should delete them.

### v2.135.0 — Home "Out of Service" strip → grouped "Watchlist"
User-directed (2026-09-12). "Out of service" read as an IFC/W-IFE outage on a connectivity portal.

- The red home banner (`#timelinePinned`) is renamed **"📌 Watchlist"** (aircraft needing
  attention), split into two labelled groups: **Grounded** (🛬, `opsOutFleet` — physically not
  flying) and **Maintenance** (🔧, open `/issues` — flying but IFC/W-IFE service affected).
  Per-aircraft pin dropped (pin stays on the header only); combined count. `.issue-pill-partial` added.

### v2.134.0–2.134.3 — Maintenance Issues (IFC/W-IFE + Partial) and the nav
User-directed (2026-09-12). One rules change (`impact` regex gains `partial`).

- **Affected service** is now the two distinct failures: **IFC** (Inflight Connectivity) and
  **W-IFE** (Wireless Inflight Entertainment), or both. Form/on-screen use the abbreviation; the
  **printed report spells them out** (`issFull`). Legacy value `wifi` == W-IFE (no data migration).
- **Impact** gains a **Partial** state (one axis down, the other working) between Inoperative and
  Degraded — new `svc-partial` badge, Fleet Service-filter option, and rules regex.
- Nav: **"Activity" tab renamed "Maintenance"**, its red pill now counts **open maintenance issues**;
  moved to **4th position** (Home · Software · Media · Maintenance · Fleet · 4G SIM · Satcom). The
  Activities/Reports/Maintenance view toggle moved to its own centred row above the filter bar.

### v2.133.1 — AVRs derive a Timeline entry; Maintenance Issues can link to a report
User-directed (2026-09-11). Additive + one rules change (`/issues` gains
`originVisitId` / `resolutionVisitId`; no new node).

- **An AVR now puts itself on the Timeline.** New `kind:'visit'` pass in
  `timelineActivities()` — every AVR emits an entry on its `dateStart` (all report
  types). Before this a report only *pulled* in-window events into its own member list,
  so a bare Remote Support report with no logged activity was invisible on the Timeline.
  Derived (carries `avrId`), so editing the report date moves the entry; nothing stored
  twice. **Draft reports show only to editors** (`canEdit()` gate); published ones are on
  the public Timeline.
- **⚠️ `avrReportMembers` SKIPS `kind:'visit'`** — else a report would list its own visit
  entry as one of its members.
- **Repo/Overview:** 📋 mark, source tag **Report**, Kind filter gains **Report / Visit**.
  The repo row edits via `openAvrEditor(avrId)` and carries **no** add-to-report control
  (it *is* a report) and no self-referencing visit chip (`isVisit` in `renderRepoRow`).
- **Issue origin/fix pickers now list the tail's Reports AND Activities** as two
  optgroups with `v:`/`a:`-prefixed values (`issueLinkOptions`, `issueParseLink`), stored
  as `originVisitId`/`originActivityId` (and the resolution pair). The issue-card chip
  (`issueLinkChip`) opens a linked Report as a PDF (`printAvr`) or the Activity editor.
  So the AS76 remote-support visit that discovered the MODMAN fault links to the issue.

### v2.133.0 — Maintenance Issues: the IFC/WiFi service-outage axis (new `/issues` node)
User-directed (2026-09-11). New node — the four-edit checklist done (rules +
`backup.sh`/`restore.sh`/`verify-deployment.sh`). Rules deployed before the page.

- **A THIRD availability axis.** `/issues/{id}` records the IFC/WiFi **service** being
  inoperative or degraded on a still-flying aircraft — independent of `fleetStatus` (the
  WiFi programme) and `ops`/AOG (the airframe). AS76 with a failed MODMAN has an OPEN
  issue but no `ops` state, so it never reads as AOG. Fields: `tail`, `service`
  (wifi/ifc/both), `impact` (inop/degraded), `severity` (major/minor), `priority`
  (high/medium/low), `reason`/`detail`, `customer`, and three dates — `discoveredDate`
  (context), **`informedDate` (the OFFICIAL inoperative-from date fed to Display — NOT the
  discovery date)**, `resolvedDate` (empty = open) — plus `originActivityId` /
  `resolutionActivityId` links and `resolutionNote`.
- **Activity tab:** a third `＋ Add → 🔧 Add Maintenance Issue` item and a third **🔧
  Maintenance** view (`setAvrView('issues')` → `renderIssueFeed`; Open/Resolved cards, red
  open-count badge). Editor modal `openIssueEditor`/`saveIssue`/`deleteIssue`
  (`#issueEditOverlay`, `.ac-edit-*` shell). Public read-only; edits gated on `canEdit()`.
- **Fleet:** an `IFC INOP` (red) / `DEGRADED` (amber) sub-badge stacked UNDER the
  Connectivity Status pill — `svcStateForTail` (worst open impact), `row.dataset.svc`, no
  new column — plus a grouped **Service** filter.
- **Timeline:** derived `kind:'service'` entries (opened on `informedDate`, restored on
  `resolvedDate`) over the whole roster, on the Overview and the Activities repo, editable
  in place (✏️ → `openIssueEditor`, keyed by `issueId`; 🛜/✔ marks).
- **Left untouched:** the old manual `maintenance.open` flag on the Fleet ✎ modal (an open
  issue is the real "under maintenance" signal now, but removing it needs a decision).
- **Verified** by browser render (seeded data) + `check.sh` + live-hash. ⚠️ The signed-in
  DB write was **not** exercised this session (no credentials available); the write path
  mirrors the activity/ops save pattern against the deployed rules — confirm with one real add.

### v2.132.1 — Report: mod window only in Specifications, one-line top block, Completion→Activation
User-directed (2026-09-11). Cosmetic; no rules change, no new node.

- **Top block of the report is one line** — aircraft, dates, location. The duplicated
  Mod start / Mod end were removed from the PDF's `metaGrid` and the on-screen card's
  `metaCells` (the `isRetro` / `ac` locals went with them).
- **Modification window lives only in the renamed "Specifications" section** (was
  "Hardware", in both the PDF `<div class="sec">` and the on-screen dossier's
  `🔧` label). It still reads `a.retrofitStart/End` — i.e. the Fleet page's retrofit
  columns, which write `node:'ac'` (`/aircraft`), the single source for those dates.
- **Retrofit "Completion" row → "Activation"** in `avrDossierRows` (affects both the
  PDF and the on-screen dossier).

### v2.132.0 — AVR: one-line PDF details, Line/Hangar location, add-to-report on all rows, clickable ref; OTA widget compaction
User-directed (2026-09-11). Additive + one rules change (`/avr` gains `locArea`,
`locHangar`, `pins`); no new node.

- **PDF "Work Carried Out" is one line per entry** (universal template rule): the bold
  title, then every descriptor joined by ` · `, never stacked on `<br>`. Applies to the
  linked-activity path (task · tech · outcome) and the `x.sub` path alike; `.d-sub` styles
  the trailing text.
- **Location is a hierarchy** — airport → Line (→ stand) or Hangar (→ Old/New → bay).
  New `/avr` fields `locArea` (`line|hangar`) + `locHangar` (`old|new`); `bay` reused for
  the stand/bay text. `avrPlaceDetail()` / `avrLocationFull()` compose the label
  ("Jeddah — New Hangar H5"); legacy `hangar` (inside/outside) records still read. Editor
  form rebuilt: an Area select reveals the Old/New selector and steers the bay field
  (`avrOnAreaChange`). The old inside/outside `AVR_HANGAR` select was removed.
- **Add-to-report on EVERY Activities row, derived rows included.** Derived (auto-generated)
  rows carry no `/activities` id, so they pin to a report by a stable `repoEntryKey()` into
  a new `/avr/{id}/pins` map, unioned into `avrReportMembers`. Hand-logged activities keep
  the `visitId` path. One unified `openAddToReportMenu` + `pinDerivedToVisit` / `unpinDerived`;
  `repoRowByKey` maps a key back to its row for the menu; `visitsContaining()` drives the
  chip and the "already in report" marking. `openAssignMenu` was replaced.
- **The AVR reference chip in the Activities list is a link** — now a `<button>` that opens
  the report as a PDF in a new tab (`printAvr`).
- **Software OTA/Middleware cards stay one line** — `swCard` names the pending tails only
  while they fit (< 10); beyond that it states the count ("39 aircraft pending").

### v2.131.0 — One-button footer auth, Software completion cards + OTA patches, aligned feeds, menu fixes
User-directed (2026-09-11). Cosmetic / bugfix / additive; no rules change, no new node.

- **Footer is one auth button.** The identity readout was folded into the single
  Sign in / Sign out chip — the email no longer takes its own capsule. `#sysUserChip` /
  `#sysUser` are kept as `hidden` nodes so `updateSysUserChip()` and anything reading
  `sysUser` stays null-safe; who is signed in rides the auth chip's label + title.
- **Software tab → "Software Completion".** The Jeddah / Riyadh "completed by station"
  cards (`renderStationCompletion`, `#stationCompletionGrid`) were removed (user).
  `renderSwVersionWidgets()` now builds three cards via one `swCard({…})` shape:
  Middleware, OTA Patch #2, OTA Patch #3.
- **Middleware counts the In-Retrofit tails as pending.** New `inRetrofitSwFleet()`
  (whole roster, non-linefit, `fleetStatus === 'In Retrofit'`) — AQH, ASP today. The card
  reads 42 of 44 done, 2 pending, and names them; `swFleet()` (Active only) is unchanged,
  so every other count is untouched. OTA cards count `active + in-retrofit`; "done" is
  simply a stamped `otaPatchUTC` / `otaPatch3UTC`.
- **Menu badges get completion colour.** `setTabCount(id, n, ratio)` adds
  `.tab-count-done|warn|low` (green ≥100 %, amber ≥60 %, red below). Software 42/42 = green,
  Media 39/42 = amber. Selectors are `.tab-count.tab-count-*` **and**
  `.tab-button.active .tab-count.tab-count-*` so the colour holds on the open tab.
- **⚠️ Menu highlight glitch — `switchTab` took `event.target`.** That is the actually-clicked
  node — the count badge `<span>` or the emoji text, NOT the `.tab-button` — so clicking the
  number put `.active` on the span and the tab lost its highlight. Now resolved
  deterministically: `btn || tabButtonFor(tabName)`, then `.closest('.tab-button')`.
- **Home Timeline + Activity feed align on a shared column grid.** New `.tl-grid` +
  `tlCells({mark,reg,type,kind,main})`: a reserved icon slot (kept even when a row has no
  mark), then registration, type pill and kind bullet each in a fixed track — tails, types
  and bullets line up down the page. Applied to the three home `.tl-row` templates (normal,
  mod, pinned) and the activities `renderRepoRow`. **`avrReportRowHTML` (the other
  `.repo-row`, a date-first report row) is deliberately NOT `.tl-grid`.** Flex fallback under
  720 px so nothing is crushed on a phone.
- **⚠️ AVR print dropped every linked activity.** `printAvr(id)` read `avrLive[id]` raw, but
  the stored record carries no `.id`, and `avrReportMembers()` matches linked activities on
  `x.visitId === v.id` — so `=== undefined` dropped them all and the printed "Work carried
  out" table came out empty though the on-screen card (fed by `avrEntries()`, which adds
  `.id`) showed them. Fix: `const v = { id, ...avrLive[id] }`. (ASBA AVR: 0 → 3 entries.)

### v2.130.1 — Fix: Software Edit button gone after signing in
User-reported (2026-09-11). No rules change, no new node.

- **`signInForTabs()` now runs the full `updateAuthUI()`, not just `applyTabVisibility()`.**
  The page Edit buttons are painted only by `updateAuthUI()`; a table render repaints its
  own (`populateFleetTable → updateFleetEditUI`, etc.), but `populateAircraftTable()` has no
  such call, so the Software `editModeBtn` was revealed only by `updateAuthUI`. Since the
  status-bar sign-in (v2.127) called only `applyTabVisibility()`, the Software Edit button
  stayed hidden after signing in (other pages' buttons reappeared on navigating to them).
  `updateAuthUI()` calls `applyTabVisibility()` itself, so the restricted tabs still reveal.

### v2.130.0 — Reports count badge, Fleet config bullet + Type/search by config, Out-of-Service tile removed
User-directed (2026-09-11). Cosmetic/structural; no rules change, no new node (config reads
the existing `/fleet/{tail}/config`).

- **Reports toggle count is a red bullet, not "(2)".** `updateAvrEditUI()` now sets the
  toggle's innerHTML with an `.avr-vt-badge` span (the same red `#d64545` pill the nav's
  "new" totals use), so the Activity → Reports count reads the same way as the nav badge.
  Stays red on the green active toggle (`.avr-vt-btn.active .avr-vt-badge`).
- **Fleet: cabin/IFE config shown as a bullet beside Type.** The read-only Type cell now
  renders the type pill and a compact `.cfg-pill` (e.g. `32U`) tucked tight in a
  `.type-config` inline-flex — one pairing, no extra column. `row.dataset.config` set for
  filtering; config joins `row.dataset.search`.
- **Fleet Type filter lists configs too.** New `fleetConfigOptions()` (distinct config
  codes + counts) appended after the aircraft types in the one Type dropdown; the axis gets
  a bespoke `rowMatch` testing type OR config (no type value collides with a config code).
  Typing a config in the search box (e.g. `32U` → 7) lists every aircraft in it.
- **Fleet: Out-of-Service mini widget removed** (redundant with the AOG count pill above the
  table). `renderFleetWidgets()` now emits only IFC Fleet + SSID; `opsOutFleet()` still
  drives the AOG pill.

### v2.129.0 — Fleet combo widget, quick-filter + count fixes, table footers, shared reset/edit/add buttons
User-directed (2026-09-11). Cosmetic/structural; no rules change, no new node (the Fleet
`system` filter axis reads existing data — `data-system` is derived from the System column).

- **Fleet composition combo widget.** The separate Active Fleet + In Retrofit tiles are
  replaced by ONE split widget in `renderFleetWidgets()` — label **IFC Fleet**, an
  `N aircraft` bullet (active + retrofit = the programme, 46), `44 Active` / `In Retrofit 2`
  drawn against each other on a green/amber split bar. Reuses the SSID widget's
  `.ssid-figures`/`.ssid-track`; new `.fleet-total` / `.fleet-fill-active|retrofit` CSS.
- **Fleet quick pills → All / Eclipse / HBC+ / AOG** (Active dropped). Eclipse and HBC+ carry
  live counts (`fleetSystemCount`) and select on a new **hidden `system` axis**; each row
  carries `data-system = system || systemDefault(fit)` (the System column value). `fleetView()`
  gained `eclipse`/`hbc` modes; `fleetIsAllMode()` now includes `system`.
- **Removed the "N aircraft" chip beside the Fleet search box** (the fleet bar's `extra`) — it
  duplicated the pill/Filters counts. The count moved to the table foot (below).
- **Filter dropdown scroll bug FIXED.** The capture-phase `window` scroll handler that closes an
  anchored popover now **ignores scrolls that originate inside `.fb-pop`** (`e.target === pop ||
  pop.contains(e.target)`). Before, scrolling a long grouped dropdown (Fit+Status+Operational+
  SSID) dismissed it, so only the options visible without scrolling could be ticked.
- **Filter badge counts OPTIONS, not axes.** `fbGroupedCount()` and `fbActiveCount()` now sum
  the selected-option counts across (non-hidden) filters instead of counting touched axes — so
  three ticked Fit boxes read **3**, matching the open dropdown, not **1**.
- **Table count footers everywhere.** New shared `setTableCount(id, shown, total, noun)` writes
  `<shown> of <total> <noun>` (the Satcom "90 of 90 MODMANs" line generalised). Added
  `#aircraftCount`, `#mediaCount`, `#fleetCount` (`.table-count` foot `<p>`); Satcom switched to
  the shared helper. `applyAircraftFilters`/`applyMediaFilters`/`syncFleetCount` set them.
- **Reset ⇄ Back-to-top on ALL pages** (was Timeline-only). `timelineResetOrTop`/
  `syncTimelineTopBtn` replaced by generic `resetOrTop(btn, resetFn)` + `syncResetTopButtons()`;
  every reset button's `onclick` is now `resetOrTop(this, resetXTable)`. CSS `.tl-reset.to-top`
  → `.reset-btn.to-top`. ⚠️ Every `.filterbar` is `position: sticky`, which is what keeps the
  button on screen through the scroll — do not un-stick them.
- **Edit button: hidden signed-out, pencil signed-in.** `applyEditButton()` now sets
  `display:none` when `!canEdit()`; when unlocked it drives an `.icon-btn` (`.ib-icon` ✎ →
  💾 while editing, `.ib-label` = idle/active word). All seven markups became
  `edit-btn icon-btn` with a `✎`/label; the `🔒`/`🔓`/`edit-locked` states are gone.
  `updateAuthUI()` now also calls `updateSatcomEditUI()` so sign-out hides that one too.
- **Add button: `＋ Add`, responsive, one per page.** Every add button is `add-btn icon-btn`
  (`＋`/`Add`), collapsing to a bare `+` circle < 700px (shared rule now covers `.edit-btn`/
  `.add-btn`). The Activity tab's two adds (Add Visit + Add Activity) fold into ONE `#maintAddBtn`
  that opens `openActivityAddMenu()` — a small popover (reusing `.avr-assign-menu`) offering
  *Add Activity* / *Add Visit Report*. `avrAddBtn` / `maintAddActivityBtn` removed.

### v2.128.0 — Frosted nav bar below the title, live menu badges, clock never wraps
User-directed (2026-09-11), reversing part of v2.127.0. Cosmetic; no rules change.

- **Nav moved back OUT of the green header** into its own Apple-style frosted-glass bar
  (`.navbar`, `position: sticky; top: var(--header-h)`, translucent + `backdrop-filter` blur,
  `@supports` opaque fallback). The multicolour `.header::after` stripe is therefore back under
  the **title** (the "upper portion") rather than under the menu.
- **Menu restyled:** smaller, centred, dark ink on the frosted bar; the active item carries a
  **pill selection** (`.tab-button.active` background) instead of the gold underline.
- **Sticky chain restored:** `publishStickyHeights()` publishes the navbar's real height as
  `--tabs-h` again (v2.127 had held it at 0). ⚠️ This REVERSES that v2.127 note — the nav is a
  separate sticky element once more, so `--tabs-h` must carry its height. The `is-stuck` shadow
  moved to `.navbar` (the bar actually over the content).
- **Live menu badges:** `updateTabCounts()` fills `#tabCountSw` / `#tabCountMedia` /
  `#tabCountFleet` (same figures as the widgets) and a red `#tabCountAvr` = new AVRs (last 14
  days, viewer-visible), via `newAvrCount()`. Called from `updateMetrics()` and `renderAvrFeed()`.
- **Clock never wraps:** `.header-clock` is `white-space: nowrap`, so `HH:MM Z` can no longer
  break onto two lines at some zoom levels.

### v2.127.1 — Centre the menu on big screens, rename Overview → Home, tighten the timeline gap
User-directed (2026-09-11), a follow-up to v2.127.0.

- **Menu centred at ≥900px** — `.tabs { justify-content: center }` in a `min-width: 900px`
  query, Apple-style. Below 900px it stays left-aligned so the strip can still scroll
  sideways and no tab is stranded off the left edge.
- **Tab renamed** `📊 Overview` → `🏠 Home`. The tab id and `switchTab('overview')` are
  unchanged — only the label moved, so every internal reference still resolves.
- **Timeline gap** — `.timeline` top margin+padding (was `margin:30px 0; padding:20px 0`)
  zeroed to `margin:0 0 30px; padding:0 0 20px`. That spacing was sized for when the KPI
  widgets sat above it; with the widgets hidden by default (v2.127.0) it left a large blank
  band under the bar.

### v2.127.0 — Home overhaul: menu stitched into a thinner green bar, widgets & sign-in relocated
User-directed (2026-09-11). "Major update to the home page." Cosmetic/structural; no rules change.

- **Nav moved into the header.** `.header` is now `flex-direction: column`: a slimmer
  `.header-main` brand row (logo left, title centred, clock right) with the menu `.tabs`
  stitched directly beneath as one green bar (Apple-style). `.tabs` is green (white tab
  labels, gold active underline, 8px foot so the underline clears the accent stripe) and is
  **no longer its own sticky element** — it pins with the header.
- **Sticky chain:** because the nav lives inside `.header`, `--header-h` now spans the whole
  bar and `publishStickyHeights()` holds `--tabs-h` at `0px` so the filter-bar offset
  (`--sticky-top = header-h + tabs-h`) is not double-counted. ⚠️ Do not reintroduce a
  per-nav `--tabs-h`.
- **Sign-in left the tab bar for the status bar.** Control is `#sysAuthChip` →
  `footerAuthClick()`; label set by `updateFooterAuthChip()` (replaced `updateTabAuthButton`);
  `requireSignIn()` points at the sysbar chip. `#tabSignInBtn` and `.tab-signin*` CSS removed.
- **Global KPI widgets hidden by default.** `#globalWidgets` starts `display:none`;
  `#sysWidgetsChip` → `toggleGlobalWidgets()`, state in `localStorage.globalWidgetsOn`,
  applied at init by `applyGlobalWidgets()`. `syncTimelineFocus()` is the single owner of
  their display: shown only when `globalWidgetsOn && !timelineFocused`. This is the
  "bring the widgets back for a major update" path the user asked for.
- **Project Objectives removed** (HTML block + `renderObjectives()`); the `.objective-*` CSS
  is left as inert dead style. The Overview tab is now Timeline-only.

### v2.126.0 — Configuration register: new `/configs` node, fleet references it, IFE derives from config
User-directed (2026-09-11). The **two-database design**: a second reference DB so a whole
class of aircraft is described once. Rules deployed before the page.

- **New `/configs/{code}` node** keyed by cabin/IFE config code (`32U`, `32N`, `321`, `323`,
  `324`, `33R`, `333`, `33D`), each `{ manufacturer, family, model, ifeSupplier, ifeSystem }`.
  8 Airbus configs imported from a 97-aircraft source file; Boeing (`773`/`789`/`781`…) later.
- **`/fleet/{tail}/config`** added to all 99 aircraft. The 2 tails missing from the source —
  **ASAP, ASAQ** (A321-251NX) — set to `323` (Panasonic NeXT) per the user.
- `ifeSystemOf()` now derives IFE from `configsLive[a.config]` → combined "Panasonic eX1" /
  "Thales Avant"; legacy `IFE_BY_TYPE` (A321XLR only) stays as the no-config fallback.
- Wiring: `/configs` in the initial `Promise.all`, the low-traffic poll + its seed;
  `setFleetRoster` carries `config` into `aircraftData`. New-node four edits done (rules +
  backup/restore/verify-deployment). Data written via admin, backed up first.
- ⚠️ Live-load couldn't be verified in the hidden preview (throttled tab, fetches hang);
  derivation validated by seeding state, `/configs` readability by `curl`. Load wiring mirrors
  the proven `fleetSpecs` pattern.

### v2.125.0–v2.125.2 — Printable report opens in a new tab; logos, People/Engagement, MODMAN, no-wrap
User-directed (2026-09-11), across three deploys.

- **v2.125.0** — **Print/PDF opens a standalone report in a new tab** (`window.open` +
  `document.write`, all CSS inline, logos as data-URIs). The old approach filled a hidden
  `#avrPrint` div and called `window.print()`, which silently no-ops in embedded/preview
  contexts — it looked dead. Header carries the **Saudia + NSG logos**, a running header/footer
  in the `@page` margins, and a **download date+time** stamp; removed the dead `#avrPrint`
  element + its `@media print` CSS. Saved logo sources under `assets/logos/`.
- **v2.125.1** — baked the **official Saudia + NSG PNGs** in as data-URIs; merged **Engagement
  mode into the People section** and rebuilt People as two clean columns (On aircraft / Remote,
  names bold, no run-together text); moved **Summary up**, above People; renamed report sections
  **MODMAN → "MODMAN & Commissioning"**, **Software → "Software & Media"**.
- **v2.125.2** — NSG logo sized to match Saudia; **MODMAN** regrouped to Kontron/Eclipse/ESN →
  IPHO/Taurus MG ID/TID → Hughes Chassis ID/MAC Address ("Hughes ESN"→"ESN", "Hughes MAC"→"MAC
  Address"); **Work Carried Out** no longer wraps (Date/Category one line, S/N inline with title).

### v2.124.0–v2.124.2 — Reports (AVR) redesign: grouped People, head-row actions, tri-grouped dossier, retrofit type
User-directed (2026-09-11), across three deploys.

- **v2.124.0** — People in an opened report **cluster under two tags** (On aircraft / Remote)
  instead of a badge per name; removed the ugly thick dashed border on remote chips (a
  `border-style` with no width defaulted to `medium`). Collapsed feed row **drops the kind
  helpers** ("· Modem · …"), keeping just the entry count with the AVR ref beside it. **Action
  buttons moved onto the head row**, right-aligned, visible open *or* collapsed, gated by
  sign-in (viewers get Print only). Aircraft **dossier regrouped into Aircraft / Hardware /
  Software** (equipment + MODMAN under Hardware). **Multi-position LRUs number their slots**
  ("CWAP 1 fitted"). New **retrofit report type** that surfaces Mod start/end (rules already
  accept any `reportType` slug).
- **v2.124.1** — renamed the type to **"Aircraft Retrofit Completion Report"**; ASO's
  `reportType` set to `retrofit` in the DB.
- **v2.124.2** — MODMAN block: plain **Taurus MG ID / TID** (no old→new arrow), grouped Taurus
  (+IPHO) vs Hughes, dropped the Fitted date.
- Also this session (not versioned): fixed **AQB's IFE server serial** (moved `69` from Kontron
  `serial` to Eclipse `altSerial`), and **`resume.sh`** now lists every LRU type in the units
  figures (was capped at the top 4, hiding the IFE servers).

### v2.123.0 — Activity/Reports overhaul: inline ops editing, report types, attendee mode, report redesign
User-directed (2026-09-10), three items in one deploy. **Rules deployed before the page**
— two new `/avr` fields (`reportType`, attendee `mode`). No new node.

- **Operational History panel removed** from the Activity tab (`renderAvrExtras` now just
  clears its host). Every out-of-service period already shows as a row in the Activities
  repository, and those rows now carry an inline ✏️ that opens the same `opsEdit` modal.
  The derived operational Timeline rows gained an **`opsKey`** (`'__open'` or the `opsLog`
  key — `timelineActivities` switched `Object.values`→`Object.entries`); `renderRepoRow`
  reads it to draw the pencil (`openOpsPeriod(tail, opsKey)`). New periods still start from
  the Fleet page's Operational State control.
- **Reports are typed.** New `/avr/{id}/reportType` — rules validate **any lowercase slug**
  (`/^[a-z_]{2,30}$/`) so a new kind is one line in the `REPORT_TYPES` const, no rules
  change. Set: visit, remote_support, flight_test, test_flight, other; default `visit`.
  Shown as a header badge + in-report banner, chosen in the editor. The "Visit Reports"
  tab/toggle is renamed **Reports** (`avrView` values `activities|visits` unchanged).
- **Attendee mode.** New per-attendee `mode` (`present|remote`) — `present` is the default
  and is NOT stored (only a non-default `remote` is written). Distinguishes who was on the
  aircraft vs supporting remotely.
- **Report presentation redesigned** (`renderAvrCard`): type banner, **summary moved to the
  top** (was buried under the dossier), People with on-aircraft/remote badges, collapsible
  Aircraft dossier — now with a **Flightradar24 link** beside the tail (`fr24Url`/`FR24_ICON`)
  and an **IFE row** (`ifeSystemOf` → `IFE_BY_TYPE`; A321XLR = Panasonic Astrova, derived by
  type, not stored) — and **Work Carried Out** as a collapsible date/category/detail table.
  The print sheet mirrors it (title = report type, attendee modes) and **defers
  `window.print()` past two rAFs + a 60ms tick** so the just-injected `#avrPrint` sheet has
  painted (fix for blank-page prints).
- **Data:** ASBA AVR reclassified `remote_support`; its three NSG attendees marked `remote`,
  the Airbus rep left `present`.

### v2.122.0 — IFE server dual serial (Kontron + Eclipse) on the Serials tab
User request (2026-09-10). The IFE server is a dual-identity box like the MODMAN: one
physical unit carrying a **Kontron S/N** (the primary `/units serial`) AND an **Eclipse
S/N**. The second serial rides in the unit's existing **`altSerial`** field — already in
the rules, so **no rules change and no new node**. The IFE-server LRUs gained
`serialLabel`/`altSerialLabel`, which drives a paired display on the Serials tab (Kontron
on top, Eclipse beneath), editable in Edit mode via `saveUnitAltSerial` (a box property, so
it PATCHes `/units/{id}`, not a fitment). Serial search + CSV include the alt serial. Any
future two-serial box inherits this by config alone. Data: ASO 488493001/73 (removed) +
482607007/36 (on wing), ASD 476600004/60 (first fit) now carry their Eclipse S/N. ⚠️ AQB's
IFE server has `serial:69` (Eclipse-style) in the Kontron slot, no Eclipse — flagged to the
user, left untouched.

### v2.117.0–v2.121.0 — Activity tab reborn as the activity repository + Aircraft Visit Reports (AVR)
User-directed redesign (2026-09-10), shipped as deployed commits; `git log` has the full
reasoning. All bump `APP_BUILD` as well as `APP_VERSION`. **New node `/avr` and a new
field `/activities/{id}/visitId`** — rules deployed before the page each time; `/avr`
added to all four node lists (rules + backup/restore/verify).

- **v2.117.0 — AVR foundation.** The Activity tab (internal id `maintenance`) stopped
  being the aircraft-first maintenance two-pane and became a feed of Aircraft Visit
  Reports. New `/avr/{id}` holds visit-level facts (aircraft, ref `AVR-<TAIL>-<YEAR>-<nnn>`,
  dateStart/End, mode on_site|remote|ota|monitoring, location, bay, hangar, summary,
  status draft|published, attendees `{name,company,role}`). Activities gained `visitId`;
  a report's contents are DERIVED by matching it — no duplicate records. Tab made PUBLIC
  (removed from `RESTRICTED_TABS`): viewers see PUBLISHED reports read-only, editing gated
  on `canEdit()`. Draft→Publish gate (the DB is public-read). Print-to-PDF via a print
  stylesheet + `#avrPrint` + `body.printing-avr`.
- **v2.118.0 — Repository first.** Default view is the **Activities repository** —
  the whole `timelineActivities()` set grouped by date, view + edit (`/activities` rows)
  + a 📋 assign-to-visit menu; Visit Reports became a second view (`avrView` toggle). A
  report AUTO-INCLUDES the tail's derived Timeline events in the visit window plus its
  assigned activities. `apply` repaints only the active feed so search keeps focus.
- **v2.119.0 — Dossier + auto-summary.** Report/PDF carry a full aircraft dossier
  (`/fleetSpecs`, retrofit window, connectivity, installed serials, MODMAN identifiers).
  "✨ Generate from activities" builds a grouped bullet summary in the modal.
- **v2.120.0 — Component R&R.** `aircraftFitment` gained `removedUnits` (a swap shows
  "new S/N · replaced old S/N (off date)"); `avrReportMembers` also emits non-SIM/MODMAN
  `/units` fit/remove events in-window, so an IFE-server-style R&R reaches Work Carried
  Out. Readable seating (Business/Economy/Total).
- **v2.121.0 — IFC not IFE.** Corrected framing: this is In-Flight Connectivity, IFE is
  untouched. Current IFC system = existing `/fleet system`. New `/fleetSpecs` fields
  `ifcPrevious` (system removed in the mod, e.g. Taqnia) + `ifcNote`. New Fleet column
  **Prev. IFC** (Retrofit group, col 13; Comments → 14), inline-editable — which required
  a THIRD write path in `commitFleetChanges` → `/fleetSpecs` (`spMulti` + mirror). ⚠️
  Lesson: the Fleet save only wrote `/fleet` and `/aircraft`; a `/fleetSpecs` column needs
  its own bucket, PATCH and local mirror or the inline edit silently does nothing.

### v2.111.0–v2.116.0 — Timeline calendar strip: year/week layers, Reset↔Top, aspect ratio
Requests from the user (2026-09-08/09). Each shipped as its own deployed commit; see
`git log` for the full reasoning. All bump `APP_BUILD` as well as `APP_VERSION`.

- **v2.111.0 — Search matches MOD START / MOD END.** The phase label is drawn on the
  row from `modPhase`, not title/sub, so it was absent from `timelineHaystack()`;
  searching `mod start` / `mod end` returned an empty Timeline. Fold the phase text in.
- **v2.112.0 — Year layer.** The strip grouped by month only and grew without bound.
  Added a third drill-down level (year → month → day): earlier years fold to one
  brand-green `.cal-tile-year` (stacked-pages box-shadow), the current year opens with
  its months; `.cal-year-sep` fences year groups. State: `timelineYearOverrides` /
  `timelineYearIsOpen()` / `toggleTimelineYear()`.
- **v2.113.0 — Current month opens on THIS WEEK only.** Sunday-start (Saudi). Older days
  fold; `toggleCurrentMonthFull()` swaps to the whole month, split week by week, each
  week fronted by a `.cal-week-sep` marker carrying the Sunday-week number. Caret `▸`
  this-week / `▾` whole-month; the current month wears a faint green accent
  (`.cal-tile-current`). Helpers `weekStartSundayISO()` / `weekNumberSunday()`.
- **v2.114.0 — Week label reads `WEEK 37` in full** on the current-month tile sub-line
  (was `wk 37`).
- **v2.115.0 — Reset doubles as Back-to-top.** Past 500px of scroll on the Overview the
  pinned Reset morphs to a green `↑ Top` (`.to-top`); at the top it is `↺ Reset` again.
  `timelineResetOrTop()` + `syncTimelineTopBtn()`, one rAF-throttled scroll listener,
  re-synced on `switchTab()`.
- **v2.116.0 — Tile aspect ratio.** `.cal-tile-month` / `.cal-tile-count` are
  `white-space:nowrap` (9px, ellipsis) so `12 MONTHS` / `10 DAYS` cannot wrap and
  stretch the fixed-width tile; `body { text-size-adjust:100% }` stops mobile pinch-zoom
  font-boosting — the real trigger for the reflow.

⚠️ **Deploy lesson (recurring).** The stale-page auto-reload guard compares `APP_BUILD`,
NOT `APP_VERSION` (`checkForNewBuild()` → `deployed === APP_BUILD`). Three deploys this
session bumped only the version, so `version.json` never changed and open tabs never
reloaded. **Bump `APP_BUILD` on every deploy** (format `YYYY.MM.DD.NN`), then
`version-stamp.sh` (check.sh runs it) rewrites `version.json`.

### v2.110.0 — Modification derives from the Fleet retrofit window
Request from the user (2026-09-08).

The mod dates already live on the Fleet page — `retrofitStart` = "Mod Start",
`retrofitEnd` = "Mod End" (ONGOING when a start has no end), `retrofitLocation` = the
install site. So the Timeline now **derives** the Modification kind straight from those
aircraft fields (single source, like the ops out/back periods): `timelineActivities()`
iterates the **whole roster** and emits a **MOD START** row on `retrofitStart` and a
**MOD END** row on `retrofitEnd` carrying the days grounded (`groundedDaysLabel`). Both
rows carry `retrofitLocation` as the location pill, so each entry says WHEN and WHERE the
modification happened (user's explicit instruction). Line-fits have no retrofit window and
are skipped; a start with no end reads ONGOING; title is `${system} retrofit`.

Reverts the v2.109 manual path (per user): the Add-Activity `Mod End Date` field/section,
the `details.modEnd` field + rule, the activity-loop pairing and the history-card MOD badge
are gone; the `modification` activity category is a plain maintenance entry again. Kept the
vocabulary that drives the derived rows — the slate `tl-kind-modification` MOD START / MOD
END pills, the `.tl-mod` accent, the Modification filter, and the `groundedDays` helpers.
84 entries lit up from live retrofit data (44 starts, 40 ends, 4 ongoing). ⚠️ Lesson: when
a "new" concept's data already exists on another page, derive from it — don't add a parallel
hand-entry path (it came up empty because nobody types what the retrofit column already holds).

### v2.109.0 — Modification as a Timeline period (superseded by v2.110)
Request from the user (2026-09-08). First cut: a hand-entered `modification` activity with a
`details.modEnd` date, rendered as MOD START / MOD END period rows. Shipped and verified, then
reworked in v2.110 to derive from the Fleet retrofit column instead. The pill/accent/filter/
helper vocabulary introduced here survived the rework.

### v2.108.0 — Commission is its own Timeline kind, pill and filter
Request from the user (2026-09-08).

`modem_commissioning` was carrying kind `maintenance`, so it wore the amber MAINTENANCE pill
and only surfaced under the Maintenance filter. Split into its own `commission` kind: a cyan
`tl-kind-commission` COMMISSION pill (off the amber maintenance vocabulary, off software blue
and media green-teal), its own left-edge accent on the Activity history cards, and a new
Commission option in the Timeline Show dropdown. Kind is derived from the stored category, so
every past and future modem-commissioning activity retagged automatically — no data migration.

### v2.107.0 — Eclipse S/N shows without its `SN_` prefix
Request from the user (2026-09-08).

Eclipse MODMAN serials are stored with an `SN_` prefix (data entry keeps it, e.g.
`SN_066`) but the web app now shows only the number (`066`). New `eclipseSnDisplay()`
strips the leading `SN_` for **display only** — the stored Firebase record, the edit
field and the search haystack all keep the full form, so a save never loses the prefix
and searching either `066` or `SN_066` still matches.

Applied on the **Satcom table** — via an optional display formatter (`fmt`) threaded
through `serialCell`/`idCell`; the edit `<input>` still renders the raw `value`, so
editing is unaffected — and on the **Timeline** MODMAN rows (`S/N 066`). The cell's
`data-sort` uses the stripped value so the column sorts by what is shown. **Astronics**
serials carry no prefix and are untouched.

### v2.106.0 — OTA Patch #2 and #3 on the Timeline
Request from the user (2026-09-08).

The Software tab's two over-the-air patch stamps — `otaPatchUTC` (**Patch #2**) and
`otaPatch3UTC` (**Patch #3**), each a full UTC timestamp — now appear on the Timeline
under the **Software** pill. **Derived, never stored**: a new pass in
`timelineActivities()` emits one `software`-kind row per stamp, titled to match the
Software column headers (`OTA Patch #2` / `OTA Patch #3`), with the UTC time in the
subtitle. Location-independent (pushed over the air), so no pill, like a media load.

Over the **whole roster**, not Active-only (user: "for all aircraft") — an OTA patch
reaches an airframe whatever its service state, the same reasoning as the v2.105.0
fitment relaxation. At release: 42 Patch #2 rows, 2 Patch #3 (AS53, AS55). A stamp
edited on the Software tab updates the Timeline with it.

### v2.105.0 — MODMAN/SIM fitment reaches the Timeline for In-Retrofit tails
Request from the user (2026-09-08).

The Timeline's MODMAN and 4G SIM passes gated on `inScope()` (`fleetStatus === 'Active'`),
so a box or card fitted to an aircraft **still In Retrofit** never appeared — which is
exactly when a MODMAN/SIM is first fitted. ASO (assigned a MODMAN `SN_066` and a SIM on
08-Sep while In Retrofit) was invisible. A physical fitment/removal is a real event, like
an operational out-of-service period (already emitted over the whole roster), so both
passes now include **any airframe in the roster** (`if (!byTail[tail]) return;`), requiring
only a real tail — an off-wing/spare box with no aircraft still emits nothing. The
Maintenance/Hardware **activity** pass keeps its Active-only rule (`inScope`, still used).

### v2.104.0 — IPHO editable for in-retrofit tails; new-box comm defaults
Request from the user (2026-09-08).

**Satcom IPHO:** the IPHO Mode cell gated on `ac.fit === 'retrofit' && ac.fleetStatus ===
'Active'`, so a box assigned to a still-In-Retrofit tail (e.g. ASO) read a non-editable
`N/A` and the mode could not be set. `iphoApplies` now covers **any retrofit (or A321XLR)
box on wing regardless of fleet state**, so it shows an editable Disabled/Enabled cell
defaulting to **Disabled**.

**Add MODMAN defaults:** an on-wing box added via the Add MODMAN modal now starts
`commTaurus`/`commHughes` = **To-Do** (IPHO left Disabled, no `iphoStatus` written), so a
freshly-assigned aircraft begins un-commissioned as intended — previously an `active` box
defaulted its commissioning to Done via `defComm`.

### v2.103.0 — MODMAN install/removal on the Timeline
Request from the user (2026-09-06), the Satcom counterpart to v2.102.0.

Every MODMAN box's install/removal now appears on the Overview Timeline under the
**Hardware** pill — the whole Satcom register at once (51 fitted + 8 removed), and new
ones automatically. **Derived, never stored**, the same way the SIM pass is:
`timelineActivities()` gained a pass over `modmansLive` that emits one Hardware row per
`installDate` (`MODMAN fitted`) and one per `removalDate` (`MODMAN removed`). Unlike the
SIM register (per fitment), `/modmans` is **one record per box** with the dates stored on
it, so this is a flat pass over the boxes, not over fitments.

**The serial follows the supplier**, exactly as the Satcom table does: an **A321XLR**
(Airbus HBC+ linefit) carries an **Astronics** box shown by its **Astronics S/N**; every
other airframe is the legacy Eclipse+Kontron build shown by its **Eclipse S/N**
(`air.type === 'A321XLR' ? m.astronicsSn : m.eclipseSn`). Active-fleet-only like every
other programme event; no location pill (a box record stores none).

⚠️ **No de-dup guard, deliberately** — unlike SIM, MODMAN swaps are **not** also logged on
`/activities`, so a box only ever reaches the Timeline once. The one exception is a single
free-text `Modman Replacement` activity on ASBB (18-Aug, `lruId` empty), which now sits
beside the register's `MODMAN fitted 226` / `MODMAN removed 110` rows for that swap; it has
no clean signal to suppress on and carries a Jeddah location the register rows do not, so it
was left for the user to keep or delete.

### v2.102.0 — 4G SIM install/removal on the Timeline
Request from the user (2026-09-06).

Every SIM card's fitment history now appears on the Overview Timeline under the
**Hardware** pill — the whole 4G SIM register at once (51 fitted + 10 removed), and
new ones automatically from here on. **Derived, never stored**, the same way Activation
and Media are: `timelineActivities()` gained a SIM pass over `simUnitEntries()` +
`unitFitments()` that emits one Hardware row per `fittedDate` (`SIM Card fitted`) and one
per `removedDate` (`SIM Card removed`), each naming the card's **S/N** in the subtitle
(`formatSimSerial`, grouped in sixes). Nothing was written and nothing needed backfilling
— a date corrected on the 4G SIM tab corrects the Timeline with it.

⚠️ **SIM events are OWNED by this pass**, so the activity pass now **skips SIM
`hardware_rr` records** (`SIM_LRU_IDS.includes(details.lruId)`): a card swap on the Serials
tab writes BOTH an activity and the fitment (the 4 fitments carrying an `activityId`), and
without the skip AQJ/ASV's 16-Aug swaps showed twice. The per-card fitment rows also carry
the S/N the combined "Failed SIM" / "SIM card Replacement" activity rows did not.

Active-fleet-only, like every other programme event on the Timeline — a card on an
In-Retrofit airframe stays off the Overview until it enters service. A fitment stores no
location, so the rows carry no location pill (like a media load). No rules change, no new
node — pure derivation from `/units`.

### v2.101.0 — AOG = all out-of-service; editable ops history; return-date fix
Follow-up requests from the user (2026-09-06).

**Part 1 — AOG pill = every out-of-service aircraft**, not just the `aog` state. A new
**hidden `opsout` axis** on the fleet bar (`rowValue`: `dataset.ops` not in
`{in_service, future}`) drives the pill; `fleetPillCount('aog')` = `opsOutFleet().length`
and `fleetPillOn('aog')` = `fbSel('fleet','opsout').has('yes')`. `fleetIsAllMode` now
includes `opsout`. The pill keeps the label "AOG" (user's naming) though it means "out of
service". Same media-`age` / satcom-`todo` hidden-axis pattern.

**Part 2 — the return-date bug.** `commitFleetChanges` ALWAYS stamped **today** as a
period's `until` when an aircraft went back In Service, silently discarding the date the
user had entered — ASAD returned 05-Sep but recorded 06-Sep. Fixed two ways: (a) a
**"Returned on" date field** now appears in the Fleet ops cell when an out aircraft is set
to In Service (`opsReturning` in populateFleetTable, staged as `ops/until`, defaults to
today, editable); (b) commit archives `p['ops/until']` as the `until` rather than today.
⚠️ `ops/until` belongs to the period being CLOSED, so it is read straight from the pending
set, NOT through `opsPick` (whose fresh-period blanking would wipe it).

**Part 3 — editable Operational History in the Activity tab** (Design A, user's choice:
single source, no duplicate records). `renderMaintDetail` gained an **Operational
History** section between Installed Equipment and Activity History, listing
`opsPeriodsForAircraft(id)` — the OPEN period from `ops` (key `__open`) and CLOSED ones
from `opsLog`. ✏️ Edit / 🗑 Delete per period + ➕ Add. A dedicated modal (`#opsEditOverlay`
reusing the `.ac-edit-*` shell; `openOpsPeriod` / `saveOpsPeriod` / `deleteOpsPeriod` /
`initOpsEditModal`) writes straight to `/aircraft/{id}/ops` or `/opsLog/{key}` — the SAME
single source the Fleet column, pinned banner and Timeline read, so one edit corrects all
of them and nothing can drift. Closing an open period archives to opsLog + clears `ops` in
one PATCH (siblings — allowed). `__new` mints a closed period; editing a closed one keeps
its original key (no re-key on a since change, to avoid orphaning). No rules change — the
`ops`/`opsLog` fields already existed.

**Data fix.** ASAD `/aircraft/ASAD/opsLog/23_aug_2026_aog/until` corrected 06→05-Sep-2026
via `firebase-tools database:update --force` (admin bypasses rules; browser writes need an
editor uid). Timeline now shows ASAD returned 05-Sep (AOG · 13d).

### v2.100.0 — Fleet filter overhaul; HBC+ systems; activation-pill wrap
Requests from the user (2026-09-06).

**Part 1 — connectivity systems.** `Rave → HBC+` (now the linefit default; Eclipse stays
retrofit). `FLEET_SYSTEMS` gained **GX, Inmarsat, Viasat, Thales, SITA**. The badge class
is `sys-${sysSlug(name)}` — new `sysSlug()` drops non-alphanumerics so `'HBC+'` → `sys-hbc`
(a valid selector); each system has a CSS tint. No data migration (no aircraft stored
`Rave`); the editor modal's `system` opts derive from `FLEET_SYSTEMS`.

**Part 2 — activation-date pill wraps** to its own line (the cell uses `.deliv-stack`,
matching the Delivery column).

**Part 3 — the filter bar, rebuilt into a "logical bar".** Three quick pills **All /
Active / AOG**, each with a LIVE count bullet (`count:()=>n` on the pill; `fleetPillCount`),
behaving as one radio group (`fleetView(mode)` clears the bar then sets one axis; `All`
lights only when nothing narrows — `fleetIsAllMode` broadened). A standalone **Type**
dropdown with per-type counts (`fleetTypeOptions`, shown in the option list AND, when one
is picked, in the trigger via `fbTriggerText`); picking a type drops the Fit narrowing
(fbPick, fleet-only) so the count is honest. One **"Filters"** dropdown groups the
least-used axes (Fit / Status / Operational / SSID) via `grouped:true` +
`fbRenderGroupTrigger` / `fbGroupedCount` (key `barId:__more`, opened as a multi-group
popover; `fbPopHTML(barId,groups,titled,scope)` with scope `'group'` clears only those
axes). **Typing bypasses filters** (`searchClears`): the first character of a query clears
every applied filter so a filtered-out tail is still found. Narrow width keeps the three
pills + search and collapses Type + Filters into the compact Filters button
(`.fb-filters[data-bar="fleet"] .fb-quick` shows at all widths). ⚠️ All new fb hooks are
opt-in, so the other six bars are unchanged.

### v2.99.0 — Base station removed; Future aircraft; per-aircraft Edit modal
Three requests from the user (2026-09-06).

**Part 1 — Base station gone everywhere.** The `station` (JED/RUH) field is removed:
the Add-dialog "Base Station" select, the Maintenance detail-card row, the
`aircraftLocationOf` fallback, the roster mapping, and the rule in
`database.rules.json`. The 44 stored values were cleared in one `database:update`
(backed up first). ⚠️ The Overview Jeddah/Riyadh completion widgets are **not** driven
by `station` — they key off `completionLocation` — so they were untouched; don't assume
"base" and "completion site" are the same field.

**Part 2 — Future aircraft.** `delivered:false` on `/fleet` marks an undelivered
airframe (still with the manufacturer). It shows a **FUTURE** badge in the Operational
column, is isolated by a new "Future Aircraft" Operational filter option, and is
**excluded from every count** — it carries no `fit` (so `programmeFleet()` skips it) and
no status; `opsOutFleet()` also guards `delivered !== false` so a stray ops state can't
leak it into the Out-of-Service widget/Timeline. ⚠️ Invariant: a Future aircraft must
never have a `fit` or `fleetStatus`, or it re-enters the counts — the Edit modal refuses
such a save. The Add dialog gained a Delivery mode; an unknown tail auto-keys to a
type-prefixed placeholder (`XLR01`…, satisfies `[A-Z0-9]{2,10}`) and renders as
**UNKNOWN** with no FR24 link. New `/fleet` booleans `delivered` + `regUnknown` (rules
first, then page).

**Part 3 — per-aircraft Edit modal.** An ✎ button beside 🗑 (edit mode) opens a modal
exposing **every** stored field across `/fleet`, `/aircraft` and `/fleetSpecs`, in
sections, all editable. Changing the **Registration** re-keys the record — PATCH the
edits onto the old id, copy the (rules-filtered) records to the new tail, delete the old
key — which is how an UNKNOWN placeholder is promoted to its real tail. ⚠️ The re-key
copy runs each record through a whitelist (`AC_MOVE_*`) so it drops `regUnknown`, the
legacy `station`, and `pinHash` — a full-record PUT of any `$other` field the rules
reject would otherwise fail. `pinHash` is never shown or edited. Saves assemble
validated multi-node PATCHes using **deep-path leaves** (`ops/state`, `modem/taurus/mgId`,
`media/mediaCycle`) — never a group path beside a leaf, which Firebase rejects — with
dates as `DD-Mon-YYYY`, enums, and `null` to clear. ⚠️ Verified by intercepting the
PATCH bodies in-browser (no auth needed, no prod writes), the method the handoff already
prescribes for ops saves.

### v2.98.5 — Fleet head: align #/Comments to the column line, slim # divider, consistent foot
Follow-up to 2.98.4 (user, 2026-09-05), three fixes around the rowspan-2 identity
columns (#, Comments): (1) **Inconsistent bottom edge** — the sticky foot hairline was
keyed to `thead tr:last-child th`, but #/Comments sit in the FIRST head row (rowspan 2),
so their foot showed a bright gap. Rule now also targets `thead th[rowspan="2"]`, which
fixes Satcom's Aircraft/Status the same way at non-overflowing widths. (2) **# floated
high** — spanning both head rows with vertical-align middle centred it over the group
row; `#fleetTable` rowspan-2 heads now sit on the sub-row line (`vertical-align:bottom`
+ calibrated 12px) so #/Comments read level with Tail/Type/…. (3) **Bare edge at #** —
2.98.4 removed the divider entirely, which didn't look right; restored as an ordinary
full-height group divider (`.fleet-group` border-left on the Aircraft group cell +
`fleet-group-start` on the Tail sub-cell), slim and matching every other boundary
rather than the half-height stub. Verified in-browser. ⚠️ Lesson: a rowspan-2 head
cell is a child of the FIRST row, so any `tr:last-child` head styling silently skips it
even though it reaches the same foot.

### v2.98.4 — Fleet head: drop the half-height divider at the # column
Reported by the user (2026-09-05): the group border next to the `#` column read as
uneven. Cause: the Aircraft group cell carried `.fleet-group`'s white left divider,
but the sub-row `Tail` beneath it had no `fleet-group-start` — so the line ran only
the group-row's height and stopped, leaving a stub next to `#`. Aircraft is the
LEFTMOST group and `#` sits outside it, so it now drops the divider
(`border-left: none`) — the same call Satcom's leftmost group
(`satcom-group-details`) already makes, so the two grouped heads share one rule. No
lines added; every other boundary keeps its full-height divider (group cell +
`fleet-group-start` sub cell). Satcom audited and already consistent — unchanged.
⚠️ A grouped head's divider needs the border on BOTH the group cell and the
first sub-cell of the block, or it renders half-height.

### v2.98.3 — Tables: round every corner, not just the ones that overflow
Reported by the user (2026-09-05): the v2.98.2 soft border read as sharp on the
live page. Root cause was CSS, not deploy — the live hash matched local. The soft
`1px #e8ebee` border + `10px` radius were on `.table-scroll-wrapper`, but a radius
only crops content when the box clips, and a *fitting* table is deliberately
`overflow: visible` (so its sticky `<thead>` can pin to the page). With overflow
visible the square-cornered green head painted over the rounding, so every table
that fit at desktop width looked sharp while only the odd table wide enough to
overflow (`overflow: auto` → clips) rounded — hence "sharp / uneven / no borders".
Fix: `clip-path: inset(0 round 10px)` on the wrapper — it crops paint to the
rounded box without being a scroll container, so corners round and the
viewport-anchored sticky head (always inside the wrapper box when pinned) is never
clipped. `border-collapse` stays `collapse`, so the frozen-head clone is
undisturbed. Verified in-browser at 1600px across Software, Media, Fleet and
Satcom (both grouped-head), head still pinning. ⚠️ Lesson: `border-radius` on a
box that does not clip is inert — the sticky-head `overflow: visible` silently ate
the rounding, and it only showed on the minority of tables wide enough to trip
`overflow: auto`.

### v2.98.2 — Fleet: editable Mod dates + Ongoing, centred cells, soft table border
At the user's instruction (2026-09-05). Mod Start / Mod End are editable in edit mode
(retrofit only; linefit stays N/A), stored on `/aircraft` as `retrofitStart`/`retrofitEnd`
(rules already allowed them — routed through the `/aircraft` write and mirrored locally).
Mod End shows an amber **ONGOING** pill when a retrofit has a start on record but no
post-mod first flight yet. Every Fleet header and value is centre-aligned. New shared
table design language: `.table-scroll-wrapper` gets the soft border + radius the filter
bar and timeline blocks use (`1px #e8ebee`, 10px), across every page-level table.

### v2.98.1 — Fleet density pass: one-screen fit, group reorder, tiny pills
At the user's instruction (2026-09-05). Column groups reordered to Aircraft · Connectivity
· Retrofit (Activation Date became col 8, `FLEET_ACT_COL`). Whole table fits one laptop
screen with no horizontal scroll to ~1265px — 5px cell padding, 9–10px pill/badge fonts,
comments clipped with hover title (all by `.fleet-compact` class for the frozen-head clone).
Type rendered as a tiny coloured pill; Delivery header shortened, date stacked over age
centred; Mod Start/End squeezed to slim `dd-mmm-yy` bars; SaudiaWiFi relabelled **SSID**.

### v2.98.0 — Fleet: grouped columns, FR24 links, Scope + System, live count
At the user's instruction (2026-09-05). Grouped two-row header (Satcom pattern). Derived
Flightradar24 link icon per tail (`hz-<tail>`, inlined SVG, no stored field). Fit column
now reads six values (Retrofit · Linefit · In Retrofit · In Scope · No Scope · Not Started)
from a new `/fleet` `scope` field plus fit and fleetStatus — `fit` kept `retrofit`/`linefit`
only so scope figures stay correct. New `/fleet` `system` field (Eclipse/Rave, defaults
from fit). Delivery column now `dd-mmm-yyyy` (live data is day-level — the handoff's
month-year note was stale). **All** clears every filter + search; live `N aircraft` count
chip. Rules: added `fleet.scope` and `fleet.system`.

### v2.97.0 — Satcom: IPHO applies to A321XLR boxes too
At the user's instruction (2026-09-04). IPHO Mode was N/A for A321XLR (linefit/Astronics)
aircraft; the XLR uses IPHO as well, so its Enabled/Disabled pill is now live and editable
as soon as a box is added to an A321XLR — whatever the airframe's activation state.
`iphoApplies` in `satcomRows()` is now `!offWing && ((fit==='retrofit' && Active) ||
isAstronics)`. Active-retrofit and off-wing/other-not-active N/A behaviour unchanged. Note:
XLR boxes default to IPHO Disabled, so they surface under the To-Do filter until set to
Enabled (same as retrofit).

### v2.96.0 — Satcom: serials are supplier-specific (Astronics vs Eclipse/Kontron)
At the user's instruction (2026-09-04). The MODMAN supplier follows the airframe: an A321XLR
(Airbus HBC+ linefit) carries an Astronics box, every other airframe the legacy
Eclipse+Kontron build. `satcomRows()` derives `isAstronics = ac.type === 'A321XLR'`; a new
`serialCell()` shows a static grey **N/A** pill (`.sn-na`) for the serials that don't belong
to a box's supplier, in read AND edit mode (no input) — replacing the "N/A" the user had been
typing by hand. `handleSatcomEdit()` now repaints on an `aircraft` change so the serial (and
IPHO) cells flip live. The **Add MODMAN modal** greys the non-applicable serials and switches
the required identifier — Astronics S/N for an XLR box (no Kontron), Kontron S/N otherwise —
dedup keyed on whichever applies. Search haystack carries only the applicable serials.

### v2.95.0 — Satcom: Astronics S/N column
At the user's instruction (2026-09-04). Added an **Astronics S/N** column inside MODMAN
Details after Kontron — the A321XLR MODMAN is a different Astronics part number. New
`/modmans` field `astronicsSn` (rules: string ≤60, deployed ahead of the page). The insert
re-numbered every `data-col`/`sortTable()` arg from 5 on (colspan 5→6, Aircraft 12→13,
Status 13→14, IPHO 14→15) with body cells inserted to match — verified head↔body alignment
and shifted-column sorts in the browser. The three serials share a `.satcom-serial` class
(10px, tight padding, one-line body, wrapping heads) so the third column adds ~40px.

### v2.94.0 — Satcom filters: To-Do exclusive; IPHO folded into Commissioning
At the user's instruction (2026-09-04). Two filter-bar changes:
- **To-Do is now whole-bar exclusive** (was sticky/per-axis). It moved to its own hidden
  `todo` axis with a bespoke `satcomTodoPick()`; the new generic `bar.exclusive` +
  `fbExclusiveClear()` (called from `fbQuickToggle`/`fbPick`) make the four quick pills one
  radio group. Search stays orthogonal.
- **IPHO dropdown removed, folded into Commissioning.** The Commissioning dropdown now
  carries six per-module options (Taurus/Hughes To-Do·Done, IPHO Enabled·Disabled) matched
  by a new `filter.rowMatch(row, sel)` hook that ORs across three dataset fields.

### v2.93.0 — Accurate delivery dates (DD-Mon-YYYY)
At the user's instruction (2026-09-04). Three source files replaced the placeholder
month-year delivery dates with precise `DD/MM/YYYY` values — many of the originals were
years off (AQA "May 2012" → 17-May-2010; ASA "May 2012" → 29-Oct-2009). All 99 dated
airframes updated in `/fleetSpecs` to the canonical **DD-Mon-YYYY**; the 6 undelivered
A321XLRs (ASBC–ASBH), absent from the files, had `deliveryDate` cleared to null. Every
file aircraft matched the roster — none missing. `parseDeliveryDate` now reads the
precise form (via `toISODate`) with the month-year kept as a fallback, so the Aircraft
Age column still shows MMM-YY but its age pill is now day-accurate.

### v2.92.0 — Fleet: All pill, search, Aircraft Age column, header sort note
At the user's instruction (2026-09-03). Five things on the Fleet page:

- **`/fleetSpecs` is now loaded** — added to the initial fetch and the low-traffic poll
  (`fleetSpecsLive`), so the airframe reference data imported earlier is finally read by
  the page. A change re-renders the Fleet table.
- **Aircraft Age column** (new col 2): delivery month as **MMM-YY** with an age pill in
  the same shape as Activation Date (`deliveryShort`/`deliveryAge`, parsed from the
  `"May 2012"` month-year — day 1 stands in). `'—'` when the spec has no delivery date.
- **Search box** on the Fleet filter bar, matching tail, either type form, comments and
  location (rows now carry `data-search`).
- **"All" quick pill** (off by default): clears the Fit filter to show every aircraft in
  the database and re-sorts by **Aircraft Age, newest first**; toggling off restores the
  programme fits and the Activation-Date sort. `fbRenderQuick` gained an optional custom
  `onclick`/`isOn` so a pill can carry a bespoke action, not just toggle a Set value.
- **Header sort note** — the Software tab's `.th-order` "Newest first" caption, now on
  the Fleet table too: it sits under whichever column holds the code default sort
  (Activation Date, or Aircraft Age in All mode) and hides the moment the user sorts
  elsewhere. Header clicks route through `sortFleetTable` so the note re-syncs.

### v2.91.0 — Fleet default sort: newest activation first
At the user's instruction (2026-09-03). The Fleet table now opens **newest-activation
first** (`FLEET_DEFAULT_SORT` dir `1`→`-1` on the Activation Date column). The undated
sentinel on that column flipped `'99999999'`→`'00000000'` so aircraft with no activation
date sort to the **bottom** under the descending default instead of crowding the top
(`applyTableSort` compares these keys numerically). Data-only DB edits this session, no
code: HZ-ASF corrected to `A320-214`; ASBC–ASBH reverted to no-fit (NOT STARTED, hidden
by default) — only ASBA/ASBB remain linefit.

### v2.90.0 — A321ceo import (15) + A321XLR type rename & linefit
At the user's instruction (2026-09-03). A second source file, the A321-211 classic
(A321ceo) family, 15 aircraft. **9 of them are the tails the earlier dataset was
missing** (ASI, ASJ, ASK, ASL, ASN, ASO, ASQ, ASR, ASV) — already active retrofit
records, so only their `/fleetSpecs` was written, `/fleet` untouched. **6 are new**
(ASH, ASM, ASP, AST, ASU, ASW), added to `/fleet` as `{type: A321-211}`, no fit
(NOT STARTED). Fleet 99→**105**, fleetSpecs 90→**105**.

**A321XLR rename.** Per the user, `A321-253NY` is our verbose form of **A321XLR** and
all `HZ-ASB_` tails are A321XLR linefit. Stored `/fleet.type` for ASBA–ASBH is now the
simple **`A321XLR`** (the true Airbus variant `A321-253NY` stays in `/fleetSpecs`), and
ASBC–ASBH gained `fit: linefit` (ASBA/ASBB already were). The three hardcoded type
spots were renamed together — `TYPE_SHORT_LABEL`, `TYPE_PILL_COLORS`, the fallback
roster — as the code comment requires; `qtyByType`/`typeFamily` key on no XLR string, so
CWAP counts are unaffected. Marking the six XLRs linefit puts them in the programme:
`projectScope` 44→**50** and they show in the Fleet default view (as LINEFIT, status —).

⚠️ **Data conflict flagged, not fixed:** `HZ-ASF` is `A321-211` in the DB (pre-existing)
but the A320 source lists it as `A320-214` (MSN 04955, SkyTeam livery). Left as-is
pending the user's call.

### v2.89.0 — Full fleet import: 55 new aircraft, /fleetSpecs, "Not Started" fit
At the user's instruction (2026-09-03). Imported the whole Saudia narrowbody/widebody
roster from four JSON files (A320 ×37, A321 ×14, A321XLR ×8, A330 ×31 = 90 records).
**Merge, not overwrite:** the existing 44 `/fleet` and `/aircraft` records were left
byte-for-byte untouched (a `database:update` merge, verified against the pre-import
backup); 35 of the 44 also appear in the new files, and **9 (ASI, ASJ, ASK, ASL, ASN,
ASO, ASQ, ASR, ASV) are absent from the new dataset** and were preserved as-is. **55
new aircraft** were added to `/fleet` with only `{type}` — no `fit`, no `fleetStatus`,
no `station` (in scope, flying without WiFi, awaiting retrofit).

**New `/fleetSpecs/{tail}` node** (the 4-edit checklist: rules + backup/restore/verify
scripts) holds the reference data the schema had no home for — manufacturer, family,
variant, engine, seating, MSN, delivery month, remark — for all 90. Nothing renders it
yet; it is captured for a later UI.

**No-fit is now a first-class state.** `setFleetRoster` and `fleetStatusOf` no longer
coerce absent `fit`/`fleetStatus` to `retrofit`/`Active` — the coercion would have
flooded `activeFleet()` and every derived count with 55 not-yet-programme airframes.
The Fit column shows a muted **NOT STARTED** badge (`fitview: 'none'`) and Status shows
`—`. `programmeFleet()` (a `fit` on record) is the new scope for `projectScope`, the
Fleet widgets and the Timeline pinned denominator, so Overview/Software/Media stay on
the 44-aircraft programme. The Fleet page opens on the programme (Fit filter seeded
Retrofit + Linefit + In Retrofit); the dropdown's built-in **All** — or the new **Not
Started** option — reveals the other 55. Reset returns to the programme default.

### v2.88.0 — Overview pinned banner: collapsible, one-line, single dividers
At the user's instruction (2026-09-03). The "Pinned — Out of Service" banner had
grown tall enough to push the day timeline off the first screen. It is now **collapsed
by default to a single header line** — `📌 Out of Service`, an `N Aircraft` pill, the
registrations inline (`ASD · ASO · ASV · ASAD · AS58`), the `N of 44` count and a
chevron — and the header itself is the expand/collapse control (`toggleTimelinePinned`,
state in `timelinePinnedExpanded`, a DOM-only class toggle so it does not redraw the
whole timeline). **Double-line fix:** the per-aircraft rows re-used `.tl-row`, whose
own grey `border-bottom` and outer padding stacked on top of `.tl-pin`'s pink divider
and padding — two lines and doubled height per row. Now `.tl-pin` carries the single
divider and the inner `.tl-row` sheds its border and tightens to `6px 12px`, so each
aircraft reads as one neat section like the date rows below it.

### v2.87.0 — Timeline: Reset, focused view, Maintenance; shared icon-btn Reset
At the user's instruction (2026-09-03). A focus-first Overview and a project-wide
Reset pattern. **Reset button (global rule):** a new shared `.icon-btn`/`.reset-btn`
— a labelled icon that sheds its text to a `↺` circle below 700px, the same principle
the sort uses (`Newest First → an arrow`), now the project's icon-action pattern for
future designs. Applied to all six table Reset buttons AND the new Timeline Reset.
**Timeline:** Reset added at the end of the row (clears kind, search, sort); quick
pills are now Software · Hardware · Media (were Software/Media/Operational);
Maintenance added as a `Show` dropdown filter (modem commissioning, troubleshooting,
inspections all carry `kind: 'maintenance'` — previously only under All). **Focused
view (Overview only):** a kind or search hides the global KPI widgets and the Pinned
banner and scrolls to the Timeline, showing only what was asked for; Reset or clearing
the search brings them back. `syncTimelineFocus()` drives visibility (idempotent, run
on every render and on tab switch so the widgets never stay blank elsewhere);
`applyTimelineFilters()` grabs the scroll once, only on the default→focused transition.

### v2.86.0 — Overview timeline: search box + standard responsive filter bar
At the user's instruction (2026-09-03). The Overview timeline's control row moved
fully onto the shared filter-bar component (the `timeline` bar), the way every other
tab works, and gained a free-text **search** — matches an aircraft tail, a kind word,
or any word a row shows (a part name like MODMAN/KRFU, a location, an AOG reason);
every word must match. **Responsive:** quick pills above 980px, the `Show` dropdown
holds all kinds, and below 700px the whole row collapses to one button with a bottom
sheet — replacing the old bespoke pill row that only scrolled sideways and never
collapsed. Removed the `.tl-kind-pills`/`.tl-kind-menu` twin and the
`timelineKindFilter`/`setTimelineKind`/`applyTimelineKindFromBar`/`renderTimelineKindPills`
machinery. ⚠️ Because this bar's `apply` re-renders the Timeline (calling `fbRender`),
`renderTimeline` skips that rebuild while the search box is focused, or typing would
drop focus every keystroke.

### v2.85.1 — Media: Old means everything off the current cycle
At the user's instruction (2026-09-03). The Old pill was showing only previous + older
and silently excluding the No Media aircraft. It now means **everything except the
current running cycle** — the `age` rowValue is simply `latest ? 'current' : 'old'`, so
previous, older, Light Media and No Media are all Old. Current (the latest cycle) and
Old now partition the fleet, so the two pills between them account for every aircraft.

### v2.85.0 — Media tab: Current/Old pills, search, no July widget
At the user's instruction (2026-09-03). The Media filter bar is reordered and gains a
free-text search and two quick pills; the widget strip drops the July 2026 card.

**Widgets.** A new `MEDIA_WIDGET_MIN_CYCLE` (`'0826'`) gates the dated strip, so only
monthly widgets from **August 2026 onward** show — July and earlier are dropped from
the *strip only*; their loads, counts and table rows are untouched, and Light Media /
No Media (separate kinds, not months) are unaffected. The **No Media card lost its
`N loaded` pill** (`card()` gained a `hideTotal` flag): No Media means nothing was ever
loaded, so a loaded count there is meaningless. Every dated cycle keeps its total.

**Filter bar.** Order is now **Type · Status · Current · Old · Cycle · Search**. The
**Month dropdown (`cycle`) was removed** — the Cycle view and the search cover picking
a month, and it was the third dated-cycle control on one row. A **search box** matches
each row's tail, media part number (the source string) and month (code, full and short
form) via new per-row `data-search`.

**Current / Old.** Two quick pills on one **hidden `age` axis**, single-select so only
one is ever lit. **Current = the latest cycle; Old = previous + older**; Light Media
and No Media match neither. Below 980px the pills hide and the Status dropdown still
reaches Latest/Previous/Older, so nothing becomes unreachable.

**Filter component (shared).** Two new optional per-bar fields, used only by the media
bar so every other bar is unchanged: `hidden` filters take part in matching but render
no trigger (and stay out of the mobile sheet), and `quickAfter` interleaves the quick
pills after a named dropdown instead of the default pills-first position, letting them
sit *between* two dropdowns.

### v2.82.0 — Modem and Schedule tabs removed
At the user's instruction (2026-09-02). Satcom (the `/modmans` register) is now the
single reference for modem commissioning, so the Modem tab — a failed experiment —
was retired, and the forward-looking Schedule tab was no longer needed.

**Removed (Modem tab).** The 🛰️ tab button and `#modem` panel, ~21 modem-only
functions (`populateModemTable`, `renderModemPage`, `commitModemChanges`,
`renderModemWidgets`, the column-toggle set, `modemFleet`/`modemRows`, `stackedDate`,
etc.), the `modem` entry in `FILTER_BARS`, and all modem-table CSS. **Kept and shared
with Satcom:** `modemIdHTML()`, the `.modem-id`/`.modem-id-dim` base CSS, the IPHO
badge CSS, and `publishGroupHeadHeight()`.

**Removed (Schedule tab).** The 📅 tab button and `#schedule` panel, ~19
schedule-only functions, the Add-Entry modal, the `station-*`/`time-*` CSS, the
`/schedule` **live `EventSource` stream** and the per-minute `updateTimeRemaining`
`setInterval` (a forever-running timer, now gone — a small efficiency win). The
**`/schedule` node was deleted** from Firebase (backed up first), its rules block
removed, and its entry dropped from `backup.sh`, `restore.sh` and
`verify-deployment.sh`.

**Modem DATA kept, deliberately.** `/aircraft/{tail}/modem`, the MODMAN fields in
`/units`, and the `/modmans` node are all untouched; the `modem` rules block stays
declared and inert (like `se4`), so nothing is orphaned and re-adding a view would be
UI-only. IPHO editing continues on Software and Satcom. Net: 16,071 → ~14,530 lines,
40 functions removed, one live stream and one interval freed.

### v2.81.0 — Software tab: software-only, IPHO/SES and HBC+ removed, search added
At the user's instruction (2026-09-01): the Software tab now tracks only the
retrofit active fleet's software components.

**Removed.** The IPHO Mode and SES Migration columns and their two filters, plus
the now-dead `sesMigrationValue()` and the `iphoStatus`/`mg101Status` entries in
`handleAircraftEdit()`'s normaliser. IPHO stays filterable/editable on the Modem
and Satcom tabs (its own handlers); `mg101Status` is untouched in the data but has
**no editor anywhere now** — it awaits a home on a future modem/SES page. The
`row.dataset.ipho`/`.ses` also went.

**HBC+ table pulled off this tab** — heading and `#hbcTable` markup removed, and the
`populateHbcTable()` call dropped from the render path. `populateHbcTable()` and
`hbcFleet()` are **kept** and the `/fleet` linefit data is untouched, for a future
dedicated HBC+ page. The `#hbcTable` CSS is retained for that reuse.

**Renamed.** OTA Patch Date → **OTA PATCH#2** (label + data-label; field unchanged).

**Added.** A free-text search box on the filter bar (`search:` on the aircraft bar),
matching registration and software version — plus type and install location — off a
new `row.dataset.search`, the same mechanism the SIM/Satcom/Modem bars use.

The table is nine columns now (was eleven); the 8px compaction is kept but no longer
needed for fit. Verified in-browser: headers, row render, edit-mode render, search
and column sort all correct, no console errors.

### v2.80.1 — signOut: also drop the Satcom tab out of Edit Mode
`signOut()` reset every Edit Mode flag except `satcomEditMode` — the same gap that
once left the SIM page in Edit Mode across a sign-out, showing inputs nobody could
save. Added `satcomEditMode` to the reset (2026-09-01).

### v2.80.0 — Auto-reload an open tab when a newer build is deployed
At the user's instruction (2026-09-01): colleagues leave the dashboard open for days
and never reload, so they keep running whatever build they first loaded and never see
a deploy. The *data* was always live (streams + the low-traffic poll); the *page* was
not.

**How.** A tiny `version.json` ships in the same GitHub Pages deploy as `index.html`,
stamped from `APP_BUILD` by `scripts/version-stamp.sh`. Every open tab polls it every
60s — and on tab refocus/visibility — and when it names a build other than the one
running, the tab reloads. The reload navigates to `?v=<build>`, a URL the Pages HTML
cache (`Cache-Control: max-age=600`) has never seen, because a plain reload can be
served the same stale file for up to ten minutes. The check compares running vs
deployed build, so it self-corrects: a stale load just reloads again.

**Guarded.** Auto-reload waits while an edit is open — any tab in Edit Mode, any modal
(`[id$="Overlay"]`) open, or the caret in a field defers it (`isSafeToReload()`), and
the queued reload fires the instant the edit closes. So no half-typed AOG note is lost.

**New deploy step.** `check.sh` now fails if `version.json` has drifted from `APP_BUILD`
— run `./scripts/version-stamp.sh` after every version bump. version.json is derived
from the page, so it cannot lie about what shipped. Note: tabs already open at deploy
time do not yet carry the watcher — they pick it up on their next manual reload, and
auto-reload from then on.

### v2.79.0 — Satcom: IPHO into the Commissioning box; single-select quick pills
Two changes at the user's instruction (2026-09-01).

**Satcom.** IPHO Mode is renamed **IPHO** and moves *inside* the Commissioning Status
box, which now spans **three** columns — IPHO · Taurus · Hughes. Header only: the
`Commissioning Status` master goes `colspan=2`→`3`, IPHO drops its standalone
`rowspan=2` cell in the top row and becomes the box's left sub-column (`data-col=14`,
still sortable), and the box's left border (`.satcom-group-start`) moves from the Taurus
cell onto IPHO in both head and body — no body cell was reordered, so every `data-col`
is unchanged. The `.satcom-ipho-head` two-line wrap is gone (one short word now).

**To-Do broadened.** The Commissioning `comm` axis now reads **To-Do** when either
antenna is still To-Do **OR** the aircraft has **IPHO Disabled** — so To-Do surfaces a
fully-commissioned box whose IPHO is still off. Because the quick pill and the
Commissioning dropdown both read this one `rowValue`, both pick it up.

**Quick pills go single-select (global).** `fbQuickToggle` no longer toggles a value
into the set additively; a click now shows **only** that value, replacing whatever the
axis held (per-axis: Active↔Spare↔Removed replace each other), and re-clicking the lit
pill clears its axis (back to All). Pills on different axes still combine (Active +
To-Do, Active + Global). Multi-select within an axis now lives only in the dropdowns.
Applies to every bar with pills (4G SIM, Satcom).

### v2.78.0 — Satcom: IPHO Mode column
Adds an **IPHO Mode** column to the MODMAN register, between Status and the
Commissioning group. It shows the aircraft's existing top-level **`iphoStatus`** (the
same field the Software and Modem tabs use — one source of truth, no new field): a
tiny green **ENABLED** / amber **DISABLED** pill, editable in Edit mode via a dropdown
that writes `/aircraft/{tail}/iphoStatus`. `commitSatcomChanges` now splits that field
into a second `/aircraft` PATCH and mirrors it onto `aircraftLive`, repainting the
Software and Modem tabs too. IPHO applies only to **active retrofit** boxes; linefit
(HBC+), not-yet-active, and off-wing (spare/removed/unassigned) rows read a grey
**N/A** and offer no dropdown. A new **IPHO** dropdown filter (Enabled / Disabled) sits
beside Commissioning. No data migration: the four disabled tails (AS56, AS59, ASR, ASI)
are already `iphoStatus`-null, every other active retrofit aircraft already `completed`.

### v2.77.3 — Satcom: reworked filter bar
The quick pills become **Active · Spare · Removed · To-Do** (the Taurus ✓ / Hughes ✓
tick pills are gone). The two per-antenna commissioning dropdowns (**Taurus Comm.**,
**Hughes Comm.**) collapse into a single **Commissioning** dropdown offering **To-Do**
and **Done**, so the bar is now just **Status + Commissioning**. Commissioning is a
derived axis: a box reads To-Do if **either** antenna is still To-Do (so the To-Do pill
surfaces anything not fully commissioned), Done when neither is, and N/A boxes
(spare/removed) match neither. Per-antenna Done filtering was dropped on the user's
instruction. No data or rules change.

### v2.77.2 — Satcom: Removal Date moved beside Install Date
The Removal Date column moves from the far end (beside Status) into the front of
**MODMAN Details**, sitting between Install Date and Eclipse S/N so install → removal
reads left to right — the on-wing span the two dates describe. Its header wraps to
two lines (`satcom-rem-head`, `white-space: normal`) so the column stays only as wide
as its date content, while the body cells keep `satcom-tight`'s nowrap. Purely a
column reorder: `data-col` / `onclick` indices renumbered across the shifted columns
(Eclipse S/N→3 … MAC→11, Aircraft→12, Status→13, Removal Date→2), and the matching
`<td>` moved in `populateSatcomTable`. No data or rules change.

### v2.77.1 — Satcom: one widget row, N/A commissioning, tighter columns
Follow-up to v2.77.0 on the user's feedback. The two widget strips collapse to **one
row** — Active · Spare · Removed · Taurus Comm. · Hughes Comm. (Fault and Both dropped;
register counts are /register, the two commissioning counts /active). Commissioning
gains a derived **N/A** (grey) state for spare and removed boxes: a box not on an
aircraft has no commissioning state, so To-Do was wrong. N/A is derived from status in
`satcomRows()` (it WINS over any stored value, like the Removed derivation), shown as a
static pill and **not editable** — only an on-wing box offers the Done/To-Do dropdown.
N/A is filterable but **never stored**, so the rules stayed `done|todo` and did not need
redeploying. Space: the STATUS badge shrank to the ON-WING/Done pill scale (9px, scoped
to `#satcomTable`), and Aircraft/Status/Removal/Commissioning were pulled to their
content width (`.satcom-tight` = `nowrap` + `width:1%`) with table padding cut from
`12px 15px` to `7px 9px`, to reduce horizontal scrolling.

### v2.77.0 — Satcom: Commissioning Status replaces Comments
The **Comments** column was replaced by a boxed **Commissioning Status** group split into
**Taurus** and **Hughes** — a bordered double column (`.satcom-comm-end` right edge +
group-start left edge, borderless between), each a tiny Done (green) / To-Do (amber)
pill, editable in place via a compact dropdown. Commissioning is **derived** by default
(active → Done, else To-Do) with a stored value overriding, so the register read right
with no migration. Two new `/modmans` fields, `commTaurus`/`commHughes` (`done|todo`),
were added to `database.rules.json` and **deployed before the page** — `$other` is
`validate:false`, so an unlisted field is rejected and a save would have failed with
Permission denied. A new **"Commissioning · active boxes"** widget strip (Taurus /
Hughes / Both, /active) and two filter axes (commtaurus / commhughes) plus quick pills
were added, and the first four identity columns got a **MODMAN Details** master header.
Also a **TID ↔ Chassis-ID check**: when Taurus-New TID and Hughes Chassis ID encode
different unit numbers (leading zeros ignored via `satcomIdNum()`), both render bold +
underlined red with a "TID and Chassis ID Mismatch" hover note (`satcomTidMismatch()`).

### v2.76.4 — Satcom: a removal date marks the box Removed (ex-TAIL)
Marking a MODMAN as removed used to mean opening the Status dropdown and choosing
Removed by hand, on top of setting the aircraft and dates — easy to miss, so a box
with both dates still read Active. A **removal date now marks the box Removed** on
its own: the row shows `ex-TAIL` and the REMOVED badge the moment a removal date is
present (derived in `satcomRows()`, so it holds on load too, not only mid-edit).
In edit mode, typing a removal date auto-marks Removed and repaints; conversely,
picking Active/Fault/Spare clears the removal date, so the two can never contradict.
The three legacy `ex-` entries have no dates yet and are untouched — they keep their
stored `removed`. No data migration; existing records display correctly by derivation.

### v2.76.1 — Satcom: Status reads Active, not On-Wing
The Status badge and the Removal Date pill both said "On-Wing" on a fitted box, which
read as the same fact twice. Status now reads **ACTIVE** (matching the 4G SIM register),
while Removal Date keeps its **On-Wing** pill — the absence of a removal date is what
says the box is still on the aircraft. Label-only across the badge, the edit dropdown,
the filter, the quick pill, the widget and the Add-MODMAN dialog; the stored value is
still `active`, so every fitted box changed at once with no data write.

### v2.76.0 — Satcom: the MODMAN register
A new tab, 📡 Satcom, modelled on the 4G SIM register but listing every physical
MODMAN box rather than a SIM card. One row per box — on-wing, spare, faulty and
removed all appear, so a spare in the store and a box that came off an airframe are
both accounted for. Columns: Install Date (with the days pill), Eclipse S/N, Kontron
S/N, Taurus Old (MG ID · TID), Taurus New (MG ID · TID), Hughes (Chassis ID · ESN ·
MAC), Aircraft (`ex-TAIL` once removed), Status, Removal Date, Comments — every one
editable, plus Add MODMAN. Grouped two-row headers name which numbers belong to
which module, brand-coloured like the Modem tab (Hughes `#005DAC`), and the unit
number inside a Chassis ID / TID is promoted the same way. **Backed by a new
`/modmans` node** — a dedicated, AUTHORITATIVE home for a box's identity: it carries
two Taurus sets and a MAC that `/units` has no field for, and the Modem tab is to
read Kontron/Eclipse from it. Populated once from `Modman_Database_merged_v10.json`
(87 boxes: 41 on-wing, 39 spare, 4 fault, 3 removed). Install/removal dates are
entered later. The four node-list edits were made (rules + backup/restore/verify).

### v2.75.0 — Modem table reads clean: content-width columns, one identifier weight
The Modem table looked chaotic on a wide screen. Two causes, two fixes.
**Columns stretched.** It inherited `.aircraft-table { width: 100% }` under
`table-layout: auto`, but unlike the Software tab it has no greedy column to absorb
surplus width — so `auto` layout shared every spare pixel across all thirteen
columns and blew the date columns out to ~3× the date inside them. `.modem-table`
now sets `width: auto`, so the table shrinks to its content and sits left with the
surplus as empty space rather than stretched columns; the per-column `min-width`
floors still hold, and the `@media(max-width:900px)` min-width keeps a narrow-screen
scroll. **Identifiers read as five weights.** A single serial mixed thin 400
monospace with an 800-weight, 1.08em, extra-letter-spaced promoted digit that jumped
off the monospace grid, plus leading zeros dimmed to a faint 0.45. Now one solid
weight for the body (500), a gentle one-step emphasis for the identifying digits
(700 at the **same** size and spacing, so they stay on the grid), and zeros dimmed
only lightly (0.55). Duplicate `.modem-id` / `.modem-id b` rules consolidated. CSS
only — no data, rules or field change.

### v2.72.0 — Operational State: what is out of the fleet, and since when
The roster could say where an aircraft was in the WiFi programme but not whether it
was flying, so AOG was being kept as free text in the Comments column. A new
**Operational State** column on the Fleet tab carries it properly: eight states (In
Service, AOG, A-Check, C-Check, Scheduled Maintenance, Storage / Parked, Painting,
Cabin Modification), each with the date it started, an optional reason and an optional
expected return.

In Service is stored as **nothing at all** — 42 of 44 aircraft are normal at any
moment, and the rules have no `in_service` value, so coming back writes `ops: null`.
History survives that: a period is archived into `opsLog` by the same PATCH that
clears `ops`, and the two nodes are disjoint — open in one, closed in the other — so
they cannot drift.

The Timeline gained an **Operational** kind and a pinned block above the day list
showing what is out right now, longest out first. Nothing is pinned by hand: `out:
true` on the state is the whole rule, so an aircraft pins and unpins itself. The block
ignores the kind filter deliberately — filtering to Media must not hide two aircraft
on the ground. A closed period yields two dated rows, going out and coming back, in
red and green so they never read alike once the kind pill is filtered away.

Two bugs found before release, neither visible on screen. Moving straight from AOG
into a C-Check carried the AOG's reason and expected return into the new period —
caught by intercepting the PATCH body rather than reading the table. And the eighth
column took the Fleet table from exactly fitting at 1280 to 15px over; `.fleet-compact`
trims the side padding to reclaim 80px, by class rather than id so the floating frozen
head matches.

### v2.71.0 — Sideways strips reachable with a mouse
Seven strips scroll horizontally and five hid their scrollbars, so on a laptop
whatever they hid was unreachable — the Modem table's right-hand columns, and the
Schedule and Sign in tabs once eleven tabs no longer fit. A vertical wheel now scrolls
a strip while the pointer is over it, handing the wheel back at either end so the page
never feels trapped, and anything with a fine pointer gets a thin scrollbar back.

### v2.70.0 — Software tab: renames, newest-first, and two new filters
`Installation Date` becomes **Middleware Install Date**, `Base` becomes **Install
Location** — labels only, the fields are unchanged. The table now opens **newest
install first** as a build order (not a descending column sort, which would float
undated aircraft to the top), and the header says `Newest first` in tiny text until a
column sort takes over. **Status filter removed** at the user's request — the fleet is
100% completed, so it filtered to everything or nothing; the column stays. **IPHO and
SES Migration filters added**, built from the values actually present. Cell padding
8px: the longer labels took the table 32px past its wrapper.

### v2.69.0 — OTA Patch Date on the Software tab
The middleware load is followed by a patch pushed over the air; that date and time is
now a column, `otaPatchUTC` on `/aircraft/{tail}`, with the same age pill the other
date columns carry. Stored as a full ISO stamp because the minute matters, displayed
and typed day-first like everything else. 40 records loaded — exactly `swFleet()`.
Rules first, then the page. The pill is stacked under the date rather than inline:
inline it pushed the table 33px past its wrapper and reintroduced a sideways scroll.

### v2.68.1 — Media widgets vanishing on load
`/mediaLoads` was not in the initial fetch, only the 25-second poll, so every monthly
card was missing for the first 25 seconds of each page load. It joins the initial fetch,
and the strip can no longer blank even with no log at all. Nothing was deleted; the
cycle FILTER drops undeclared months while their records, counts and widgets remain.

### v2.68.0 — Cycle filter fixed; Light Media and No Media become cycles
The cycle selector did nothing — `applyMediaFilters` only toggled visibility, and a view
change has to rebuild. Light Media and the DEV default now have their own filter entry,
counts and history. Widget footers gained the cycle window and a cumulative "N loaded"
pill under the bar, with the figure above tracking the live count.

### v2.67.0 — Media becomes a load history
New `/mediaLoads` node, one record per load, backfilled from the 40 current records.
Current media is derived from the newest record, so past loads and their Timeline
entries persist. Cycles gained release dates and derived windows, plus a derived
cycle-closed Timeline row and a past-cycle view on the Media page.

### v2.66.0 — Modem: one type scale, centred, Modem Output
The days pill leaves the Aircraft column, everything centres, six font sizes become
four, and a Modem Output column stores a bare number rendered as `8 dBm`. Also fixed the
frozen-head copy inheriting className but not id, which was clipping the sub-headers.

### v2.65.2 — Type beside the registration, toggles into the filter bar
`FILTER_BARS` gained an `extra` slot so a bar can carry its own controls and have them
survive a repaint.

### v2.65.1 — MODMAN save fix and value-sized columns
The save wrote correctly but was not mirrored locally, so it looked like it vanished;
a new MODMAN was also written with a nested path Firebase rejects. Column widths became
a min-width on the body cells.

### v2.65.0 — Compact Modem layout, 1195px to 977px
The table now fits a laptop with every column visible. Padding was the biggest cost,
not content. Dates read `dd-mmm-yy` and sit above their days pill rather than beside
it; the Type column became a pill under the registration, with its filter untouched.

### v2.64.0 — Retrofit only, and eye toggles per column group
The Modem page drops the linefit pair (scope is `swFleet()`), keeps only Type and the
search box as filters, and gains three independent 👁/🚫 toggles for the MODMAN, Taurus
and Hughes column groups. The search now matches MODMAN serials. Building this exposed
a latent bug in `syncFrozenHeads()`: it measured hidden columns as zero-width instead
of skipping them, which collapsed every column after a hidden run in the floating head.

### v2.63.0 — MODMAN section, Comments removed
A third column group for the MODMAN chassis — Installed, Kontron S/N, Eclipse S/N — in
Kontron's own blue and teal, placed first because the two modems sit inside it. It
reads and writes **`/units`**, where two MODMAN boxes were already on record, so both
appear without any data entry; `altSerial` finally has the use it was declared for. The
save became two PATCHes, one per node. Comments left both modem groups.

### v2.62.0 — Modem gains an MSP 5.2.2 install date column
A new first column between `#` and Aircraft, derived from `completionDate` rather than
stored — MSP shipped inside Middleware 2.1.0, so it is the same event and a copy could
only drift. The table now opens on it, newest first, replacing the activation-date
order; the activation pill stays on the Aircraft cell. Adding a column shifted every
`data-col` after `#`, so the checks now assert the sequence is contiguous and the
colspans still sum to the sub-row.

### v2.61.0 — Media accepts ME-SVA-UGO-DEV
A source ending in `DEV` is the default load: no monthly cycle, so it reads as **NO
MEDIA**, but its date is kept and shown because that is the day the default load was
activated. The save had to stop gating on `mediaCycle` — it was silently dropping any
record without one, reporting success and writing nothing.

### v2.60.0 — Media opens newest-first, and 0526 is Light Media
The Media table opens on the most recent load with the unloaded aircraft last — a build
order, since descending on the date column would float the no-load sentinel to the top.
Cycle `0526` is now **Light Media**, a status of its own ranked second last before No
Media in both the widget strip and the Month filter, because it is the baseline package
an aircraft carries before joining the monthly cycle. *Older Media* no longer sweeps
those aircraft up as months behind.

### v2.59.1 — Aircraft types carry no space
`A321-253NY XLR` becomes `A321-253NYXLR`, displaying as `A321XLR`. Only the XLR pair
broke the rule. The three hardcoded type strings moved with the data; every filter and
dropdown builds from the roster and followed on its own. `typeFamily()` matches on the
A32x prefix, so CWAP stays ×3 on the pair.

### v2.59.0 — Modem opens on activation date, newest first
AQB, activated yesterday, now opens the table. Activation has no column, so this is the
build order rather than a column sort — which retires the per-view default and means a
column sort applies only when the user clicks one. The footer names the order, and the
headers call a local `sortModemTable()` so that note stops claiming it the moment a
column sort takes over.

### v2.58.0 — Activation pill, IPHO pill, promoted unit number
The aircraft cell carries the Fleet tab's activation age pill on every row. IPHO reads
as a green/amber pill instead of a dot and a word. TID and Chassis ID promote the unit
number they share — `AERSVA000`**`64`**`HNSJ3` against TID **`64`** — bold and a shade
larger, leading zeros dimmed. MG ID and ESN stay plain so the promoted number is the
thing that stands out.

### v2.57.0 — SE4/SE2c dropped, dates named, group heads branded
SE4 and SE2c leave the Taurus group — they are fleet-wide settings the Overview already
states once, so a column was 42 identical cells. Both date headers now read
*Commissioned Date*. The two group heads take their maker's real brand colour, sampled
from the official logo files: Gilat indigo `#1B115D` for Taurus, Hughes blue `#005DAC`.
Colours only — the page carries no external assets and third-party marks are not ours
to embed.

### v2.56.0 — Grouped headers, no modem column, IPHO from iphoStatus
A row is an aircraft again, with each modem's columns under its own master head and its
own commissioning date. The Modem column is gone — the identifiers already say which
modem it is. IPHO reads the existing top-level `iphoStatus` rather than minting a
second home for it. Also taught `syncFrozenHeads()` to size a grouped head with a
`<colgroup>`, without which the floating copy sat 65px out of step with its data.

### v2.55.0 — Both modems per aircraft, and three views
Corrects the model: the MODMAN carries **two** modems and every aircraft has both,
each with its own commissioning date and identifiers. A row is now a modem rather than
an aircraft, and the View filter switches Taurus / Hughes / both — swapping which
columns exist, not just which rows show. Widgets follow the view; under *both* they
partition the aircraft instead of double-counting it.

### v2.54.0 — Satellite modem commissioning page
New 🛰️ **Modem** tab, restricted for now: one row per aircraft with its modem vendor,
that vendor's identifiers (Taurus MG ID/TID/SE4/SE2c, Hughes Chassis ID/ESN) and the
commissioning date. Stored under `/aircraft/{tail}/modem`, so it rides the existing
`/aircraft` stream rather than needing a seventh connection. One table rather than one
per vendor, because the vendor does not follow fit — ASBB is linefit-Taurus, ASC is
retrofit-Hughes — and a split would hide the uncommissioned aircraft the page exists to
surface. Also fixed `signOut()` never clearing `simEditMode`.

### v2.53.0 — Roaming and the comment move to the fitment
Editing either row of a card with two fitments changed both, because both fields were
stored on the unit. They are per-fitment now, so two periods of service stay
independent; a spare keeps them at unit level because it has no fitment, and assigning
one carries them forward. **No fallback from fitment to unit** — a fallback cannot say
"explicitly not set", which is the whole ask. 45 values were migrated onto their
fitments; unit-level copies were left in place rather than deleted.

### v2.52.1 — REMOVED goes dark amber, and every SIM badge takes its own colour
`REMOVED` and `SPARE` were the same grey, byte for byte, and neither matched its own
serial. Removed now takes the dark amber of its serial, its `ex-TAIL` and its closed
days pill — grey said *switched off* where the fact is *taken off* — and Spare takes
the blue its serial and widget already had, leaving grey to mean nothing set. All four
badges gained a border to match the `On-Wing` pill. Contrast checked to AA throughout.

### v2.52.0 — The SIM register lists fitments, not cards
A card that moved between airframes only ever showed its current posting, so ASK's
SIM history read two rows instead of three. A row is now a **fitment**, so
`899660 117003 092859` appears twice — ACTIVE on ASC and REMOVED `ex-ASK` — and the
tiers keep history below the cards in service. 54 rows, 53 cards.
Staging was rekeyed from unit id to `${unitId}:${fitmentId}`, without which an edit to
a history row would have written onto the current fitment; and setting an old fitment
back to Active is refused, since one card cannot be on wing twice. Widgets and the Type
filter still read `simCards()`, so every count stays a count of cards.

### v2.51.0 — Known issues gain a Root Cause, and can be edited
`issues/{id}` gained **`rootCause`** (rules first), rendered between Detail and
Resolution because that is the order the questions are asked in: what is it, what
happens, **why**, what do we do. Written for the SIM card's *SIM Missing / Failed*
issue, whose detail said "for unknown reason" while DevOps had already established
that a provider change or a PIN on the SIM blocks the card after repeated attempts.
Each issue card also gained **✏️ Edit** beside its 🗑, reusing the add modal — without
it a field added today would be unreachable on every issue logged before it, and the
only correction available was delete-and-retype, which throws away `loggedAt`.
Add still PUTs and stamps `loggedAt`; an edit PATCHes only what the form owns, and an
emptied box writes `null`.

### v2.50.0 — SIM serials coloured by state, and the page goes public
The serial now carries the card's state as colour — Active green, Fault red, Removed
dark amber, Spare blue — matching the badges and widgets, and its **last six digits**
are promoted, since those are the part that distinguishes one card from another on this
programme.

**4G SIM is public.** It was restricted only while it was being built. Editing still
needs sign-in.

### v2.49.0 — Centred columns, green service pill, four-mode date sort
The register's columns and headers are centred (Comments excepted), the days pill is
green while a card is Active and still counting, and Installation Date cycles four sort
modes instead of two.

Sorting became three tiers: only cards on an aircraft with a date take part, removed
and undated rows pin behind them oldest-first, and spares sit at the absolute end — so
a date-ordered list is never interrupted by rows that have no date to order by.

### v2.48.0 — Search box, and a roaming split widget
The filter bar gained a free-text box that matches SIM number or aircraft — raw or
grouped serial, tail or `ex-` tail, every word required so two terms narrow. It is part
of the shared component: a bar declares `search` and its rows carry `data-search`.

Widgets renamed to Active Cards / Faulty Cards / Spare Cards, and Removed gave up its
card to a Roaming Plan split showing Global against Local across the cards still
fitted.

### v2.47.0 — One-click filter pills on a wide screen
On a laptop the 4G SIM filters were all behind dropdowns even with room to spare.
Active, Spare, Global and Local are now pills in the bar itself above 980px — a measured
threshold, not a device size — and collapse back into the dropdowns below it. A pill
toggles the same Set its dropdown drives, so the two always agree.

### v2.46.0 — Assign a spare SIM to an aircraft from the table
A spare could be added but not put on an aircraft without going to the Serials tab. The
Aircraft cell is now a picker in Edit mode and a spare's installation date is typeable;
saving creates the fitment in the same shape Record Installed writes, and the row flips
Spare → Active. A date with no aircraft is refused with a message rather than dropped,
because there is no fitment for it to belong to.

### v2.45.0 — Day-first dates everywhere, and no native date pickers
Every date box was rendering American `mm/dd/yyyy`. The cause was `<input type="date">`,
whose format follows the browser's locale and cannot be overridden — so all 13 of them
became text inputs showing `dd-mm-yyyy`. Display is unchanged at `DD-Mon-YYYY`.

`fmtDate()` now parses day-first numeric input and returns null for anything that is
not a real date, `toDMY()` renders the input value, and `readDateField()` lets a
handler reject a typo without clearing the date that was already there. Verified across
Software, Fleet, 4G SIM, Schedule and Serials.

### v2.44.0 — SIM register: closed spans, On-Wing, FAULT
The installation pill now changes meaning when a card comes off: install→removal as a
closed span in amber, rather than counting up from an install date that no longer
matters. A fitted card with no removal date says **On-Wing** instead of showing a dash.

New **Fault** status for a card that is fitted but not working — still `on_wing`, with
a `condition` flag beside it, so it is visibly a job without pretending to have been
removed. It gets the alert-red widget and Removed steps back to grey.

The table opens Active → Fault → Spare → Removed, oldest install first within each, and
serials render grouped in sixes so they can be read against a physical card.

### v2.43.0 — SIM register: column order, days pill, Add SIM status
Removal Date moved beside Status so the two read together, Roaming moved next to the
card number, and the Fit column and filter are gone — every aircraft here is retrofit,
so it said nothing. Installation Date gained the same days-since pill the Fleet and
Media date columns carry; the removal date deliberately does not.

Status is back to the two states a fitted card moves between, Active and Removed —
Retired was dropped. Add SIM now sets status: a Spare with no fitment, or Active with
an aircraft and installation date, written in the same shape Record Installed uses.

### v2.42.0 — SIM register: removal dates, Retired, and editable status
Installation dates cleared — they were all the bulk-entry timestamp rather than real
fit dates — and a **Removal Date** column added beside them. Both dates are editable in
Edit mode, as is Status.

New **Retired** status for an unsubscribed card. It is the only one of the four that is
stored (`lifecycle` on the unit) because no fitment history can express it, and it
overrides the derived value. The widgets moved to the shared `.media-widget` markup so
the SIM, Fleet and Media strips match, and now read Active Cards / Spares in Hand /
Removed / Retired — four, so they sum to the register.

### v2.41.0 — 4G SIM register, and Schedule goes private
New **4G SIM** tab: one row per SIM card with its aircraft, fit, status, roaming plan
and comments, three widgets (Installed / Unused / Removed), the shared filter bar, the
frozen head and Add SIM. It reads `/units` — the 47 cards already in the register
appeared with nothing to import — and derives status from fitments, so a removed card
reads `ex-ASV` rather than claiming an aircraft it is no longer on.

Roaming moved onto the card (`/units/{id}/roaming`), because a spare with no aircraft
still has a plan. Rules deployed ahead of the page, as a new field requires.

Tab order is now Overview, Software, Media, Fleet, then the signed-in tabs. **Schedule
joined them** — it is work planning and not for public view. 4G SIM is restricted too
while it is being settled.

### v2.40.0 — Overview filters and calendar stay put
The kind filter, the sort and the calendar strip now pin under the tab strip and the
timeline scrolls behind them, so a date can be picked from anywhere in the list rather
than only from the top. Most useful on a phone, where reaching the calendar meant
scrolling all the way back up. The strip gained an opaque background — rows were
showing through it — and a soft shadow so a row passing underneath reads as passing
rather than being clipped. It stays fully interactive while pinned.

### v2.39.0 — Activation is a Timeline milestone
Putting an aircraft into service is the milestone the whole programme works towards and
it was not on the Overview at all. It is now a fourth Timeline kind with its own
Activation filter pill, and its rows stand out — green accent, tinted wash, ✈ mark —
rather than reading as one more line of work.

Derived from `activatedDate`, not stored: all 42 activations back to October 2024
appeared at once with nothing written and nothing to backfill, and a corrected date
corrects the Timeline with it.

### v2.38.1 — Frozen head on a phone too
v2.38.0 froze the head only where the table fits, which left a phone — the case that
needs it most — with a scrolling head. A table that must scroll sideways now gets a
floating copy of its head held at the pin line and slid in step with the columns
beneath it. Verified aligned to within 0.8px at every horizontal scroll position, and
the copy sorts the real table because it *is* the real head, cloned.

### v2.38.0 — The filter bar and table head stay put
Scrolling a long table lost the column headers. The filter bar now pins under the tab
strip and the table head pins under the filter bar, so the headers are readable at the
last row as easily as the first. Three heights are measured and published rather than
assumed, because each layer's offset is the sum of the ones above it.

The head can only pin while no ancestor is a scroll container, and the table wrapper is
one whenever `overflow-x: auto` applies. `syncTableFreeze()` measures each table and
drops the overflow only where the table actually fits — so a wide table on a phone
keeps its horizontal scroll and an ordinary head instead of getting a broken one.

### v2.37.0 — Activities can be corrected, not just deleted
An activity was write-once: the only way to fix a typo was to delete it and retype the
whole record. Every card now has ✏️ Edit beside 🗑 Delete, reusing the Add modal so
there is one form rather than two.

The care is in what an edit does *not* touch. Only the seven detail fields the form
owns are replaced; `recordType`, the serials, the part number and the shop's verdict
are copied forward, so a correction cannot drop a shop finding or promote a baseline
serial record onto the Timeline. `loggedAt` keeps its original value, and `/units` is
never written — serials are corrected on the Serials tab, and the disabled inputs say
so.

### v2.36.0 — Full bleed on a phone
The rounded card and its green surround cost 100px of a 375px screen — 27%, leaving
275px of usable width. Below 768px the frame is gone: no body padding, square corners,
no shadow, and `.content` padding down from 30px to 12px. Usable width 275px → 351px
(+28%), plus 20px back at the top. Desktop is untouched. Dead `.filter-groups` and
`.filter-group-block` rules, orphaned since v2.32.0, were removed at the same time —
`.filter-group-label` stays, it still labels the widget strips.

### v2.35.1 — Filter menus were unusable when pinch-zoomed
Tapping a filter button on a zoomed-in phone flashed the backdrop and showed no menu.
`position: fixed` resolves against the layout viewport, which pinch-zoom does not
change, so the bottom sheet was rendering at the bottom of the full page — outside the
visible area — and the next tap hit the backdrop and closed it. Popovers are now placed
in `visualViewport` coordinates, with the sheet's min-width and max-height overridden
so it can fit a small visible area. Separately, `window.resize` no longer closes an
open menu (it repositions), which also fixes it closing when a mobile browser shows or
hides its URL bar.

### v2.35.0 — Timeline controls: one field, four width steps
The Overview's kind filter and sort direction now share a single field instead of
occupying two stacked rows, and the sort buttons shed text in steps as the row
narrows — `Oldest First` → `Oldest` → `Old` → an arrow in a circle — with the pills
giving way to a dropdown at the last step. On a phone the block went from 108px to
90px, and the two oversized sort buttons that dominated the view are now a pair of
30px circles.

The shared filter component gained `single: true` (radio semantics, a pick replaces
rather than adds) so the Timeline's exclusive four-way choice could reuse it, and a
one-filter bar now names that filter on its collapsed trigger rather than saying
"Filters".

### v2.34.0 — Media table opens on Loading Date
Date UTC renamed **Loading Date**, moved from sixth to second, default sort oldest
first, with the same age pill as the Software and Fleet tables — all three date columns
now read identically. Presentation only; `media.loadedDateUTC` is untouched. Two things
differ under the hood because this field is a full timestamp: the value is sliced to
its date part before `activationAge()` sees it, and the undated sort sentinel is 14
nines rather than 8. See the Media tab notes above.

### v2.33.0 — Software table opens on Installation Date
The Date column was renamed **Installation Date**, moved from eighth to second, and
became the default sort, oldest first, with the same `activationAge()` pill the Fleet
tab's Activation Date carries. Presentation only: the stored field is still
`completionDate` and nothing about the completion maths changed. `SW_DEFAULT_SORT` is
re-applied on every rebuild, the way the Fleet table does it, so a live update cannot
hand the rows back in registration order under an unchanged arrow.

### v2.32.0 — Filters: one declared component, one row, multi-select
The per-axis pill rows are gone. Every filter is now an entry in `FILTER_BARS`,
rendered as a multi-select dropdown in a single bar that also carries the page's Edit
and Reset buttons, directly above the table. On a phone the dropdowns collapse behind
one Filters button with a count, so the bar is one row at every width: the Software
tab went from 248px (31% of the screen, ~4 data rows visible) to 46px (6%, 12 rows).

Selection is a Set per filter with empty meaning All, which is where multi-select comes
from. 11 setter functions, 5 pill builders and 10 state variables were deleted; the four
`apply*Filters()` are three lines each. Fleet's SSID filter, previously namespaced into
the Status row as `ssid:*`, became its own axis and can now be combined with Status.

Serials and Schedule keep their native selects for now — see the section above.

### v2.31.0 — CWAP quantities: a family rule, and linefit carries them too
Every A320-family narrow body carries three CWAPs and the A330 five, whichever way the
WiFi got on board. `qtyByType`'s two exact subtypes became `qtyByFamily` behind a new
`typeFamily()`, fixing the 14 A321s and A321neos that had been silently falling back to
1, and `lf_cwap` was added so the linefit XLR pair get three as well. CWAP position rows
went 41 → 129 on retrofit and 0 → 6 on linefit. No data migration: no CWAP serial had
been recorded yet, so no position label changed under anyone.

### v2.30.3 — Equal widths in the Software row
All three cards fixed at 320px. The station cards were sizing to their registration
lists and running to their 460px cap. The lists clamp to three lines with the
click-to-expand `statList()` already wires up, so a long one cannot set the row's
height.

### v2.30.2 — Registration lists sized
The tail lists in the Software row had no size of their own — `.stat-list` is styled
only inside `.simple-stat-card` — so they inherited the 16px body default and read
larger than the figures above them. Now 12px, level with the rest of the card.

### v2.30.1 — Middleware card wording
Pill drops the percentage. The figures read Completed and Pending, and the two version
numbers moved under the bar, each in its own share's colour.

### v2.30.0 — Software tab: one widget row
Completion by Aircraft Type removed. Middleware's per-version cards became a single
split card, now sharing one row with Jeddah and Riyadh at equal height. The station
ICAO/IATA code became a small pill instead of running on at the label's size.

### v2.29.0 — Install Site
The Fleet tab's Location column and the Activity profile's "Retrofit Location" both
became **Install Site** — one name for one field, and one that covers the linefit pair.

### v2.28.0 — Flags on Location, and outstation stands out
Each location carries its country flag and the five flown-away aircraft render bold
amber. Jeddah and Airbus stay plain — both are where the work belongs, so emphasising
them would have made the linefit pair look like exceptions.

### v2.27.0 — Location column, and the retrofit grounding window
The Fleet tab shows where each aircraft was modified, reusing the existing
`retrofitLocation` rather than adding a field. New `retrofitStart`/`retrofitEnd` store
the grounding window per aircraft; they have no column and appear in the Location
tooltip. Seeded Jeddah for 37, five outstation with dates, linefit left blank.

### v2.26.0 — In Retrofit and Inactive in the columns, not just the filters
The Fit column now shows a third value, `IN RETROFIT`, and the Status column collapses
to `ACTIVE` / `INACTIVE`. Both are derived at render time; `fit` and `fleetStatus` are
untouched in the database and in edit mode. The Fit filter matches the displayed value,
so the three fits sum to 44.

### v2.25.0 — In Retrofit on the FIT row, Inactive on the Status row
FIT gained an In Retrofit button and Status swapped In Retrofit for Inactive. Both are
filter-level only: `fit` stays `retrofit`/`linefit` in the data and `Inactive` is
derived, so no migration and no rules change. See the note above for why "In Retrofit"
was kept out of the `fit` field itself.

### v2.24.0 — Activation age pill, SSID filters, hidden goes red
Each activation date carries a quiet `1y 326d` pill. The Status filter row is now
All / Active / In Retrofit / Hidden / Public, mixing fleet status and SSID visibility
in one row. Hidden switched from violet to the Maintenance red wherever it appears.

### v2.23.0 — Fleet tab: activation-first ordering and a new widget row
Activation Date moved to the second column and is the default sort, oldest first. No
status filter is preselected any more. The widget row was replaced with Active Fleet,
In Retrofit and a split SSID Visibility bar (38 public / 3 hidden of the 41 active).
Fixed alongside it: a table rebuild silently dropped whatever sort was applied.

### v2.22.0 — SaudiaWiFi column on the Fleet tab
`wifiVisibility` set across the whole roster — public everywhere except AQA, AQJ and
AS51 — and surfaced as a **SaudiaWiFi** column on the Fleet tab, editable with the two
options. It saves to `/aircraft` alongside `activatedDate`, not to the roster record.

### v2.21.1 — The `#` column counts visible rows
It used to keep the row's index in the unfiltered table, so a filtered Software list
read 11, 24, 25, 33. It now reads 1, 2, 3, 4 — and renumbers on sort as well as on
filter, across all four numbered tables.

### v2.21.0 — UGO and TILES columns; September greyed until it lands
The Media table gained UGO and TILES version columns, seeded to 6.3.1 and 2.0 across
the 39 aircraft it covers, editable per aircraft, with *Not installed* for an absent
value. July's size pill was removed (no published figure), and the announced-but-not-
loaded September cycle is now grey and recessed rather than violet, so it cannot be
mistaken for progress.

### v2.20.0 — Media load sizes, and announcing next month's cycle
Each media cycle widget carries its load size as a pill (July and August 791 GB,
September 884 GB), and September now appears at 0/39 ahead of deployment. Both come
from one map, `MEDIA_CYCLE_SIZES`. The declared cycle is styled `upcoming` rather than
`older` and does not touch `latestMediaCycle()`, so August stays the fleet's current
media until September is actually loaded.

### v2.19.1 — Saving emptied the page (put vs patch)
Every Save blanked the dashboard until a manual reload. The live-stream handler treated
`patch` like `put`, so the root patch that a multi-path save echoes back replaced the
whole aircraft collection with the two changed fields. Fixed by implementing the two
events properly, with a self-healing re-read as a backstop. No auto-refresh was added —
with the protocol handled correctly the stream already delivers the new values.

### v2.19.0 — Header title fits its space instead of guessing
"CONNECTIVITY FLEET STATUS" wrapped to two lines on a phone. The title and subtitle
are now measured against the room they actually have and scaled to one line each, at
every width. Below 372px the titles take a row of their own — which needed them moved
out of `.header-brand` — because the logo, the clock and the title cannot share a row
that narrow without clipping.

### v2.18.0 — Widget typography and colour system
"SBC Configuration A.13" became "SBC A.13". The category and the item were the same
size and weight and read as one block; the category is now small, spaced and neutral,
and the item is larger, sentence case and tinted to the card. Pills and progress tracks
take the card's hue instead of a flat palette. Counts and percentages use tabular
figures so the four cards share a rhythm, and the denominator steps back.

### v2.17.1 — Widget pills completed, and the dead space removed
Media gained a `Retrofit` pill and Maintenance a `Fleet Wide` one, so all four cards
carry their scope. The forced card height went: it was padding the cards out well past
what the content needs and opening a visible gap in the middle, worst on a zoomed-out
phone. Height now follows content (`min-height: 166px`), and the column breakpoints
moved to 960px and 440px so a phone at 85% zoom gets a compact 2×2 instead of four
tall cards — the widget strip at ~460px went from 622px tall to 275px.

### v2.17.0 — Global widgets: four KPI cards, responsive by card width
The 2×2 grid of wide panels became four near-square cards in a row, with a three-level
hierarchy (programme → category → item) above the figures. 4 / 2 / 1 columns at 1080px
and 620px, chosen from the card width the content actually needs rather than device
sizes. Card heights, figure baselines and bar positions stay aligned across all four
cards even when a label wraps. Markup restructured only — all 19 metric element ids
are unchanged, so `updateMetrics()` was not touched.

### v2.16.0 — Authentication leaves the pages entirely
The per-page `Sign out` button on Software and all seven `signed-in-as` email labels
are gone. The tab bar's button is the only auth **control**; a new status bar chip is
the only identity **readout**, and it shows on every tab. `updateAuthUI()` no longer
touches any page-level auth element, and each `update*EditUI()` now does exactly one
job — its page's Edit button. `.table-actions-row` is `justify-content: flex-end`, so
removing the spans (which carried `margin-right: auto`) left the button alignment
unchanged.

### v2.15.0 — One edit-button implementation, one sign-in control
Every page's Edit button now renders through `applyEditButton()` with three states —
`🔒 Edit` grey when signed out, `🔓 Edit` green when signed in, `💾 Save` while
editing — and signing in no longer makes anything editable on its own. The six
per-page `promptSignIn()` calls are gone: the tab bar's button is the only way in, and
a locked button calls `requireSignIn()` to point at it.

The **Serials** tab gained an Edit Dates toggle; its date fields used to go live the
moment you signed in, which was the one place that broke the rule. `signOut()` now
clears every page's Edit Mode.

### v2.14.1 — Saves could hang: stream budget, and write timeouts
**A save could sit on "Saving..." forever and never write.** Every `EventSource` is
a long-lived connection and a browser allows only ~6 per origin over HTTP/1.1. The
page had grown to **six** streams (aircraft, fleet, schedule, hardware, units,
activities — the sixth added with `/units` in v2.13.0), spending the whole budget on
listening, so a save — an ordinary `fetch()` to the same origin — could queue behind
them and never be sent. Nothing was rejected, so nothing was reported.

`/hardware`, `/units` and `/activities` now share **one poll**
(`startLowTrafficPoll`, 25s) instead of a stream each: three persistent connections
instead of six. They are low-traffic and edited one person at a time, so the
trade is worth it; `/aircraft`, `/fleet` and `/schedule` still stream.

**Every write now goes through `fetchWithTimeout()`** (20s, 22 call sites — all the
authenticated ones). A stall becomes a real error instead of an endless "Saving...",
and Edit Mode keeps the staged changes so Save can simply be pressed again.

⚠️ **Adding another `EventSource` puts this straight back.** If a node needs live
sync, take one out or fold it into the poll.

### v2.14.0 — Restricted tabs, Maintenance renamed to Activity
Activity, Hardware and Serials are hidden from anonymous visitors and appear on
sign-in. UI only — the data stays world-readable, see the note under *Tabs*. The
Maintenance tab is now **Activity**; the tab id, `renderMaintenancePage()`, the
`maintenance` flag field and the global Maintenance widget all keep their names,
because they are about maintenance *state*, which is still the right word.

### v2.13.0 — The unit register: `/units`, removals, and the Serials tab
**New node `/units/{unitId}`** — one physical box with a serial, per-unit attributes
and a list of fitments. It is now the single source for serials; `hardwareFitment()`,
`aircraftFitment()` and `hardwareRemovals()` all read it, and the three serials that
were in `/activities` were migrated by `scripts/migrate-serials-to-units.sh`
(alias-resolving the one legacy free-text record on the way).

**Record Removed Serials** — bulk entry for units that came off and were never
logged. Any number per aircraft and unit, with a paste box for one-per-line lists.
**Dates and reasons are optional**: `state: 'removed'` is what marks a unit as off,
so the backlog goes in by serial now and the dates are filled in later.

**Serials tab** — one row per fitment, filters, in-place date completion, days on
wing, change counts, CSV export.

**Record Installed Serials now writes `/units`** instead of baseline activities, and
its installed date became optional. **Add New Activity** no longer stores serials on
the activity — `unitWritesForActivity()` sends them to the register and links back by
`activityId`. `lruChangesFor()` and `activityMatchesLru()` were deleted with the
activity-derived model they served.

### v2.12.0 — Bulk baseline serial entry, Installed Equipment
**Record Installed Serials** on the Hardware tab: a grid for entering what is
already fitted, By Aircraft or By Equipment, sharing one draft. Entries are
written as ordinary first-fit `hardware_rr` activities in a single multi-path
PATCH, so no second home for serials was created. Additive only — a fitted
serial is read-only and duplicates block the save.

**Installed Equipment** on the Maintenance tab shows each aircraft's LRUs and
their current serials via the new `aircraftFitment()`. `details.recordType:
'baseline'` keeps these records off the Timeline and folded out of the activity
history. Rules deployed ahead of the page, as a new field requires.

### v2.11.0 — Timeline rows, equipment list, fleet scope
**Timeline rows carry no repeated words.** The kind pill is hidden under a kind
filter (it only restated the filter), and the grey subtitle is now the most
specific fact rather than the category — the part for a hardware job, software +
version for a load. `dedupeSubtitle()` drops it when the title already says it.
The Add Activity title placeholder was the root cause and now prompts for the
symptom, not the part.

**Equipment list** gained Waveguide Adapter and Coax Cable J12, both retrofit,
placed in RF-chain order.

### Scope split — Active only, retrofit and linefit apart
Software and Media now count 39 (Active retrofit), the SBC widget 2 (Active
linefit), Maintenance 41 (Active). In Retrofit aircraft appear on the Fleet page
and nowhere else, Timeline included.

### Fleet restructure — 44 aircraft, installation statuses, activation date
`fleetStatus` widened to the six canonical programme statuses. AQB reclassified to
In Retrofit; ASD and ASO added. Fleet page gained an Activation Date column
(reading the existing `activatedDate`) and status filters, opening on Active.

### Rules fix (no client change) — Software tab could not save
`swVersion`'s validate regex was over-escaped: the engine received `\\.` (escaped
backslash + any char) instead of `\.`, so **no valid version string could match** and
every Software save was rejected. Because the batch is one atomic multi-path PATCH,
a version change took the whole save down with it. Proved with an A/B test node
against the live engine — old pattern `401`, corrected pattern `200` — before
touching the real rules. `wo_flags` had the same defect (permissive, so unnoticed)
and was fixed with it.

### Backups, restore and portability
`scripts/backup.sh`, `scripts/restore.sh`, a daily GitHub Actions workflow, and
`DISASTER-RECOVERY.md`.

### v2.10.0 — Hardware part picker, CWAP, per-position fitment
Part Replaced became a dropdown fed by `HARDWARE_LRUS`, filtered to the aircraft's
fit. Records store `details.lruId`, so the link is exact instead of typo-prone.
Part Number left the activity form and the fitment table — it belongs to the unit.
CWAP introduced **quantity per aircraft type**, so any multi-unit LRU is now tracked
per position.

### v2.9.1 — Calendar strip geometry and month grouping
Fixed the white sliver under month tiles (`.cal-tile` is a flex column with the
count band pushed to the bottom; the strip stretches tiles to the tallest). Every
month gets a tile, current month open by default, past months folded. Year band
grey → blue.

### v2.9.0 — Unit lifecycle, removal history, shop reports, SIM roaming
Fitment reads current state from the latest change, distinguishing first fit /
swap / removed-and-not-refitted. Removed Units became the shop queue, with
findings fillable long after the removal. `simRoaming` added to `/aircraft`.

### v2.8.0 — Hardware tab
LRU catalogue in code, `/hardware/{lruId}` for what belongs to the unit, fitment
derived from `/activities`. Retrofit and linefit kept as separate entries.

### v2.7.x — Sticky header and tab strip
Header pinned (`.container` had to lose `overflow: hidden`), tab strip pinned under
it at `var(--header-h)`, published by a `ResizeObserver`.

### v2.7.0 — Timeline folding, filters, location codes
Month tiles for past months, a week of day cards behind Show more, JED/RUH station
codes, filter order Software/Hardware/Media. The Maintenance **filter pill** was
removed; the nav tab was removed by mistake in the same commit and restored in
`009bb94`.

### v2.6.x — Header clock
JED+UTC clocks, then reduced to a single calendar-style tile (weekday / day / month
/ `HH:MM Z`), brand left-aligned, subtitle centred on the title.

### v2.5.0 — Fleet-wide Timeline, two-panel Maintenance
Timeline became every connectivity activity derived from Software, Media and
`/activities`. Maintenance lost its table for a list/detail layout and gained Add
New Activity.

### v2.4.1 — System status bar
The old three-line footer became a live capsule strip with a system information
panel and a real visit counter on `/visits`.

### Earlier — Maintenance tab foundation
Maintenance tab, the `maintenance` flag feeding the global card, retrofit location,
WiFi visibility, activation date, and "Serviceable" replacing "Clear".

---
