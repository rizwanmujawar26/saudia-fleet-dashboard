# Saudia Connectivity Fleet Status — Project Handoff (v2.68.1, 2026-08-27)

**To resume work in a new chat, type one word: `RESUME`.** That triggers the protocol
under *"RESUME"* below — read this document and `DISASTER-RECOVERY.md`, run
`./scripts/resume.sh`, and report where things stand. Nothing needs pasting.

## Where things stand (read this first)

**Latest — v2.237.0 (2026-10-30).** Fleet table: Commercial first (newest activation), every other status last.

- Activation Date key `actSortKey` in `populateFleetTable` — details in *Fleet status — one field, not two*.
  Reverses v2.223's pre-service-on-top.
- Data only (2026-11-01): 8 Nov-2026 (`1126`) loads written to `/mediaLoads` (AS63 AS56 ASP AS53 ASF ASAD AQJ
  ASAH); 6 others in the same batch were already logged — check `/mediaLoads` for an existing `aircraft`+`cycle`
  before writing a pasted list. Bulk entry was via `firebase-tools database:update` with a backup first.

**Earlier — v2.236.0 (2026-10-30).** Design system v3 — one look on every page.

- One class-scoped block, **"Design system v3"**, at the END of the main `<style>` (tokens `--ds-*`). Software,
  Media and Fleet moved off the dark-green table head and solid pills onto the Hardware/Home look. Details in
  *Conventions → The house style*. Fleet re-measured: 1172px natural in a 1178px wrapper at 1280.
- Media Loading Date is day-first (was ISO); header title fitter now steps down until it truly fits at 375px.
- Before this: v2.231–v2.235 Hardware AIRCRAFT header milestone timeline (own section).

**Earlier — v2.229.0–v2.229.3 (2026-10-29).** Refit repaired equipment; MODMAN R&R → `/modmans`.

- **Removal date sets status (v2.229.3).** A removal date typed on Hardware › MODMAN now also stores
  `status: removed` (AS79 m055 had sat `active`, hidden from the Shop queue so no reason could be entered); queue +
  Replaced-by also read `removalDate`. Unit History's "Removed for" is editable for editors. AS79 swap
  (486862002 off, 484230001 on, 29-Oct) logged as activity `amvtp7isl0qi2n` with the user's reason.
  ⚠️ Register edits (date / ↻ Refit) create no Maintenance entry — steer swaps through Maintenance R&R.

- **Refit (v2.229.0).** Removed + shop Repaired/NFF = blue **SERVICEABLE**; Hardware Edit mode shows
  **↻ Refit on [tail] [date]** on MODMAN and every `/units` LRU. MODMAN refit = a NEW `/modmans` record (IDs copied,
  commissioning To-Do); the old one reads "↻ refitted TAIL". Count boxes with `modmanBoxRows()`. User already
  refitted 484569006 → ASAE and 484230001 → AS79 live.
- **Stray `/units` MODMANs removed (v2.229.1).** The AS76 21-Sep R&R had minted two; m003 got their reason +
  `status: removed` (raw `active` hid it from the Shop queue). Backup `2026-10-29-before-units-modman-strays`.
- **Maintenance MODMAN R&R writes `/modmans` (v2.229.2)** via `modmanSwapPlan()` — new activities only.
  ⚠️ OPEN: editing a logged MODMAN swap does not re-write the register (no activity↔record link stored; adding
  one needs a `/modmans` rule). Not yet exercised with a real save — the first real MODMAN R&R is the live test.

**Earlier — v2.223.1–v2.226.0 (2026-10-06 → 10-07).** Widget notes, flight theming, flight form, HBC+ software.

- **Fleet Composition notes are ONE line (v2.223.1/2).** IFC Fleet lists RETROFIT tails only (`fitOf`), with
  past-tense words on the widget only ("Powered OFF"; stored values stay "Power OFF"). IFC System says
  "Latest HBC+ <tail> Delivered <date>" + NEW (≤ 30 d). Notes 11px — the IFC Fleet note exactly fills 275px at
  1280, so it will ellipsis if it grows.
- **AVR delivery flight (v2.224–2.225.2).** Dark Live-Activity band (navy→teal, green→sky arc, glowing plane);
  no callsign, no status pills (user); labelled yellow **Flight playback** pill (`.dlv-fr24.dlv-pb`). The First
  Connected Flight row ends in the bare yellow FR24 mark (`.dlv-fr24`) instead of its status pill.
- **Flight form redesign (v2.225).** See *`/flights/{id}`*. ⚠️ A new class collided with an existing one of the
  same name (`.flt-route` = timeline pill) and drew a ghost shape — grep `git show HEAD:index.html` for every new
  class name.
- **HBC+ software reads activities (v2.226).** `hbcSoftwareOf(tail, a)` = the newer of the `/aircraft`
  FLS6/SBC/Local fields and the latest `software_update` activity whose Software name matches (`HBC_SW`
  regexes; same date → `/aircraft` wins). `hbcSbcDone(a)` feeds the Home SBC widget and the profile cell.
- **Open (user):** ASBC FLS6 not yet entered (no activity) — user told how; ASBB has only `beamcfgStatus`
  (its "ISP VM Reload" entry has FLS6 as the *version*, so it is not matched).

**Latest — v2.213.0–v2.223.0 (2026-10-06).** Phased connectivity status, faster Activity entry, AVR modems + flights.

- **⚠️ Phased status (v2.222/2.223) — the big one.** `fleetStatus` is now a journey: retrofit Power OFF →
  Power ON → Software Loading → Commissioned → Commercial; linefit Delivered → Commissioned → Commercial.
  Commercial = old Active; Commissioned = Activation date (auto, forward only). Gates `isCommercial` (counts)
  / `isSystemOn` (editing pages; `activeFleet()` renamed `systemOnFleet()`) / `isRetrofitPhase` /
  `isPreService`. Data migrated (backup `2026-10-06-pre-status-phases`): 48 → Commercial, AS73 Commissioned,
  AQK/ASP/ASU Power OFF, ASBC Delivered. See *Fleet status*.
- **Add Activity (v2.213/2.214).** Active + In Retrofit tails (`hwAircraftFleet`), type-to-find picker over the
  hidden select, Yesterday/Today + Jeddah/Riyadh chips, software name+version chips (most recently logged),
  Title optional (readers fall back to the category label).
- **AVR report (v2.215–2.219).** OTA rows show the UTC time (small, before the right-aligned date); new
  **Modems** strip (Taurus/Hughes Commissioned·Pending from the MODEM register, 4G SIM Active·Faulty, "N of 3
  active"); dark **First Connected Flight** bar (Live Activity palette) when the tail has a `connected` flight —
  sits beside a linefit's delivery strip too.
- **Flights (v2.218/2.219).** New kind `connected` 📶 First Connected Flight; From pre-fills from the install
  site (`FLT_AIRPORTS`: Qatar→DOH, Jordan→AMM, Hamburg→HAM…) else Jeddah; JED·RUH·DXB chips.
- **Media (v2.217).** Light Media accepts the portal string `(ME-SVA-UGO-0526-LIGHTCONTENT)`, stored plain.
- **Fleet Composition (v2.220/2.221).** ⚠️ Black borders were the shared `.media-widget {border:1px solid}`
  resetting tints — cards now styled under `#fleetWidgets`. New **IFC System** card (Eclipse | HBC+), note =
  HBC+ tails by induction with a NEW pill (≤30 d); collapses to the newest once > 4.
- **Open (user):** Power ON *date* field (deferred "later"); auto-flip to Commercial on Mod end (offered, no
  answer); Fleet table ~33px over its wrapper at 1280 (pre-existing 14px + COMMISSIONED badge).

**Before that — v2.206.3–v2.212.1 (2026-10-04 → 10-06).** Special flights, live delivery tracking, MLR charts.

- **Special flights — new node `/flights` (v2.210).** Rules + backup/restore/verify lists; seeded with the four
  HBC+ deliveries (ASBA SV9010, ASBB SV9016, ASBE SV9020, ASBC SV9022). ＋ Add → ✈️ **Add Flight** form
  (UTC dep + arrival → `durMin`; SV#### → SVA#### callsign; FR24 link → `fr24Id`). **Flight** is its own
  Timeline/Activity kind (was Operational). See *`/flights/{id}`* and *Timeline*.
- **Delivery-flight lifecycle (v2.207/2.209).** `flightPhaseOf` → scheduled / enroute / landed from date +
  dep + durMin vs the clock; Fleet Operations shows DELIVERY SCHEDULED → DELIVERY IN FLIGHT (CSS-glided plane,
  negative animation-delay = elapsed) → IN SERVICE; `scheduleDeliveryTick()` re-renders at each boundary.
  `deliveryFlightOf(tail)` prefers `/flights`, falls back to `/fleetSpecs/{tail}/deliveryFlight` (kept).
- **Live Activity bar (v2.210)** under the Watchlist, only while a flight is airborne — see *Timeline*.
- **Flight card (v2.211/2.212).** Fleet Delivery date (dotted + ✈) and Timeline flight rows (✈ chip, route
  pill, right-aligned 🎫 Flight card button) open one flight-tracker card (`dlvCardHTML(tail, flightId)`,
  `.flt-trigger` / `.deliv-flt`); hover on desktop, click/Enter anywhere; Escape/outside/scroll closes.
- **MLR (v2.208.x).** Roll-out curve shows the two previous cycles muted (`mlrPrevs`); daily bars carry
  counts; Week-by-week always ≥ 4 dated weeks (future greyed, "now" tag); Loading timeline is one segment
  per day to the **expected close** (`mlrExpect` = last two closed cycles' average window), TODAY + 50/90/
  Expected-90 markers laid out as a collision-free staircase; facts are forecasts (pace, 90% by day N,
  previous cycle at the same day). Journey step 1 renamed **Media uploaded** (🌐; field still `contentDelivered`).
- **Media Download menu (v2.206.3)** — uniform rows: status icon · month / Completed|In progress · ref.
- **Data this session:** Oct-2026 media loads (12 added), ASBC delivered 05-Oct (SV9022 ATD 14:38Z, 393 min,
  landed 21:11Z). ⚠️ ASBA/ASBB/ASBE `dep` = FR24 first track point (on ground); ASBC uses ATD — prefer ATD
  + landed/actual flight time for new deliveries.
- **Open (user):** whether to drop the superseded `/fleetSpecs/{tail}/deliveryFlight` copies; MLR section
  heading "content to cabin" / "Content to last aircraft" still say *content* (user asked only for step 1).

**Before that — v2.206.1–v2.206.2 (2026-09-29).** Media: no Timeline "late" remark; MLR roll-out /
last aircraft measured inside the cycle window, post-close loads named (see *Media module specifics*);
Light Media Timeline title de-duplicated.

**Before that — v2.199.0–v2.201.0 (2026-09-25 → 09-27).** Unit lifecycle, AVR swap tags, HBC+ software.

- **Unit lifecycle (v2.199).** A serial is one box for life: a repaired/NFF box fitted again gains a
  fitment on its existing `/units` record (history carried), never a "duplicate". `serialReuse()` gates
  every install path; rename-to-existing offers a merge; Unit History modal + ↻ chip on Hardware tables.
  See *`/units/{unitId}`*. ⚠️ Any new path that creates a fitment must call `serialReuse`, not a raw
  serial-exists check. ASL's "483220010 EX" workaround merged into 483220010 / ECL 050.
- **AVR swap tags (v2.200).** Equipment fitted/removed inside the report's `dateStart → dateEnd` gets
  green INSTALLED / red REMOVED tags + row tint; fresh removals show **Reason for removal** (older ones
  Shop finding). Derived from report dates — applies to every AVR.
- **HBC+ software (v2.201).** New `/aircraft` fields FLS6 / SBC config / Local config (+ dates), set from
  the AVR form's HBC+ block (or Fleet ✎). HBC+ reports show one wide Software & Connectivity card; no
  OTA/Media/UGO/SIM; the "SBC config Pending" chip is gone. See *`/aircraft/{tail}`*.
- **Open (user):** ASBE's FLS6/SBC/Local versions not yet entered (still reads Pending). ASL's newest
  media load (25-Sep, `ME-SVA-UGO-DEV`, no cycle) makes its Media Cycle read "—" — confirm intended.
- `.claude/launch.json` has `dashboard-alt` on :8766 for when another chat holds :8765.

**Previous — v2.196.0–v2.198.1 (2026-09-25).** Media report downloads, and a menu icon.

- **Media filter bar ⤓ Download menu (v2.197).** Always present, left of ＋ Add, public. It lists
  every `mediaReportCycles()` report (newest first) as real `<a>` soft links to `#mlr=MMYY` in a new
  tab — the timeline AVR pill's mechanism, via the shared assign-menu popover
  (`openMediaDownloadMenu`). It replaced v2.196's pill that only showed while a Cycle view was picked;
  the Cycle filter is table-only again.
  - ⚠️ An `<a>` removed during its own click is disconnected and **does not navigate** — the menu
    closes via `closeAssignMenuSoon()` (a timeout), not `closeAssignMenu()`.
  - ⚠️ `check.sh` treats any name in an inline handler as a page function — `setTimeout(...)` inline
    FAILS it. Wrap it in a named function.
  - ⚠️ Gate the deploy on `check.sh`'s exit code: `check.sh | tail && git push` pushed through a failure once.
- **Hardware menu icon 🔧 → 🗄️ (v2.198.1)** — the wrench read as a tool, too close to Maintenance 🛠️.

**Previous — v2.187.1–v2.195.0 (2026-09-25).** Media cycles become data, and a Media Loading Report.

- **New node `/mediaCycles/{MMYY}` + `light` + `none` (v2.189).** Rules, backup, restore and verify all
  updated. `MEDIA_CYCLES` is rebuilt in place from it (seed = offline fallback). It holds size (exact;
  pills round), partNumber, start (= **Loading start**), end (close), the four journey dates
  (contentDelivered, downloaded, disksDuplicated, disksToTeam = "Disks delivered"), notes, `hidden`,
  `eligible` (override) and the locked `disks` + `disksSnapshotAt`. See *Data model*.
- **Media page ＋ Add → "Media Widgets & Cycles" form (v2.192–v2.194).** It lists every widget with a
  show/hide switch, adds the next month, and edits Light Media (part number + size) and No Media (part
  number). One multi-path PATCH per save. Light/No Media part numbers are editable (`lightMediaCycle()`,
  `isNoMediaSource()`; DEV always = No Media).
- **Media Loading Report, derived (v2.188–v2.191).** One per released cycle in Activity › Reports
  (`MLR-YYYY-MM`, `#mlr=MMYY`). Page 1 = executive (identity row, fleet bar + SVG loading timeline,
  media journey, rule-written summary, roll-out curve). Page 2 = detail (daily loads, week / type side by
  side, cycle comparison with one row per month, media disks, not loaded, load log).
- ⚠️ User rules baked in: **no completion target** anywhere; **disks go to SV IFE Engineering, Saudia
  Technic loads** — never "loading team"; Start is measured from Disks delivered; **disks are locked at
  cycle close** (auto snapshot the day after `end`, once, by a signed-in editor); **eligible = in service
  (activatedDate, else retrofitEnd) by the close date**.
- **Media widgets (v2.195):** a released month shows loaded/eligible (Aug 35/39, Sep 41/42) plus
  "N still on it" once superseded. Upcoming, Light and No Media show live / today's fleet.
- Reports toggle count badge is neutral grey (v2.187.1); red is only for open Maintenance issues.

**Previous — v2.185.0–v2.187.0 (2026-09-24).** Counts made consistent, and the menu reshaped.

- **Main menu is now Home · Software · Hardware · Media · Maintenance · Fleet (v2.187).**
  - **Hardware is public** (`RESTRICTED_TABS = []`), read-only when signed out, ASSETS included.
  - **4G SIM and Satcom left the menu.** `switchTab('sim'|'satcom')` redirects to Hardware > SIM /
    Hardware > **MODEM**.
  - **The Satcom page moved WHOLE into `#hwModem`** (MODEM sub-tab, after SIM) with the same ids,
    so its render, filter and save code is unchanged. Hardware framing plus light colours come
    from `.hw-modem-table`. See *Satcom* under Tabs.
  - The `#sim` page is kept **dormant** (user: redirect, keep code), awaiting a retire decision.
    Hardware > MODMAN (the /units serial view) is untouched.
- **⚠️ v2.222–2.223: `fleetStatus` is now a phased journey** (Power OFF → Power ON → Software
  Loading → Commissioned → Commercial; linefit Delivered → Commissioned → Commercial). The
  Active/In Retrofit wording in the bullets below is historical — see *Fleet status*.
- **Programme = fleetStatus, not `fit` (v2.185).** `inProgramme(a)` (any phase; was Active or In Retrofit)
  now drives `programmeFleet()`/`projectScope()`, the IFC Fleet widget and `hwAircraftFleet()`.
  ⚠️ ASAA/AS73 are In Retrofit with **no `fit`**. The old `a.fit` test made the nav read 47
  against the widget's 49.
- **Fleet HBC+ pill = Active only (v2.186)** via `fleetSystemPillValue()`, so the pill shows 3,
  not 8, while the FUTURE A321XLRs stay out. Eclipse is unchanged (Active + In Retrofit).

**Previous — v2.173.0–v2.184.0 (2026-09-24).** A fleet import (8 A321XLR), two data-integrity
fixes, and a full redesign of the AVR report (`buildAvrReportDoc` only — the on-screen dossier
and `avrDossierRows()` are unchanged).

- **AVR report redesign, second pass (v2.179–v2.184).** Top to bottom:
  - **Masthead `.mast`** — navy band (kicker + "<type> Report" title | framed **Report
    Reference**), then **three leading facts** `.mast-lead`: **Registration** (largest, with
    small `TYPE`/`CONFIG` pills attached beneath), **Visit Date** (+ weekday / span), **Location**
    (+ Line/Hangar bay). ⚠️ User rejected equal columns (v2.182) — Registration, Date, Location
    lead; Type/Config are supporting pills, never peers.
  - **Engagement & People `.ep-bar`** — one ~40px line: mode pill + "ON AIRCRAFT · n" / "REMOTE ·
    n" groups of one-line name chips.
  - **Aircraft & Configuration** replaces the four boxed sections: a milestone strip
    (`.cfg-strip`: system/fit pills, "Installed at 📍 site" pill, track) over a 2×2 grid of
    label⟷value `.spec-card`s (Airframe · MODMAN & Commissioning · Software · Media &
    Connectivity) built by `kvRow`/`specCard`; report-only Title Case via `RPT_LABEL`; MODMAN S/N
    = Kontron + `ECL nnn` pill; Seats text + total pill.
  - ⚠️ **Mod end = return to commercial service**, so activation usually PRECEDES it (20
    aircraft). When `activatedDate` ∈ [retrofitStart, retrofitEnd) the strip draws a
    proportional `.ms-prop` track with the activation pinned at its real date (caption above
    the bar); otherwise Mod start → Mod end → "N days to service" → Activated.
  - Whole report prints with `print-color-adjust:exact`. `rptPanel`/`.rpt-panel`/`.rpt-meta`/
    `.ep-box` are gone.

- **Aircraft delivery events on the Timeline (v2.173.0)** — a whole-roster pass in
  `timelineActivities()` derives an `Aircraft Delivered` row (`kind:'operational'`,
  `delivery:true`) from `/fleetSpecs/{tail}.deliveryDate`, gated to `DELIVERY_TIMELINE_FROM`
  (`'2024-01-01'`). Renders as a milestone (🛬, no `tl-ops-out` red accent), repo source tag
  "Fleet". Nothing stored — same pattern as Activation / Modification.
- **AVR report redesign, first pass (v2.176–v2.178; spec panels superseded by v2.179).**
  Removed Equipment is sorted **oldest-removal first**; the Installed / Removed /
  **Work Carried Out** tables are wrapped in **`.tbl-card`** (rounded border, soft header).
  ⚠️ Carded tables use `overflow:visible` under `@media print` so a long, multi-page table FLOWS
  — `overflow:hidden` (rounded corners on screen) suppresses fragmentation and clips it.
- ⚠️ **AVR "Work Carried Out" double-listed component R&Rs (v2.174.0).** Since v2.172 the derived
  Timeline already carries every LRU fit/remove, so `avrReportMembers`' *separate* `/units` pass
  duplicated them — a swap showed twice (KANDU twice; MODMAN once, because it was skipped in that
  pass — the tell). Removed the redundant pass; the R&R still shows once via `base` (the richer
  derived row, ECL pill and all).
- ⚠️ **KANDU serial mix-up + R&R entry guard (v2.175.0).** A swap typed a *removed* serial that
  was not the box on wing, so `unitWritesForActivity` attached the removal to the wrong unit and
  the real box (710350) was never created. Data corrected in `/units`. The Add-Activity **Removed
  S/N** field now shows a live on-wing hint, **prefills** the fitted serial, and a **pre-save
  `confirm()`** warns when the typed serial is not the box currently on wing (`onWingUnitFor`).
  See [[lru-rr-onwing-serial-guard-v2175]].

**Data (2026-09-24):** roster **99 → 105** — 8 A321XLR added, all `config:324` (Panasonic
Astrova) + `system:HBC+`: ASBA/ASBB already Active (untouched); **ASBE** delivered 21-Sep,
linefit `Installed`, install site Toulouse; ASBC/D/F/G/H **Future** (`delivered:false`, no
`fit`/`fleetStatus`, `scope:in`). Missing `msn`/`deliveryDate` merged into `/fleetSpecs`. See
[[fleet-import-99-and-fleetspecs]].

**Prior — v2.170.0–v2.172.0 (2026-09-21).** The Timeline/Activity feed now shows **hardware
serials the Hardware way**, and imports **every unit fit/remove** from the register.

- **Dual serial on MODMAN + IFE-server rows** — Kontron S/N in the `sub` text, Eclipse S/N as
  a blue `ECL 000` pill. New item field `ecl` (raw Eclipse S/N) + `tlEclPill()` helper, drawn
  in both `renderRow` (Home) and `renderRepoRow` (Activity); Eclipse kept searchable. A321XLR
  Astronics MODMANs keep the plain single `S/N`.
- **All LRUs derived from `/units` (v2.172)** — a pass over `unitEntries()` (skipping SIM +
  MODMAN, which their own passes own) emits `{label} fitted`/`{label} removed` per fitment on
  its own date: IFE server, KANDU, KRFU, RX/TX antennas, CWAP (per slot, `CWAP 1 fitted`),
  waveguide, coax. **This is how server R&Rs (and all equipment swaps) now carry serials** —
  an R&R writes the `/units` fitment, so past events are imported and future ones appear
  automatically; the `hardware_rr` activity row stays the context. ~95 rows across history
  (baseline fits included — `isBaselineRecord()` guards only the `/activities` pass, not this).
- ⚠️ **v2.171 briefly injected the server's serial onto the R&R activity row — reverted in
  v2.172** once the derived rows carried it, or the same S/N showed twice per swap. See the
  *Timeline — derived, never stored* section and [[timeline-dedup-and-serial-norm-v2157]].

**Prior — v2.169.0 (2026-09-20).** Removed equipment now carries its **shop-report status and
finding** — in the Hardware **Aircraft** view and in the **AVR PDF/report**, in parallel.

- **Hardware Aircraft view is split into two labelled tables** — *Installed Equipment* and
  *Removed Equipment* (`renderHwByAircraft` now builds `onRows` / `offRows`, not one `rows`). The
  Removed table drops the always-`REMOVED` Status column and puts a **Shop Report** status pill in
  its place (`.status-badge.shop-badge.shop-<status>`, `shopStatusLabel` → Awaiting Shop / In Shop /
  Repaired / No Fault Found / Scrapped). When a shop finding is recorded it hangs on a muted `↳`
  **second line** beneath that LRU (`.hw-shop-finding-row` → `.hw-finding-cell`). Signed in, the
  pill is a `.hw-shop-cell-btn` that opens the shop-report modal (`openShopReport` for `/units`,
  `openShopReportMm` for a `/modmans` box). The Installed table is the old 6-column layout unchanged,
  so the editable removed-date (how a box is marked off) is still there.
- **AVR PDF/report Removed Equipment table gains a Shop Report column + finding line.** New column
  renders a `.pill` (added `.pill-amber` for Awaiting) via local `shopShort`/`shopPill` maps
  (Awaiting / In Shop / Repaired / NFF / Scrapped); a `Shop finding:` row follows when present. Each
  removed unit is wrapped in its own `<tbody class="eq-grp">` with `break-inside:avoid` so the
  finding never splits from its row across a page.
- **The data was already there.** `satcomRows()` (MODMAN) and `aircraftFitment().removedUnits`
  (every other LRU) now surface `shopStatus`/`shopFinding` — MODMAN from the `/modmans` record, other
  LRUs from the `/units` fitment. No new node, no rules change: `openShopReport`/`openShopReportMm`
  already wrote these fields; the two views just read them now. See [[shop-report-on-removed-equipment-v2169]].

**Prior — v2.166.0–v2.168.0 (2026-09-19).** AVR pill on the Home timeline + a proper fix for
the AVR PDF (logos, pagination, aircraft box).

- **Home timeline AVR reference is now a green report pill** (v2.166.0). `.tl-avr-link` was plain
  green text and didn't read as an action; restyled into the same rounded pill the Activity feed
  uses (`.repo-visit-chip` — `#e7f4ec` bg, `#bfe3cd` border, `#146c3a` text) with a `📋` inside.
  Still the `#avr=<id>` deep-link anchor. See [[avr-pill-and-pdf-print-fix-v2166-2168]].
- **AVR PDF print — the running-bar approach was abandoned entirely** (v2.167.0 → v2.168.0). The
  v2.161 Safari fix (tag `<html class="is-webkit-print">` from an inline `<script>`) **never ran on
  the `#avr` deep-link path**: a script written via `document.write` after load does not execute,
  AND `document.write` does not re-apply `<html>` attributes to the existing `documentElement`. So
  that path (the timeline pill / AVR links) always printed the `position:fixed` running bars and
  WebKit blanked it. v2.167 first inverted the default (inline header for all, running bars only for
  Blink); v2.168 then **removed the `position:fixed` running header/footer completely** — Chrome was
  also clipping the negative-offset running head off the top margin, so the Saudia/NSG logos never
  printed. The report now uses ONE inline `.rpt-header`/`.rpt-footer` (real `<img>` logos) for every
  engine: logos print, no blank page, no `is-webkit-print`/`print-blink`/`isPrintBlink` left.
  ⚠️ **Lesson: a `position:fixed` running head in a printed doc is a trap** — WebKit blanks it,
  Chrome clips a margin-offset one. Use an inline header. And a `<script>` in a `document.write`-n
  report doc will not run on the deep-link path — do such work in the app realm before writing.
- **Long report text now flows across pages** (v2.168.0). The free-text notes had
  `break-inside: avoid`, which shoved an oversized Report block wholesale to the next page and left a
  gap. Changed to `break-inside: auto`; table rows still never split (`tr { break-inside: avoid }`),
  section titles stay with their block (`.sec { break-after: avoid }`), header/identity band stay
  whole.
- **Aircraft identity box holds tail · type · config on one line** (v2.168.0). The `32N`-style
  `.cfg-tag` pill wrapped under the tail; `.rpt-meta` columns changed from `repeat(3,1fr)` to
  `1.55fr 0.95fr 1.25fr` (Aircraft widest, Dates narrowest) and `.mv-lead` set to
  `white-space:nowrap`.

**Prior — v2.165.0 (2026-09-17).** Home timeline REPORT (AVR) rows now link to the report PDF.
The 📋 mark and the AVR reference are both `<a target="_blank">` to the `#avr=<id>` deep link, so a
fresh tab renders the report as its own PDF (`openAvrFromHash` → `renderAvrReportInPlace`) — real
hyperlinks (middle-click / "open in new tab" work, no pop-up-blocker risk), not `printAvr` buttons.
The reference is right-aligned (`.tl-avr-link { margin-left:auto }`) in the `main` flex cell.
Timeline visit rows carry `ref` + `mode` as their own model fields (`sub` still holds both for the
search haystack); `renderRow` has a visit branch. See [[timeline-avr-pdf-link-v2165]].

**Prior — v2.164.0 (2026-09-17).** Hardware-page reorder + single-select Assets + SIM absorbs
the 4G SIM page + Eclipse pills + an In-Retrofit aircraft header. Full detail in CHANGELOG.md /
`git log`; the load-bearing shape:

- **One page order for every Hardware view** (title → details strip → filter row → table). The
  render is now split across two hosts: `#hwHead` (the `hw-group-head` title + the part-number
  meta strip / widget strip) sits ABOVE the filter bar, `#hwContent` (the table + issue/removal
  lists) BELOW it. `renderHwGroup` / `renderHwAssets` therefore return **`{ head, body }`** (not a
  string) and `renderHwContent` places each half; the aircraft view has `renderHwAircraftHead()`.
  ⚠️ The static `#hwSearch` box stays in the filter bar so it keeps focus while typing re-renders
  head+body.
- **Assets = one category at a time.** DISK · USB · LAPTOP rounded pills in the filter row (into
  `#hwQuickFilters`); no "All". `assetFilter` defaults to `ASSET_CATS[0].id` and is never `'all'`.
  ⚠️ `.fb-quick` is `display:none` by default, so the pill container must be set to `flex` (not
  `''`) or it stays hidden. ASSET_CATS reordered to DISK(media_disk)·USB(software_usb)·LAPTOP and
  each carries a `short` label.
- **Hardware > SIM is now a full stand-in for the 4G SIM page** so it can be retired later without
  data loss. It carries the 4G SIM widget strip (Active/Faulty/Spare/Roaming — `simWidgetsHTML()`,
  factored out of `renderSimWidgets`) and an editable **Comments** column (per-fitment notes →
  same `/units` path via new `saveHwNotes`, mirroring `saveHwRoaming`). No new DB field — notes
  already existed on fitments. The 4G SIM tab is untouched (open item: hide/delete on request).
- **Eclipse S/N = a blue "ECL 000" pill** (`eclipsePill()`, `.hw-ecl-pill`) on MODMAN and SERVER,
  in the aircraft view and the equipment tables, so it reads distinctly from the Kontron/primary
  serial. Display-only (strips `SN_` via `eclipseSnDisplay`).
- **AIRCRAFT view, In-Retrofit tail** shows an amber `IN RETROFIT` badge + **Mod start** date
  (`retrofitStart`) instead of `Activated` + activation date. Detected by `fleetStatusOf(a) ===
  'In Retrofit'`.

**Prior — v2.161.0–v2.163.0 (2026-09-17).** A Safari print fix, a new Assets register, and a
Hardware-page restructure. Full detail in CHANGELOG.md / `git log`; the load-bearing shape:

- **Safari printed the AVR PDF blank** (v2.161.0 — ⚠️ SUPERSEDED by v2.168.0, which removed the
  `position:fixed` running bars entirely; there is no `is-webkit-print`/`print-blink` any more).
  WebKit renders a completely blank page (content
  stream `q Q`, no fonts/images) whenever the printed document contains a `position:fixed` element —
  the report's running head/foot. `buildAvrReportDoc` now tags `<html>` with `is-webkit-print` on
  Safari and the print CSS drops the fixed bars there, falling back to the inline `.rpt-header`/
  `.rpt-footer`; Blink keeps the per-page bars. ⚠️ Two gotchas: a literal `</script>` inside a
  template string ends the page's own script — write `<\/script>`; and headless Chrome is Blink, so
  it cannot reproduce a WebKit print bug (verify Safari in real Safari). See
  [[safari-print-blank-fix-v2161]].
- **Assets register** (v2.162.0). New `/assets` node for support kit — Software USB, Media Disk,
  Maintenance Laptop — on a Hardware **ASSETS** tab. Not a fitment, so not `/units`. `ASSET_CATS` is
  scalable (add a category + rules regex → a new filter+table). Seeded 28 Media Disks from
  `saudia_disk_inventory.json` verbatim. Wired the four node lists PLUS the initial fetch, the
  low-traffic poll and its snapshot seed. See [[assets-register-v2162]].
- **OTA Patch #3 batch** (data, 2026-09-15). Stamped `otaPatch3UTC` on 39 aircraft from a supplied
  JSON (times treated as UTC verbatim); 32 new, 7 identical, siblings untouched.
- **Hardware page restructure** (v2.163.0). Sub-menu AIRCRAFT · ASSETS · SIM · MODMAN · SERVER ·
  KANDU · KRFU · ANTENNA · CWAP. **AIRCRAFT** (the old By-Aircraft view, now a tab, default view) is
  scoped Active + In Retrofit (46), sorts by a dropdown (default activation-newest), and its header
  carries Activation (dd-Mon-yyyy) + days pill with the location pill moved to the right. **Equipment
  tables** gained a `#` column + clickable sortable headers (shared `sortTable` under id
  `hwGroupTable`, cleared on tab switch) and the aircraft-Type filter; the meta strip moved below the
  table. Aircraft & Assets keep their own layouts. See [[hardware-page-overhaul-v2163]].

**Prior — v2.154.0–v2.160.0 (2026-09-15).** Hardware/serial data integrity, an anti-duplication
methodology, and AVR report deep-linking. Full detail in CHANGELOG.md / `git log`; the load-bearing
shape:

- **Add-equipment form records a fitted-AND-removed unit in one go** (v2.154.0). Both Add modals
  (the `/units` one and MODMAN) gained an optional **Removed date**; when present it reveals a live
  on-wing days read-out, Reason for removal, and (units only, where `/units` stores them) Shop
  status/ref/finding. Blank = a normal on-wing add. A historical record never swaps the box on wing.
- **Shop queue is one consistent card for MODMAN and /units** (v2.155.0). Shared `hwRemovalMeta()`
  gives both the same `ex-TAIL · type · fitted → removed · Nd on wing` line. MODMAN removed boxes
  got the full shop module (badge, `openShopReportMm` reusing the shop modal → writes shopStatus/
  shopRef/shopFinding to `/modmans`, which gained those three fields in the rules). Units cards now
  show the fitted→removed span too.
- **Edit Activity serials are viewable AND editable again** (v2.156.0). Serials live in `/units`
  linked by `fitment.activityId`; `activitySerials(id)` resolves them back into the form (fallback to
  the legacy `details.oldPart/newPart`), and `reconcileActivitySerials()` on save renames the linked
  box in place / creates a newly typed one / never deletes on a cleared field.
- ⚠️ **Anti-duplication, once and for all** (v2.157.0). `dedupeTimeline()` wraps the return of
  `timelineActivities()` (so the Overview AND the Activity feed are deduped) and collapses rows with
  the same signature `kind|tail|iso|title|sub` — `sub` compared on ALPHANUMERICS ONLY (a S/N with and
  without spaces is one), keeping the `actId`/`avrId`-bearing row. `unitBySerial()` now matches on
  `normSerialKey()` (all whitespace stripped) — the space-vs-no-space mismatch is what minted a
  duplicate SIM unit from a hand-logged swap. `unitWritesForActivity()` won't add a second
  on-wing / same-date-removed fitment; it links the activity to the existing one. Data: cleaned AS61
  (dup SIM units, phantom serial-less IFE unit, dup IFE fitment) to exactly one on-wing + one removed
  per LRU. See [[timeline-dedup-and-serial-norm-v2157]].
- **AVR report deep-linking** (v2.158.0–v2.159.0). The PDF's Work-Carried-Out **visit rows** now read
  line 1 = mode + the AVR ref (a LINK), line 2 = that report's `summary`. The link is `<app>#avr=<id>`
  and, when opened, **renders that report's PDF into the tab** (`renderAvrReportInPlace` →
  `buildAvrReportDoc`, the shape `printAvr` also uses) — not the on-screen feed. ⚠️ Two supports:
  `reloadToBuild()` now carries `location.hash` through the `?v=<build>` version-reload (or a
  stale-cache tab loses `#avr=` and lands on home — this is exactly the "deep link is broken"
  transient); and a `reportTookOver` flag makes every periodic/stream DOM-toucher (`renderAll`,
  clock, sysbar, poll, `applyLivePathUpdate`, `setSyncStatus`, `reloadToBuild`) bail once the report
  has replaced the tab's DOM, since `document.write` keeps the JS realm alive.
- **By Aircraft header** (v2.160.0): the single "N recorded" became two pills — green **N On-Wing**
  and red **N Removed** (`removedCount` tracked alongside `recorded`) — plus a 📍 install-site pill
  (`retrofitLocation`) shown next to the type pill ONLY when the site is not Jeddah.
- **By Aircraft body is two tables** (v2.169.0): `renderHwByAircraft` fills `onRows`/`offRows` (not
  one `rows`) → an *Installed Equipment* table (old 6 cols, incl. the editable Removed-date that
  marks a box off) and a *Removed Equipment* table whose 5th column is a **Shop Report** pill instead
  of the always-`REMOVED` Status, with the shop finding on a `↳` second line when present. Same
  shop data the equipment-tab removal cards use — see the v2.169 note in *Where things stand*.

**Prior — v2.151.2–v2.153.2 (2026-09-14).** A sustained redesign of the AVR **print / PDF
report** (`printAvr`) plus the shared dossier data. Full detail in CHANGELOG.md / `git log`;
the load-bearing shape:

- **The report is `printAvr` — a self-contained `document.write` into a new tab.** ⚠️ To verify
  it in the browser without a popup: stub `window.open` to capture the doc string, then
  `document.open();document.write(doc);document.close()` into the current tab and screenshot.
  ⚠️ The **printed PDF's header/footer come from `.print-running-head` / `.print-running-foot`**
  (fixed, in the `@page` margins), NOT `.rpt-header` / `.rpt-footer` — those are `display:none`
  in print. A header/footer change must touch BOTH.
- **Shared dossier data lives in `avrDossierRows(tail, lastHeartbeat)`** (used by the on-screen
  card AND the PDF), returning `[label, value, hint]` rows. Changes this session, so BOTH views
  follow: engines row removed; Fleet status removed; **IFE system moved into the Aircraft
  section** (was in Specifications); Software order is Middleware · Middleware **loaded**
  (`completionLocation`+`completionDate`) · OTA #2 · OTA #3 / Media cycle · UGO/Tiles · WiFi ·
  **SIM roaming** (the fitted SIM's PLAN via `simRoamingOf(tail)` → Global/Local, not the
  active/inactive toggle); Last heartbeat printed day-first via `avrHeartbeatDisplay`.
  ⚠️ `softwareRows` is filtered on the LABEL only (`r => r[0]`) so empty fields show "—" and the
  fixed **4-across** Software grid never reflows; `hardwareRows`/`aircraftRows` still drop blanks.
- **Specifications is grouped so related facts share a row** (v2.153.1): IFC system · Fit ·
  Install site / Mod start · Mod end · Mod window / Activation · Last heartbeat.
- **Colour is a per-row render HINT the PRINT `dossierGrid` honours** (the on-screen `cell`
  ignores the 3rd tuple element, so highlights are print-only): `alert` = red bold (Install site
  when NOT Jeddah), `accent` = green (Activation), and any `pill-*` renders a pill — `pill-red`
  Hidden SSID, `pill-green` Public, `pill-blue` Global roaming, `pill-grey` Local. ⚠️ The pill
  branch must test `hint.indexOf('pill-') === 0`, NOT a red/green whitelist — that bug left
  Local/Global as plain text and shipped once.
- **Equipment is two concise tables** (`.eqtbl`) below Software & Media — **Installed** (serial ·
  installed · on-wing days) and **Removed** (serial · installed · removed · in-service days).
  SIM serials are grouped in six-digit blocks with `formatSimSerial` (899660 000000 002837).
- **Work Carried Out includes other visits/remote sessions for the tail** (v2.153.0): the base
  filter now keeps `kind:'visit'` entries whose `avrId !== v.id` (any date; only THIS report's own
  visit is skipped), so a 14-Sep report lists the 13-Sep remote session. Each Details cell puts the
  **bold title on its own line** and the description beneath (`.d-title` / `.d-sub` blocks).
  ⚠️ Issue-only reports were bare headlines: `avrReportMembers` now normalises every `issueId` row —
  the fault row carries the issue's full `detail`, the restored row leads with the `resolutionNote`
  (+ days-down). And the linked-issue match requires **`i.tail === v.aircraft`** (guards a cross-tail
  link AND a raw record with `v.id` undefined, which made `undefined === (absent resolutionVisitId)`
  true and pulled every unresolved issue in).
- **Identity band**: registration · type · **config pill** (`.cfg-tag`, from `/fleet/{tail}/config`,
  no dots). Footer left = `HZ-<tail> · <report type> · <ref>`.
- **NSG logo is now `assets/logos/nsg_logo_v.png`** (stacked mark, 500×204), **inlined as a base64
  data URI** in the `NSG_REPORT_LOGO` constant, sized to the Saudia logo's height (52px / 11mm),
  right-aligned. ⚠️ The previous wide artwork carried ~32% symmetric transparent padding, so it
  rendered small and floated high; to diagnose logo whitespace, draw it to a canvas and read the
  non-transparent bounds. This is an inlined asset (self-contained) — distinct from the ONE external
  asset, the `og:image`.
- ⚠️ **`printAvr` const ordering:** a template-building const (e.g. `aircraftSection`) that calls
  `dossierGrid` must be declared AFTER `dossierGrid`, or it throws "Cannot access before
  initialization" (TDZ) the moment a report opens.

**Prior — v2.150.0–v2.151.1 (2026-09-13 → 2026-09-14).** Fleet/Software widget honesty,
the AVR report split into three text fields, and a per-report Last Heartbeat. Full detail in
CHANGELOG.md / `git log`; the load-bearing shape:

- **Fleet Composition widgets name the incomplete tails** (v2.150.0–2.150.1). A line under each
  split bar spells out the smaller share — IFC Fleet "AQH, ASP In Retrofit", SSID "ASO, AS61 SSID
  Closed" — rendered only when that share is non-zero (`renderFleetWidgets`, `.fleet-note`). Order
  is `tailCompare()`: a LETTER sorts ahead of a DIGIT at the same position, so ASO precedes AS61
  (plain and locale sorts both put the digit first) — use it, not `.sort()`, for tail lists that
  must read this way.
- **Software completion cards exclude in-retrofit aircraft** (v2.150.0). The cards count the active
  retrofit fleet ONLY — in-retrofit tails (AQH, ASP) are no longer folded in as pending, so
  Middleware and OTA #2 read 42/42 and only OTA #3 is partway (5/42). `inRetrofitSwFleet()` is now
  unused (kept, harmless). ⚠️ This SUPERSEDES the v2.131.0 note that the cards count active PLUS
  in-retrofit.
- **4G SIM Faulty tile is conditional** (v2.150.0) — rendered only when a card is tagged faulty,
  otherwise dropped (`renderSimWidgets`).
- **AVR report is three optional text fields now** (v2.151.0): **Summary** (short, ≤2000),
  **Report** (the full narrative, ≤20000 — the old single 2000-char field was truncating long
  timelines mid-sentence), **Follow Up** (≤4000). New `/avr` leaves `detailedReport`, `followUp`
  each need their own `.validate` (the node's `$other:false` lock rejects unruled fields).
  On-screen + PDF headings read **Summary / Report / Follow Up**, each shown only when filled;
  notes are `pre-wrap` so multi-line text keeps its breaks. ⚠️ SUPERSEDES the v2.150.2 one-off that
  renamed the single "Summary" PDF heading to "REPORT".
- **Last Heartbeat = a per-report field `/avr/{id}/lastHeartbeat`** (v2.151.0–2.151.1). Free-text
  UTC timestamp, validated `YYYY-MM-DD HH:MM:SS` (rules + a client-side guard for a friendly error).
  It is NOT in the report header box — it lives in the **Specifications** grid, in the vacant slot
  next to Activation, and is hidden when blank (threaded through `avrDossierRows(tail, lastHeartbeat)`
  / `avrDossierHTML`). Semantics: the last time the system phoned home — the reference point an
  outage's downtime is measured from (a downtime/uptime derivation from it is still unbuilt).
- **Open (user):** existing AS61 reports still hold their long timeline in the old `summary` field
  (shows under the Summary heading) — move that text into the new Report field per report by hand;
  no auto-migration was done.

**Prior — v2.145.0–v2.149.1 (2026-09-13).** AVR report polish, activation location made its
own field, and the site given a favicon + social link preview. Full detail in CHANGELOG.md /
`git log`; the load-bearing shape:

- **Activation location is now its OWN field `activationLocation`** (v2.146–2.147; rules leaf ≤60,
  editable under "Activation & Connectivity"; in `AC_MOVE_AC` + the promote whitelist). ⚠️ This
  **SUPERSEDES the v2.141.0 note below** — activation is NO LONGER `retrofitLocation`. Three distinct
  location concepts now, never conflated: `retrofitLocation` = **install site** (may be abroad),
  `completionLocation` = **middleware software-load station** (relabelled "Middleware Site"
  everywhere — was misleadingly "Install Location" in the Software column), `activationLocation` =
  **entered service**. `activationLocationOf(a)` (do NOT simplify to `|| 'Jeddah'`): explicit wins;
  a retrofit falls back to its install site; a linefit falls back to Jeddah. The only abroad-install
  retrofits, all overridden to Jeddah: **AS59, AQL, AS60, AS61, AS67**; linefits overridden: **ASBA,
  ASBB**. See [[timeline]] and the location-semantics memory.
- **AVR report fixes** (v2.145): Work-Carried-Out details wrap in the page (dropped `white-space:nowrap`
  on the sub-line, `table.tbl td` got `overflow-wrap:anywhere`); Specifications laid out three-per-line
  (IFC/IFE/Fit · Mod start/end/window · Install site/Activation); Activation uses `activationLocationOf`
  + `activatedDate`. A **degraded** maintenance issue reads "Degraded N days" / "Degraded from", not
  "Down" / "Inoperative".
- **Favicon + social link preview** (v2.148–2.149). Tab icon = inlined **data URI** (`rel="icon"` +
  `apple-touch-icon`, square 256×256 from `favicon_saudia.png`) — self-contained. ⚠️ **The social
  preview `og:image` is the ONE deliberate external asset** — `assets/og/og-image.png` (branded
  1200×630, Pillow-generated), referenced by ABSOLUTE URL because scrapers fetch it over the network
  and cannot use a data URI; never inline or remove it. OG + Twitter tags in the head; NO canonical
  `<link>` (an `https` `<link>` trips the no-external-assets grep — `og:url` carries the URL). Domain
  shown in an unfurl is the URL's real host — only a custom domain changes it; the head comment above
  the OG block lists the 3 absolute URLs to update on a domain move. See the favicon-and-og memory.
- **Data written:** `activationLocation='Jeddah'` on AS59/AQL/AS60/AS61/AS67 (abroad retrofit) and
  ASBA/ASBB (linefit). `completionLocation` Riyadh on 17 tails LEFT AS-IS (correct middleware data).

**Prior — v2.138.1–v2.144.0 (2026-09-13).** MODMAN fully single-sourced, activation location
fixed, and the Hardware page pushed toward being the one master. Full detail in CHANGELOG.md /
`git log`; the load-bearing shape:

- **MODMAN is now `/modmans`-only, everywhere** (v2.142.0–2.143.0). The stale `/units` MODMAN copy
  (42 tails, mostly no dates, ASC's serial wrong, no swap history) is **DELETED** — `/units` 127→84,
  no `lruId 'modman'/'lf_modman'` records remain. `aircraftFitment()` now branches modman → `satcomRows()`,
  so the Hardware By-Aircraft view, the Maintenance dossier, the report and the baseline tool all read
  `/modmans`; the MODMAN sub-tab and Satcom already did. ⚠️ This SUPERSEDES the v2.134–2.138 note below
  calling MODMAN a "dual-source special case" — it is single-source now. `/modmans` gained a `removalReason`
  field (rules) for the MODMAN Removed/Shop-Queue reason editor.
- **Hardware page enhancements** (v2.139–2.144): inline **Reason-for-removal** editor on Removed/Shop-Queue
  cards (`hwReasonField`+`saveRemovalReason`; MODMAN via `saveModmanField`); **By-Aircraft shows removed +
  on-wing** per slot (whole history); **blank rows are full-edit** — serial, alt, roaming, Fitted, Removed —
  through ONE creator **`hwCreateFromRow`** (⚠️ replaced `hwCreateUnitFromField` + `hwCreateDualFromField`,
  now gone); **SIM view gains a Roaming column + SPARE cards** (`saveHwRoaming` writes the same `fitment.roaming`
  / `unit.roaming` path the 4G SIM tab commits, so no divergence — the Hardware SIM view is now the master).
- **Activation location = `retrofitLocation`, not `completionLocation`** (v2.141.0). completionLocation only
  records the one-off middleware 2.1.0 software-load station (e.g. Riyadh) and belongs on the Software event,
  not the airframe; 17 Jeddah-retrofit tails were wrongly showing RUH on activation. The seed `station` field
  is dead (unread). See [[timeline]] "Activation is a milestone".
- **Every modal stopped closing on a backdrop click** (v2.138.2–.3) — only Cancel/Save/Close (Escape kept on
  System Info); the small assign-menu popovers keep click-away.
- **Equipment sub-menu** is individual scrollable pill buttons with green/white badges (not red), fixed for
  narrow/mobile. ⚠️ Container rules need TWO classes `.avr-viewtoggle.hw-viewtoggle` to beat the later-declared
  base `.avr-viewtoggle`.
- ⚠️ **Two lessons that cost real time:** (1) a bare `new Date().toISOString()` stamp fails the rules regex
  (millis) → silent "Permission denied"; always `.replace(/\.\d{3}Z$/, 'Z')` for `addedAt`/`loggedAt`.
  (2) A GitHub Pages Actions "pages build and deployment" job stuck in **queued** ~40min (Pages-side, no code
  error) — cleared by `gh run cancel <id>` + an empty commit to re-trigger; a fresh run picked up in seconds.
- **Data fixes:** ASL had a duplicate hand-logged "IFE Server Installation" activity (deleted) and its MODMAN
  install date corrected 24→21-May (`activities` 25→24).
- **Open (user):** the 4G SIM + Satcom tabs still exist — SIM's spares/roaming now show in Hardware, so the
  4G SIM tab can retire when ready; Satcom likewise (MODMAN fully managed from Hardware).

**Prior — v2.134.0–v2.138.0 (2026-09-12).** A run of user-directed reshaping; full detail
in CHANGELOG.md and `git log`, the load-bearing shape below.

- **Hardware is now the single equipment/serial register — the Serials tab is GONE**
  (v2.136.0). One page over `/units`, with a centred equipment sub-tab row (same segmented
  `.avr-viewtoggle` as Maintenance): **MODMAN · SERVER · KANDU · KRFU · ANTENNA · CWAP · SIM**
  (all-caps; badge = record count), plus a **By-Aircraft** toggle (collapsible per-tail blocks).
  `renderHardwarePage` → `renderHwToggle` + `renderHwContent` → `renderHwGroup` /
  `renderHwByAircraft`; `renderSerialsPage` is an alias to it; `RESTRICTED_TABS` = `['hardware']`.
  - **Everything editable in place** — serial (`saveUnitSerial`), alt serial, position, Fitted +
    Removed dates (`saveFitmentDate` flips `fitment.state` on a removed date; Status/Days derive
    from it). Uniform ROW-PER-UNIT table (a swapped box stays as its own REMOVED row); an empty
    slot is a create-row (`hwCreateUnitFromField`). **Add button** (`openHwAddModal`) adds a unit
    with previous-fitment intelligence + swap; MODMAN's Add routes to the Satcom modal.
  - ⚠️ **MODMAN reads `/modmans` (Satcom), NOT `/units`** — richer (spares, install/removal dates,
    status). `renderHwModmanTable` from `satcomRows()`; edits via `saveModmanField`. So MODMAN is
    a dual-source special case throughout (`groupRecordCount`, header counts).
  - ⚠️ **Dead code to sweep:** `renderHwList`, `renderHwDetail`, old `renderSerialsPage` body,
    `hwSlotCell`/`hwSlotMatches` are guarded no-ops. The **bulk Record-Installed/Removed modal is
    still wired to the Fleet tab's "Record Serials" button** (removed only from Hardware).
  - **Open (user):** fold **4G SIM + Satcom** tabs into this Hardware page (later).
- **Maintenance Issues axis reshaped** (v2.134.0). `/issues` `service` is now **`ifc` / `wifi`
  (== W-IFE) / `both`** and `impact` is **`inop` / `partial` / `degraded`** (rules regex updated).
  Form/UI use abbreviations (IFC · W-IFE); the printed report spells them out (`issFull`). So the
  v2.133 narrative below reading "wifi/ifc/both", "inop/degraded", "IFC INOP" is SUPERSEDED here.
- **Nav** (v2.134.2–.3): the **Activity tab is renamed "Maintenance"**, its red pill counts **open
  issues**, and it sits **4th** — Home · Software · Media · Maintenance · Fleet · 4G SIM · Satcom.
- **Home "Watchlist"** (v2.135.0, v2.137.0): the old red "Out of Service" strip is **"📌 Watchlist"**
  — **Grounded** (`opsOutFleet`) + **Maintenance** (open `/issues`) in one card, no per-row emoji,
  both groups reading `TAIL · type · status · since <date> · days · detail`.

**Prior — v2.133.0–v2.133.1 (2026-09-11).** **Maintenance Issues — a THIRD availability
axis** (new `/issues` node; the four-edit checklist done: rules + `backup.sh` /
`restore.sh` / `verify-deployment.sh` node lists). **v2.133.1** then made **AVRs derive
their own Timeline entry** (`kind:'visit'`, on `dateStart`, all report types — a bare
Remote Support report is no longer invisible; `avrReportMembers` skips it so a report
isn't its own member) and let an issue **link to a Report** as its investigation/fix
(`originVisitId`/`resolutionVisitId`; the editor picker lists Reports + Activities). This is the SERVICE-availability axis, deliberately
independent of both the WiFi programme (`fleetStatus`) and airframe availability
(`ops`/AOG): a tail's IFC/WiFi **service** can be inoperative or degraded while the
airframe still flies (AS76 — failed MODMAN, WiFi dead, still on the schedule — must NOT
read as AOG).

- **`/issues/{id}`** (push-key, `issuesLive`, polled with the low-traffic nodes and in the
  initial fetch): `tail`, `service` (wifi/ifc/both), `impact` (inop/degraded), `severity`
  (major/minor), `priority` (high/medium/low), `reason`, `detail`, `customer`, and three
  dates — `discoveredDate` (context), **`informedDate` (the OFFICIAL inoperative-from date
  the Display team consumes — NOT the discovery date)**, `resolvedDate` (empty = open).
  Plus `originActivityId` / `resolutionActivityId` links and `resolutionNote`. Open = no
  `resolvedDate`; days-down = `informedDate → resolvedDate|today` (`issueDaysDown`).
- **Activity tab** grew a third `＋ Add → 🔧 Add Maintenance Issue` item and a third
  **🔧 Maintenance** view (`setAvrView('issues')` → `renderIssueFeed`, Open/Resolved cards,
  red open-count badge). Editor modal `openIssueEditor`/`saveIssue`/`deleteIssue`
  (`#issueEditOverlay`, reuses the `.ac-edit-*` shell). Public read-only; add/edit gated on
  `canEdit()`.
- **Fleet Connectivity Status cell** stacks an `IFC INOP` (red) / `DEGRADED` (amber)
  sub-badge UNDER the programme pill — `svcStateForTail()` (worst open impact, inop >
  degraded), `row.dataset.svc`, no new column. A grouped **Service** filter matches it.
- **Timeline** derives `kind:'service'` entries — opened on the `informedDate`, restored on
  `resolvedDate` — over the whole roster (Overview + Activities repo, editable in place via
  the ✏️ → `openIssueEditor`, keyed by `issueId`, mirroring the ops-period edit).
- ⚠️ **The old manual `maintenance.open` flag (Fleet ✎ modal) was left untouched** — an
  open issue is the real "under maintenance" signal now, but removing the old flag needs a
  decision (see the open item "what should drive the maintenance flag").

**Prior — v2.132.0–v2.132.1 (2026-09-11).** AVR/reports + Software widget overhaul
(additive + one rules change: `/avr` gains `locArea`, `locHangar`, `pins`; no new node).

- **Location is now a hierarchy** — airport → Line (→ stand) or Hangar (→ Old/New → bay).
  New `/avr` fields `locArea`/`locHangar` (+ reused `bay`); `avrPlaceDetail()`/
  `avrLocationFull()` compose "Jeddah — New Hangar H5"; legacy `hangar` (inside/outside)
  still reads as a fallback. Editor Location block toggled by `avrOnAreaChange`.
- **Add-to-report on EVERY Activities row.** Derived rows pin by `repoEntryKey()` into
  `/avr/{id}/pins` (unioned into `avrReportMembers`); `/activities` rows keep `visitId`.
  One unified `openAddToReportMenu` (replaced `openAssignMenu`); `repoRowByKey` +
  `visitsContaining()`. The green AVR ref chip is a `<button>` → `printAvr` (PDF in a new tab).
- **Report template:** "Work Carried Out" Details on ONE line (` · `, never `<br>`); top
  block one line (aircraft · dates · location); mod window only in the renamed
  **Specifications** section (from Fleet retrofit fields); "Completion" row → **Activation**.
- **Software OTA/Middleware cards stay one line** — `swCard` names the pending tails only
  when < 10, else states the count ("39 aircraft pending").

**Prior — v2.131.0 (2026-09-11).** Footer auth, Software completion cards, aligned feeds,
menu fixes, AVR print fix (cosmetic / bugfix / additive; no rules change, no new node).

- **Footer is one auth button.** The identity readout folded into the single Sign in /
  Sign out chip (`#sysAuthChip`); the email no longer takes its own capsule. `#sysUserChip`
  / `#sysUser` are kept as `hidden` null-safe nodes — `updateSysUserChip()` still writes to
  them harmlessly; who is signed in rides the auth chip's label + `title`.
- **Software tab → "Software Completion", three cards.** The Jeddah / Riyadh station cards
  are gone (`renderStationCompletion` removed, `#stationCompletionGrid` deleted, user).
  `renderSwVersionWidgets()` builds Middleware + OTA Patch #2 + OTA Patch #3 from one
  `swCard({…})` shape. **Middleware counts the In-Retrofit tails as pending** — new
  `inRetrofitSwFleet()` (whole roster, non-linefit, `fleetStatus === 'In Retrofit'`: AQH,
  ASP) — so it reads 42 of 44 done, 2 pending, and names them. `swFleet()` (Active only) is
  unchanged, so every other count is untouched. OTA "done" = a stamped `otaPatchUTC` /
  `otaPatch3UTC`; scope = active + in-retrofit.
- **Menu badges get completion colour** (`setTabCount(id, n, ratio)` → `.tab-count-done`
  green ≥100 %, `-warn` amber ≥60 %, `-low` red). Software 42/42 green, Media 39/42 amber;
  selectors lifted (`.tab-button.active .tab-count.tab-count-*`) so the colour holds on the
  open tab.
- **⚠️ Menu highlight glitch: `switchTab` had taken `event.target`** — the actually-clicked
  node (the count `<span>` or the emoji text), not the `.tab-button` — so clicking the number
  put `.active` on the span and the tab lost its highlight. Now `btn || tabButtonFor(name)`
  then `.closest('.tab-button')`.
- **Home Timeline + Activity feed align on a shared column grid** (`.tl-grid` +
  `tlCells({mark,reg,type,kind,main})`): reserved icon slot (kept when empty), then
  registration, type pill, kind bullet each in a fixed track. Applied to the three home
  `.tl-row` templates + `renderRepoRow`. ⚠️ **`avrReportRowHTML` is a second `.repo-row`
  with a different (date-first) column shape — deliberately NOT `.tl-grid`.** Flex fallback
  under 720 px.
- **⚠️ AVR print dropped linked activities: `printAvr` read `avrLive[id]` without its `.id`.**
  `avrReportMembers()` matches linked activities on `x.visitId === v.id`, so `=== undefined`
  dropped them all — the printed "Work carried out" table was empty though the on-screen card
  (fed by `avrEntries()`, which adds `.id`) showed them. Fix: `const v = { id, ...avrLive[id] }`.
  (ASBA AVR: 0 → 3.)

**Prior — v2.130.0–v2.130.1 (2026-09-11).** Small UI wins + one auth fix (cosmetic; no
rules change, no new node — config reads the existing `/fleet/{tail}/config`).

**v2.130.0** — three user-directed changes. (1) The Activity **Reports toggle count is a
red bullet** (`.avr-vt-badge`, the same red the nav "new" badges use), set by
`updateAvrEditUI()` via innerHTML, not the old `(2)` text; stays red on the green active
toggle. (2) **Fleet Type cell shows the cabin/IFE config as a second compact bullet**
(`.cfg-pill`, e.g. `32U`) tucked tight beside the type pill in one `.type-config` cell —
one pairing, **no extra column** (deliberate: a new column re-measures the table). (3) The
**Fleet Type dropdown lists configs too** — new `fleetConfigOptions()` appended after the
aircraft types, and the `type` axis gets a **bespoke `rowMatch` testing type OR config**
(no type value collides with a config code, so one shared Set is safe); the search box also
finds by config (`row.dataset.config` in the haystack — `32U` → 7, `333` → 8). (4) The Fleet
**Out-of-Service mini widget was removed** (redundant with the AOG count pill);
`renderFleetWidgets()` emits only IFC Fleet + SSID.

**v2.130.1** — bug fix (user-reported): the **Software Edit button was gone after signing
in**. ⚠️ **Page Edit buttons are painted ONLY by `updateAuthUI()`.** Most pages' render
functions repaint their own as a side effect (`populateFleetTable → updateFleetEditUI`, …),
but `populateAircraftTable()` has no such call, so the Software `editModeBtn` depends on
`updateAuthUI`. The status-bar sign-in (`signInForTabs()`, v2.127) called only
`applyTabVisibility()` — never `updateAuthUI()` — so after sign-in the Software button stayed
hidden (other pages' buttons reappeared on navigating to them, masking the bug). Fix:
`signInForTabs()` now calls `updateAuthUI()` (the full repaint `signOut()` already uses; it
runs `applyTabVisibility()` itself). Memory: `edit-button-updateauthui-signin-v2130`.

**Prior — v2.128.0–v2.129.0 (2026-09-11).** UI polish (cosmetic; no rules change, no new node).

**v2.128** — the **menu moved back OUT of the green header** into its own Apple-style
**frosted-glass `.navbar`** (`position:sticky; top:var(--header-h)`, translucent +
`backdrop-filter` blur, opaque `@supports` fallback) sitting OVER the content below the
title bar. The multicolour `.header::after` stripe is therefore back **under the title**,
not under the menu; the active tab is a **pill** (`.tab-button.active` bg), not the old gold
underline. ⚠️ **Sticky chain REVERSED from v2.127:** `publishStickyHeights()` publishes the
navbar's real height as `--tabs-h` again (v2.127 held it at 0), and the `is-stuck` shadow is
on `.navbar`. **Live menu badges** (`updateTabCounts()`): Software/Media/Fleet counts +
a red new-AVR badge (`newAvrCount()`, last 14 days). `.header-clock` is `white-space:nowrap`.

**v2.129** — Fleet + shared button patterns. Fleet composition is **one split widget**
("IFC Fleet", `N aircraft` bullet, `44 Active`/`In Retrofit 2` on a green/amber bar —
`.fleet-total`, reuses `.ssid-*`). Quick pills are **All / Eclipse / HBC+ / AOG** (Eclipse/
HBC+ on a hidden `system` axis; row `data-system`; ⚠️ since v2.186 **HBC+ is Active-only**:
`fleetSystemPillValue()` gives a non-Active HBC+ row a value no pill selects, for both the
axis and the count); the "N aircraft" chip beside the search
box is gone. **Filter dropdown scroll fix** — the capture-phase `window` scroll handler
ignores scrolls inside `.fb-pop`, so a long grouped dropdown scrolls instead of dismissing.
**Filter badge counts OPTIONS not axes** (`fbGroupedCount`/`fbActiveCount` sum sizes).
**Table "X of Y" footers** everywhere (`setTableCount()`; the Satcom MODMAN line
generalised). **Reset ⇄ Back-to-top on all pages** (`resetOrTop`/`syncResetTopButtons`,
`.reset-btn.to-top`; every `.filterbar` is sticky). **Edit** is hidden signed-out, a pencil
`✎`/`💾` `.icon-btn` signed-in. **Add** buttons are `＋ Add` collapsing to a `+` circle;
the Activity tab's two adds fold into one `#maintAddBtn` → `openActivityAddMenu()`. Memory:
`frosted-nav-and-menu-badges-v2128`.

**Prior — v2.127.0–v2.127.1 (2026-09-11).** Home-page overhaul: **sign-in moved to the
status bar** (`#sysAuthChip` → `footerAuthClick()` / `updateFooterAuthChip()`); **global KPI
widgets hidden by default**, toggled from the status bar's **Widgets** chip
(`toggleGlobalWidgets()`, `localStorage.globalWidgetsOn`; `syncTimelineFocus` is their single
display owner); **Overview → 🏠 Home** (label only; id unchanged); **Project Objectives
removed** (Overview is Timeline-only). ⚠️ v2.127 also stitched the nav INTO `.header` and held
`--tabs-h` at 0 — **both reversed by v2.128 above.**

**Prior — v2.124.0–v2.126.0 (2026-09-11).** Reports + a second database.
**v2.124–2.125** overhauled the **Reports (AVR)** feed and its **printable report**: People
grouped On-aircraft/Remote (no more per-name badges), head-row action buttons (Print/Edit/
Publish/Delete, right-aligned, open *or* collapsed), the aircraft dossier regrouped into
**Aircraft / Hardware / Software**, a new **"Aircraft Retrofit Completion Report"** type
(config `retrofit`, adds Mod start/end), and CWAP slot numbering. **Print/PDF now opens a
standalone report in a new tab** (`window.open` + `document.write`; the old in-page
`window.print()` hack silently no-opped in embedded contexts) with the **Saudia + NSG logos**
(baked-in data-URIs, sources in `assets/logos/`), a running header/footer and a download
timestamp. **v2.126** added the **`/configs` configuration register** (see its data-model
entry): a second reference DB keyed by config code, holding the IFE supplier+system for a
whole class; every `/fleet/{tail}` now carries a `config`, and `ifeSystemOf` derives IFE from
it. Read CHANGELOG v2.124–v2.126 and the `/configs` + `/fleet` `config` data-model entries
first. ⚠️ *Verifying live data in the Browser preview fails when the pane is hidden — the tab
is throttled and fetches hang; verify with `curl` or by seeding state, not by waiting on it.*

**Prior — v2.122.0–v2.123.0 (2026-09-10).** Two follow-ons in the same day. **v2.122**:
the **IFE server** is now a dual-identity box (Kontron S/N = `/units serial`, Eclipse S/N =
`altSerial`), shown paired on the Serials tab — no new node, `altSerial` was already in the
rules. **v2.123**: the Activity tab's **"Visit Reports" view is renamed "Reports"** and made
extensible — reports carry a `reportType` (visit / remote_support / flight_test / test_flight
/ other; the rule allows any slug so a new kind is code-only) and attendees a `mode`
(present/remote); the **Operational History panel was removed** (each ops period now edits
inline from its Activities-repository row via a new `opsKey`); and the **opened report was
redesigned** — type banner, summary at the top, on-aircraft/remote people badges, a
collapsible dossier with a **Flightradar24 link** and a derived **IFE row** (A321XLR =
Panasonic Astrova via `IFE_BY_TYPE`), Work Carried Out as a table, and a hardened print
sheet. Read CHANGELOG v2.122–v2.123 and the `/avr`, `/units` data-model entries before
touching. ⚠️ IFE (entertainment, derived by type) is distinct from IFC (connectivity, the
`/fleet system` + `/fleetSpecs` fields below).

**v2.117.0–v2.121.0 (2026-09-10): the Activity tab was reborn.** It is no longer
the aircraft-first maintenance two-pane; it is the **activity repository + Aircraft Visit
Reports (AVR)**, and it is now **public** (published reports readable by the airline). New
node **`/avr`**, new field **`/activities/{id}/visitId`**, new `/fleetSpecs` fields
**`ifcPrevious` / `ifcNote`**, and a new Fleet column **Prev. IFC** (which added a third
`/fleetSpecs` write path to `commitFleetChanges`). A visit report carries a full **aircraft
dossier** (specs, connectivity, installed serials incl. removed units, MODMAN) and an
auto-generated bullet summary, and prints to PDF. Read **§4 Activity**, the `/avr` and
`/activities` data-model entries, CHANGELOG v2.117–v2.121, and the memory note
`activity-avr-redesign-v2117` before touching. ⚠️ **This is IFC (In-Flight Connectivity),
not IFE** — the current IFC system is the `/fleet` `system` field; `ifcPrevious` is the
system removed in the mod (ASO: Taqnia). Between v2.101 and this: v2.104–v2.116 (Satcom/
Timeline fixes, calendar strip) — see CHANGELOG.

**Open now:** the user is to enter ASO's `ifcPrevious` = `Taqnia` and `ifcNote` =
"Taqnia IFC system de-modified and Eclipse IFC system installed (STS, Jeddah)"; and two
open questions — whether to add a dedicated **Modified-by / vendor** field (STS), and
whether **Prev. IFC** belongs in the Retrofit column group (where it is) or Connectivity.

**Before that — v2.101.0 (2026-09-06).** Two Fleet-page sessions on top of everything below:
- **v2.100.0 — Fleet filter bar rebuilt into a "logical bar":** quick pills **All / Active
  / AOG**, each with a live count bullet; a **Type** dropdown with per-type counts; and one
  **"Filters"** dropdown grouping the least-used axes (Fit / Status / Operational / SSID).
  Typing bypasses filters. Systems widened (`Rave`→`HBC+` default, plus GX / Inmarsat /
  Viasat / Thales / SITA). Activation-date age pill wraps to its own line. See *Filter bar*.
- **v2.101.0 — operational state:** the **AOG pill now means EVERY out-of-service
  aircraft** (hidden `opsout` axis, not just the `aog` state); a **"Returned on"** date
  field fixes a bug where returning to service always stamped today (see *Operational
  state*); and the **Activity tab has an editable Operational History** section — ops /
  opsLog periods edited in place through a modal, still the single source (see *4.
  Activity*). ASAD's 23-Aug AOG `until` was data-fixed 06→05-Sep.

This session took the app **v2.87.0 → v2.93.0**. Everything below is detail; these
are the things that change how you work on it.

**The full Saudia roster was imported — the fleet is now 105 airframes, and a new
`/fleetSpecs` node holds airframe reference data (v2.89.0–v2.93.0, 2026-09-03/04).**
At the user's instruction, across four then one then three JSON files (in `~/Downloads`).
**Merge, never overwrite** — every existing `/fleet` and `/aircraft` record was left
untouched (`database:update` merges, each verified against a pre-write backup). New
airframes were added to `/fleet` with `{type}` only — **no `fit`, no `fleetStatus`** —
which is now a first-class "in scope but not in the WiFi programme" state: `setFleetRoster`
and `fleetStatusOf` no longer coerce absent → `retrofit`/`Active`, the Fit column shows a
muted **NOT STARTED** (`fitview: 'none'`), and **`programmeFleet()`** (a `fit` on record)
is the WiFi-programme scope that `projectScope` and the Fleet/Overview counts use — NOT
`fleetRoster.length` (the whole roster). All `HZ-ASB_` tails are **A321XLR** (the simple
stored type; true variant `A321-253NY` lives in `/fleetSpecs`); only ASBA/ASBB are
`linefit`, ASBC–ASBH are undelivered NOT STARTED. The **Fleet page** gained: a default
**newest-first** sort (Activation Date, undated last via a `'00000000'` sentinel), an
**Aircraft Age** column (delivery MMM-YY + a day-accurate age pill, read from
`/fleetSpecs.deliveryDate`, stored `DD-Mon-YYYY`), a **search box**, an **All** quick pill
(clears the Fit filter → whole roster sorted by Aircraft Age newest-first), and the
Software-tab **`.th-order` "Newest first"** header note under whichever column is the code
default sort. `/fleetSpecs` is loaded by the initial fetch and the low-traffic poll
(`fleetSpecsLive`); it is on all four backup/restore/verify lists. ⚠️ The pre-import
delivery dates were placeholders and years off — they were replaced with precise ones
(v2.93.0). ⚠️ `HZ-ASF` was corrected `A321-211` → `A320-214` (it is one of the 7 A320
ASA–ASG).

**The Overview timeline moved onto the shared filter component, gained search, a
Reset button and a focused view (v2.86.0–v2.87.0, 2026-09-03).** At the user's
instruction. The bespoke `.tl-controls` twin (pills + a 4-step shed + the
`timelineKindFilter`/`setTimelineKind`/`applyTimelineKindFromBar`/`renderTimelineKindPills`
machinery) is **gone** — the control row is now `.fb-filters[data-bar="timeline"]`
like every table tab: **quick pills Software · Hardware · Media**, a `Show` dropdown
holding all kinds (Activation, **Maintenance** — new filter — and Operational), and a
**free-text search** over the model. **Focused view:** a kind or search on the Overview
hides the global KPI widgets and the Pinned banner and scrolls to the Timeline, so only
the result shows; Reset brings them back. **A project-wide Reset pattern** landed too:
`.icon-btn`/`.reset-btn` sheds `↺ Reset` to a `↺` circle below 700px, on every tab —
see *Filter bar → The Reset / icon-button pattern* and *1. Overview*. ⚠️ Two traps in
those sections: a model-filtered bar's search must guard its own focus (renderTimeline
skips `fbRender` while the box is focused), and the focus scroll fires only once on the
default→focused transition.

**The Media tab filter bar was reworked, and the July widget dropped (v2.85.0–.1,
2026-09-03).** At the user's instruction. The bar is now **Type · Status · Current ·
Old · Cycle · Search**: the **Month dropdown (`cycle`) was removed**, a **free-text
search** was added (tail + media part number/source string + month, via a new per-row
`data-search`), and two **Current / Old quick pills** were added on a hidden `age` axis.
**Current = the latest running cycle; Old = everything else** (previous, older, Light
Media and No Media — the two pills partition the fleet). The **widget strip now starts
at August 2026** (`MEDIA_WIDGET_MIN_CYCLE = '0826'` gates the dated cards; July and
earlier keep their loads, counts and rows but lose their widget), and the **No Media
card lost its `N loaded` pill** (`card()` gained a `hideTotal` flag). Two reusable
additions to the shared filter component came out of this — see *Filter bar*: **`hidden`
filters** (match rows, render no trigger, stay out of the mobile sheet) and
**`quickAfter`** (interleave the quick pills after a named dropdown instead of first).

**The Modem and Schedule tabs were removed (v2.82.0, 2026-09-02).** At the user's
instruction: Satcom (the `/modmans` register) is the single reference for modem
commissioning, so the Modem tab was a failed experiment, and the forward-looking
Schedule was no longer needed. Removed: both tab buttons and panels, every modem-only
and schedule-only function (~40), the modem `FILTER_BARS` entry, the `/schedule` live
stream and its per-minute countdown timer, and all their CSS. **The `/schedule` node
was deleted** (backed up first) along with its rules and its entry in
`backup.sh`/`restore.sh`/`verify-deployment.sh`. **Modem DATA was kept**:
`/aircraft/{tail}/modem`, the MODMAN fields in `/units`, the `/modmans` node, and the
`modem` rules block (declared and inert, like `se4`). Satcom is untouched — it still
uses the shared `modemIdHTML()`, the IPHO badge CSS, and `publishGroupHeadHeight()`.

**Software tab is software-only now (v2.81.0).** At the user's instruction (2026-09-01)
the Software tab was reshaped to track only the retrofit active fleet's software: the
**IPHO Mode and SES Migration columns and their filters were removed** (with the dead
`sesMigrationValue()` and `row.dataset.ipho/.ses`); the **HBC+ table was pulled off**
this tab for a future dedicated page — `populateHbcTable()`/`hbcFleet()` and the
`#hbcTable` CSS are **kept**, the `/fleet` linefit data is untouched; **OTA Patch Date
was renamed OTA PATCH#2** (label only); and a **free-text search box** was added
(registration + software version + type + location, via `row.dataset.search`). ⚠️ IPHO
stays editable on the Satcom tab, but **`mg101Status` (SES/MG101) now has no
editor anywhere** — the data is intact, awaiting a home on a future modem/SES page. The
table is nine columns now (was eleven). Read the Software tab section before touching.

**Quick pills are single-select now, everywhere (v2.79.0).** The one change that reaches
beyond Satcom: a quick pill no longer toggles its value into the set additively — a click
shows ONLY that value, replacing whatever its axis held (per-axis: Active↔Spare↔Removed
replace each other), and re-clicking the lit pill clears its axis. Pills on *different*
axes still combine (Active + To-Do, Active + Global). `fbQuickToggle` is the whole change;
the dropdowns (`fbPick`) are untouched and remain the place for multi-select within an
axis. Read *Filter bar → Quick pills* before touching any bar's pills.

**Satcom: IPHO moved into the Commissioning box, and To-Do broadened (v2.79.0).** IPHO
Mode was renamed **IPHO** and folded into the **Commissioning Status** box as its leftmost
column, which now spans three (IPHO · Taurus · Hughes) — header/border only, no body cell
reordered, so every `data-col` is unchanged. The Commissioning `comm` axis now reads
**To-Do** when either antenna is To-Do **OR** the aircraft has IPHO Disabled, so a
fully-commissioned box with IPHO still off surfaces under To-Do; both the pill and the
dropdown pick this up (one `rowValue`). ⚠️ **Still open:** Satcom is to become the single
source of truth for IPHO. The **Software IPHO control was removed on 2026-09-01** (v2.81.0)
and the **whole Modem tab on 2026-09-02** (v2.82.0), so Satcom now owns IPHO. Read the
Satcom tab section before touching.

**Satcom Removal Date, filter bar and IPHO Mode (v2.77.2–v2.78.0).** Three Satcom changes:
(1) **Removal Date** moved to the front of MODMAN Details, between Install and Eclipse S/N,
head wrapping to two lines. (2) **Filter bar reworked** — quick pills are now Active/Spare/
Removed/To-Do; the two per-antenna commissioning filters collapsed into one combined
**Commissioning** dropdown (To-Do/Done, derived). (3) **IPHO Mode column** added, showing
the aircraft's existing top-level `iphoStatus` (same field as Software/Modem — not new),
editable from Satcom via a **cross-entity write to `/aircraft`**, with a grey N/A for
linefit/not-yet-active/off-wing rows and an IPHO dropdown filter. ⚠️ **User direction:**
Satcom becomes the single source of truth for IPHO — the **Software IPHO control was
removed on 2026-09-01** (v2.81.0) and the **Modem tab on 2026-09-02** (v2.82.0). Read
the Satcom tab section before touching.

**Satcom now tracks commissioning (v2.77).** The old Comments column is gone; in its place
a boxed **Commissioning Status** double column (Taurus · Hughes), each a tiny Done/To-Do
pill editable in place, backed by two new `/modmans` fields `commTaurus`/`commHughes`
(`done|todo`, allowlisted in the rules). Spare/removed boxes derive a static grey **N/A**
(commissioning does not apply off-wing) and cannot be edited; `na` is never stored. Widgets
are one row (Active/Spare/Removed + Taurus/Hughes Comm.), and a **TID ↔ Chassis-ID mismatch
check** flags rows where Taurus-New TID and the Hughes Chassis ID disagree. Read the Satcom
tab section before touching it.

**There is now an eleventh tab — 📡 Satcom, the MODMAN register — on a new `/modmans`
node.** It is modelled on the 4G SIM register (one row per physical box: on-wing, spare,
faulty, removed) but is a DIFFERENT shape from everything else: `/modmans` is a
**dedicated, authoritative** node whose records STORE status/aircraft/dates directly,
rather than deriving them from a `/units` fitment the way SIM does. It carries fields
`/units` has no home for — two Taurus identifier sets (Old + New) and a Hughes MAC —
which is why it earns its own node despite the project's "no duplicate nodes" rule. It
was populated once from the user's JSON (87 boxes). ⚠️ **A removal date DERIVES Removed
status** — see the Satcom tab section. Read the `/modmans` data-model entry and the tab
section before touching it.

⚠️ **A follow-on phase was chosen by the user but NOT built** (2026-08-31): **two-way
fitment sync** between Satcom dates and `/units` fitments. (An earlier chosen phase —
the Modem tab reading Kontron/Eclipse from `/modmans` — is moot now the Modem tab is
gone.) The sync is moot until install dates are entered. See *Open items*.

**Before that** the last session took the app **v2.68.1 → v2.72.0**:

**The Fleet tab now answers whether an aircraft is FLYING, not just where it is in the
WiFi programme.** `ops.state` on `/aircraft/{tail}` is a second, independent axis to
`fleetStatus` — eight values from AOG to Cabin Modification, each with a start date, an
optional reason and an optional expected return. Read *Operational state* before
touching it; the two things that surprise people are that **In Service is stored as
nothing at all** and that history lives in a *second, disjoint* node (`opsLog`) that
holds only closed periods, so the pair cannot drift.

**The Timeline gained a pinned block** above the day list, showing what is out of
service right now. **Nothing is pinned by hand** — `out: true` on the state is the whole
rule — and it deliberately ignores the kind filter, because filtering to Media must not
be able to hide two aircraft on the ground.

**Before that: sideways strips became reachable with a mouse (v2.71.0)**, the Software
tab was renamed and refiltered (v2.70.0), and the OTA Patch Date column landed
(v2.69.0). Six install dates were corrected where they post-dated their own OTA patch.

**Session-start cost is now ~1.2% of the window, not 25%.** `CLAUDE.md` is the whole
briefing; this file is a ~40,000-token reference pulled one section at a time with
`./scripts/doc.sh`, and `CHANGELOG.md` holds the release history. **Do not read this
file whole.** `./scripts/fn.sh` does the same job for `index.html`.

**The rules that cost real debugging time are tabulated in `CLAUDE.md`** — that table is
the canonical list and it grows most sessions. Read it there rather than keeping a
second copy here that drifts.

⚠️ **The most expensive habit, now three sessions running: verify in the browser, and
verify the thing the USER sees.** Three bugs shipped or nearly shipped in one session
that every diff and syntax check passed.

⚠️ **And its sharper form, learned on the Operational State work: for anything that
WRITES, verify the PATCH BODY, not the screen.** Two bugs were caught by stubbing the
network layer and reading what would have been sent — a period inheriting the previous
period's reason, and a column silently overflowing the table. Neither was visible on
screen, and both would have shipped.

⚠️ **Before concluding data is gone, `curl` the node.** A save that redraws from a stale
local store looks exactly like data loss, and never is.

**Current live figures**: don't trust this line — `./scripts/resume.sh` reads them fresh
at every session start, because the user edits constantly. As of 2026-08-30 it was 44
aircraft (42 Active, 2 In Retrofit), 42 retrofit + 2 linefit, 2 aircraft AOG, 40 media
load records and 106 units.

---

## What this is

A single-file HTML dashboard for Saudia's wireless IFEC fleet: software
(middleware) loading, monthly media loading, and the fleet roster itself.
Hosted free on GitHub Pages, live-synced via Firebase
Realtime Database so the whole team sees the same data instantly.

- **Live site:** https://rizwanmujawar26.github.io/saudia-fleet-dashboard/
- **GitHub repo:** https://github.com/rizwanmujawar26/saudia-fleet-dashboard (public)
- **Local path:** `/Users/rizwanmujawar/Downloads/saudia-fleet-dashboard/index.html`
- **Firebase project:** `saudia-fleet-dashboard` (Realtime Database, us-central1)
  DB URL: `https://saudia-fleet-dashboard-default-rtdb.firebaseio.com`
- Single file, ~7,700 lines, vanilla HTML/CSS/JS. No build step, no framework,
  and **no external scripts at all** — nothing to fetch from a CDN.
- **There is no build, lint or type tooling, deliberately.** The checks that do
  exist are in *Local dev workflow* below. Don't add a toolchain unasked.

`gh` CLI and `firebase` CLI (via `npx firebase-tools`) are already authenticated
on this Mac — no login needed to keep working.

Live data (read from the database **2026-08-25**, verified at session close):

- **44 aircraft** — 42 Active, 2 In Retrofit (ASD, ASO). AQB was activated 24-Aug-2026
- Of the 42 Active: **40 retrofit + 2 linefit** (ASBA/ASBB, the A321XLR HBC+ pair)
- **40 is the Software and Media denominator.** 38 on Middleware 2.1.0 — behind:
  **AS59, AS76** (2.0.0) — and 35 on the August 2026 media cycle
- `activatedDate` set on **42** — every aircraft except the two in retrofit
- 11 activities, 1 hardware record, **67 units**, 1 allowlisted editor
- Of the 67 units, **53 are SIM cards**: 39 Active, 1 Fault, 5 Spare, 8 Removed.
  Roaming: 10 Global, 40 Local, 3 unset

⚠️ **These numbers move constantly — the user edits live.** Never quote them back as
fact; re-read the node. They are here to tell you the shape of the data, not its
current value.

`/hardware` is still lightly populated — a Hardware fitment reading "no record" is a
gap in the record, not a fault. The **SIM register is now the best-populated part of
`/units`**; the other LRUs' serials are still the main data-entry job outstanding.

---

## Security model

**Public read, authenticated write — except the serial registers.** Anyone can view; only a signed-in
account listed under `/editors/{uid}` can change data. Since v2.245.0 **`/units` and `/modmans` need a signed-in
reader** (an editor, or a read-only account in `/viewers/{uid}`, managed like `/editors`) — and since v2.246.0 so does
`/aircraftModem` (legacy Taurus/Hughes IDs, moved off `/aircraft`), and since v2.249.0 `/assets` and
`/mediaCycleDisks` (frozen media-disk lists, moved off `/mediaCycles`). They carry every serial,
MAC/ESN/Chassis ID, Taurus ID and SIM ICCID. The page reads them through `nodeReadUrl()` (adds `?auth=`, null when
signed out) and shows a 🔒 notice on Hardware. ⚠️ A new read of either node MUST go through it and check `res.ok` —
an anonymous 401 body stored as data becomes a fake record. ⚠️ Lock changes deploy **page first, then rules**, or
signed-in users see empty registers. Add a viewer:
`firebase database:update /viewers --project saudia-fleet-dashboard --data '{"<uid>": true}'`.

**Change Log (v2.247.0).** Every write the page makes is logged to the append-only `/audit` node by one
`window.fetch` hook (who, server time, before → after), viewable from the status bar's **Changes** button, with Undo for
editors. ⚠️ A write that bypasses `fetch` (or the page entirely) is not logged — keep new writes on `fetch`/`fetchWithTimeout`. The check lives in the database
rules, so bypassing the UI with a raw REST call gains nothing. (The original
gate was a shared PIN checked in JavaScript — bypassable with one REST call —
which is why it was replaced.)

Auth is **REST, not the SDK**: `identitytoolkit.googleapis.com` for sign-in,
`securetoken.googleapis.com` for refresh, keeping the page a single file.
Tokens live in `sessionStorage` (closing the tab signs you out) and refresh a
minute before expiry. Writes carry `?auth=<idToken>`.

`FIREBASE_API_KEY` is embedded in the page on purpose — Firebase web API keys
are public client config that identify the project, not secrets. The rules
grant access.

`canEdit()` shapes the UI only. The rules decide; tampering with it client-side
still earns `Permission denied` (verified).

Manage the editor allowlist from the CLI (uid from Firebase Console →
Authentication → Users):

```bash
firebase database:update /editors --project saudia-fleet-dashboard --data '{"<uid>": true}'
```

Admin changes that skip auth entirely still work via `firebase database:update`,
since the CLI is admin-authenticated.

---

## Data model

Everything is validated in `database.rules.json`; `$other` is `false` at every
level, so **an unknown field is rejected outright** — adding a field means
adding it to the rules first.

### `/fleet/{tail}` — the roster, single source of truth for which aircraft exist

| field | values |
|---|---|
| `type` | e.g. `A320-214`, `A321XLR`. ⚠️ **Never contains a space** — see *Conventions*. Stored, so a rename means the three hardcoded spots (`TYPE_SHORT_LABEL`, `TYPE_PILL_COLORS`, the `aircraftStatic` fallback) |
| `delivered` | `false`, **or absent** (v2.99.0). `false` = a **Future** / undelivered airframe (still with the manufacturer). Absent = delivered. A Future aircraft shows a FUTURE badge in the Operational column, is isolated by the "Future Aircraft" Operational filter, and is **excluded from every count** — it carries no `fit` (so `programmeFleet()` skips it) and no status; `opsOutFleet()` also guards `delivered !== false`. ⚠️ Invariant: a Future aircraft must never have a `fit` or `fleetStatus` or it re-enters the counts — the Edit modal refuses that save. |
| `regUnknown` | `true`, **or absent** (v2.99.0). The registration is an auto placeholder (`nextPlaceholderKey`, e.g. `XLR01`) for a Future tail not yet known — the cell renders **UNKNOWN** with no FR24 link. Cleared when the Edit modal re-keys the record to the real tail. |
| `fit` | `retrofit` \| `linefit` (ASBA, ASBB), **or absent**. How WiFi got onto the airframe, not where it is in the programme — an aircraft can be `fit: retrofit` *and* `fleetStatus: In Retrofit`. **Absent = not fitted** (the 55 imported airframes, v2.89.0). ⚠️ **`fit` stays `retrofit`/`linefit` ONLY** — `programmeFleet()`/`projectScope()` count "a `fit` on record", so overloading it with scope/status values would corrupt every scope figure. Scope and In-Retrofit are separate fields (below). |
| `scope` | `in` \| `no`, **or absent** (v2.98.0). Whether the airframe *will* get connectivity. Surfaces in the **Fit column** for not-yet-fitted aircraft only — a fitted one reads Retrofit/Linefit and is self-evidently in scope. `fitview` precedence: `In Retrofit` (status) → `retrofit`/`linefit` (fit) → `no-scope`/`in-scope` (scope) → `none` (Not Started). Editable via the single Fit dropdown, which maps the pick back to fit/scope/fleetStatus in `handleFleetEdit`. |
| `system` | `Eclipse` \| `HBC+` \| `GX` \| `Inmarsat` \| `Viasat` \| `Thales` \| `SITA`, **or absent** (v2.98.0; list widened + `Rave`→`HBC+` v2.101.0). Connectivity hardware / service line. Read-only cell **derives** the default from `fit` when unset (`systemDefault()`: retrofit→Eclipse, linefit→HBC+); an explicit value overrides. Badge class is `sys-${sysSlug(name)}` — `sysSlug` drops non-alphanumerics so `HBC+`→`sys-hbc` (a valid selector). Shown in the Connectivity column group. `FLEET_SYSTEMS` is the one list; the Edit modal's opts derive from it. |
| `fleetStatus` | **Connectivity journey phase** (v2.222/2.223) — retrofit `Power OFF` → `Power ON` → `Software Loading` → `Commissioned` → `Commercial`; linefit `Delivered` → `Commissioned` → `Commercial`; **or absent** (not started). Exact strings in `FLEET_STATUSES`; rules accept only these. Legacy Active/In Retrofit read through `normFleetStatus`. Never compare the string — use `isCommercial` / `isSystemOn` / `isRetrofitPhase` / `isPreService` / `inProgramme` (see *Fleet status*) |
| `config` | cabin/IFE **configuration code** (`32U`, `32N`, `321`, `323`, `324`, `33R`, `333`, `33D`, …), **or absent** (v2.126.0). Points at a `/configs/{code}` record — the aircraft's IFE class. `setFleetRoster` carries it into `aircraftData`, and `ifeSystemOf(a)` reads `configsLive[a.config]`. |
| `comments` | free text |

⚠️ The roster holds **every airframe** (~100+, the count moves as the user edits), but
only those with a `fit` are the WiFi programme. `fleetRoster.length` is the whole roster
(Fleet page); `programmeFleet()` / `projectScope()` is the programme. Do not use
`fleetRoster.length` as a scope figure.

⚠️ **`station` (base JED/RUH) was removed in v2.99.0** — the field, its Add-dialog
select, the Maintenance card row, the `aircraftLocationOf` fallback, the roster mapping,
and the rule are all gone, and the stored values were cleared. Don't reintroduce it; the
Overview Jeddah/Riyadh completion widgets never used it (they key off
`completionLocation`).

**Editing the whole record:** the Fleet page's ✎ button (edit mode, beside 🗑) opens a
per-aircraft modal — `openAircraftEditor(id)` — that exposes **every** field across
`/fleet`, `/aircraft` and `/fleetSpecs`, editable, in sections (spec built lazily in
`acEditSections()`). Changing the **Registration** re-keys the record (`rekeyAircraft`:
PATCH edits onto the old id, copy rules-filtered records via the `AC_MOVE_*` whitelists —
which drop `regUnknown`/`station`/`pinHash` — to the new tail, delete the old) — the way
an UNKNOWN placeholder is promoted to its real tail. `pinHash` is never shown. Saves use
**deep-path leaves** (`ops/state`, `modem/taurus/mgId`) — never a group path beside a
leaf. `saveAircraftEditor` / `collectAcEdit` / `acReloadInto`.

### `/configs/{code}` — the configuration register (v2.126.0)

The **second reference database** (the first being `/fleet`). One record per cabin/IFE
**configuration code**, each heading a whole class of aircraft that reference it by
`/fleet/{tail}/config`. So an IFE fact is stored once per class, not per tail.

| field | values |
|---|---|
| key | the config code — `32U`, `32N`, `321`, `323`, `324`, `33R`, `333`, `33D` (Airbus so far; Boeing `773`/`789`/`781`… join here later, no structural change) |
| `manufacturer` | `Airbus` \| `Boeing` |
| `family` | `A320`, `A321`, `A330`, … |
| `model` | `A320-214`, `A321-251NX`, `A330-343`, … |
| `ifeSupplier` | `Panasonic` \| `Thales` |
| `ifeSystem` | `eX1`, `eX0`, `NeXT`, `Astrova`, `i5000`, `Avant`, … |

- **8 Airbus configs**, imported v2.126.0 from a per-aircraft file (97 aircraft) — see the
  reconciliation in that commit. The 2 tails missing from the source (**ASAP**, **ASAQ**,
  A321-251NX) were set to config `323`.
- Low-traffic node: fetched in the initial `Promise.all`, re-read by the low-traffic poll,
  seeded in the poll snapshot. Public read, editor write; validated fields + `$other:false`.
- `ifeSystemOf(a)` derives IFE as `"{ifeSupplier} {ifeSystem}"` from `configsLive[a.config]`,
  falling back to the legacy `IFE_BY_TYPE` map (only `A321XLR`) when an aircraft has no config.
- **Scope so far is data + derivation only** — no Configurations editing UI yet.

⚠️ It is a **node**, so it needed the [four edits](#) — rules, `backup.sh`, `restore.sh`,
`verify-deployment.sh` — plus the page wiring above.

### `/fleetSpecs/{tail}` — airframe reference data (captured, not yet shown)

Imported with the fleet (v2.89.0) and now **rendered in the AVR aircraft dossier**
(v2.119). `manufacturer`, `family` (e.g. `A320`), `variant` (e.g. `A320-214`),
`engineMfr`, `engineModel`, `engineQty` (num), `seatConfig`, `seatBusiness`/`seatEconomy`/
`seatTotal` (num — shown readable as "Business 20 · Economy 145 · Total 165"),
`deliveryDate`, `msn`, `remark`, and (v2.121) **`ifcPrevious`** + **`ifcNote`** — the
In-Flight **Connectivity** system removed in the mod (e.g. Taqnia) and a mod note. NB
this is IFC, not IFE: the *current* IFC system is the `/fleet` `system` field, not a
spec field. `ifcPrevious` is editable inline via the Fleet **Prev. IFC** column (writes
`/fleetSpecs` — the third bucket in `commitFleetChanges`); `ifcNote` via the ✎ modal.
Null source fields were omitted, not stored as null. It is a **node**, so it is on the
four backup/restore/verify lists.

⚠️ **`deliveryDate` is now day-level `DD-Mon-YYYY`** for 99 of 105 tails (verified live
2026-09-05 — the earlier "month-year e.g. `May 2012`" note was stale). `parseDeliveryDate`
still handles both forms; the Fleet **Delivery** column renders full `dd-mmm-yyyy` via
`deliveryLong()`, falling back to `Mon-YYYY` only for a legacy month-only value. This is
the "curl the node before trusting a doc figure" rule in the flesh.

**`deliveryFlight` (v2.204.0)** — a linefit's factory ferry flight, drawn on the AVR
where a retrofit draws its mod window (`deliveryFlightHTML`): `{ flight, callsign,
date (DD-Mon-YYYY, departure day UTC), dep (HH:MM UTC — the FR24 playback's FIRST track
point, on the ground), durMin (FR24 "actual flight time"), from/fromIata, to/toIata,
distanceKm, fr24Id (the playback hash → fr24Url(tail)#id) }`. **Arrival is derived**
(dep + durMin, `+1` past midnight UTC), never stored. Has its own `.validate` block with
`$other: false`. Seeded for ASBA (SV9010, 24-May), ASBB (SV9016, 02-Jul) and ASBE (SV9020,
21-Sep), all TLS→JED — dates confirmed by the user 2026-09-29. **No editor UI** — a new
linefit delivery is written by hand (FR24's free tier keeps only 7 days, so the details
come from the user's playback screenshots). Kept on re-key (`AC_MOVE_SPEC`).

### `/flights/{id}` — special flights (v2.210.0)

`{ tail, kind (delivery|test|vip|ferry|other), flight, callsign, date (DD-Mon-YYYY, UTC departure day), dep (HH:MM
UTC), durMin, from, fromIata, to, toIata, distanceKm, fr24Id, note, loggedAt, loggedBy }`. Written by the
Maintenance ＋ Add → **✈️ Add Flight** form (`openFlightEditor` / `saveFlight`, whole-record PUT, `$other: false`).
Polled and in the initial fetch. Arrival is derived (`flightPhaseOf`: scheduled → enroute → landed). Drives the
**Flight** Timeline kind and the Home **Live Activity** bar (`renderLiveActivity`, only while enroute).
`deliveryFlightOf(tail)` prefers a `kind: delivery` record here over `/fleetSpecs/{tail}/deliveryFlight`, which is
superseded but kept (not deleted). Seeded 2026-10-05 with ASBA/ASBB/ASBE/ASBC.

**Form (v2.225).** Kind chips (`fltSetKind`, default `connected`); type-to-search aircraft (`fltBindAircraft`,
hidden `#fltTail`); callsign auto SV#### → SVA#### until typed over (`data-auto`); DEPARTURE / ARRIVAL cards
(city + IATA + date + time) — arrival date optional: blank = same day, or +1 when the time is earlier
(`fltReadTimes`); airports from `fltAirportIndex()` (built-ins + every `/flights` record, most used first, ties
JED·RUH·DXB·TLS) feed a datalist + four quick chips; `FLT_COORDS` gives an auto great-circle distance
(`fltGreatCircle`) — add a line there for a new airport; live summary strip (`fltRefresh`). Known cities are
saved in canonical spelling. **Stored shape unchanged** (date + dep + durMin).

### `/aircraft/{tail}` — per-aircraft state

| field | values |
|---|---|
| `swVersion` | semver, e.g. `2.0.0` / `2.1.0` |
| `completionLocation` | `Jeddah` \| `Riyadh` |
| `completionDate` | `DD-Mon-YYYY` |
| `otaPatchUTC` | full ISO stamp, `2026-08-17T14:56:00Z`. When the over-the-air patch that follows the middleware load reached the aircraft. **Absent = not patched** |
| `iphoStatus` | `completed` |
| `mg101Status` | `provisioned` \| `done` |
| `beamcfgStatus` | `pending` \| `done` (linefit pair only). Set to `done` automatically when an `sbcConfig` is recorded from the report form |
| `fls6Version` / `fls6Date` | HBC+ only (v2.201.0) — FLS6 software version (≤40) + `DD-Mon-YYYY` loaded |
| `sbcConfig` / `sbcConfigDate` | HBC+ only — SBC config version (e.g. `BEAMCFG_MOD3_NSG_A.13`) + date |
| `localConfig` / `localConfigDate` | HBC+ only — Local config version + date |
| `note` | Software-page comment |
| `media` | `{ mediaCycle, mediaDisplay, mediaSource, loadedDateUTC, comments }` |
| `maintenance` | `{ open, reason, flaggedAt }` — see the Maintenance tab |
| `retrofitLocation` | free text ≤ 60: where the equipment was installed (Jeddah, Malta, Airbus…). Labelled **Install Site** on both the Fleet column and the Activity profile — the field name is historical, the label covers linefit too |
| `retrofitStart` / `retrofitEnd` | `DD-Mon-YYYY` — the grounding window for that modification. **Stored but given no column**; they surface as the Location cell's tooltip |
| `wifiVisibility` | `public` \| `hidden` |
| `activatedDate` | `DD-Mon-YYYY` |
| `simRoaming` | `active` \| `inactive` — the SIM subscription, not the card |
| `ops` | `{ state, since, reason, expectedReturn }` — the CURRENT out-of-service period. **Absent = In Service.** See *Operational state* |
| `opsLog` | `{ [periodKey]: { state, since, until, reason } }` — CLOSED periods only, written once when a period ends |
| `modem` | `{ taurus: {commissionedDate, mgId, tid, se4, se2c, notes}, hughes: {commissionedDate, chassisId, esn, notes} }` — **both** modems. Data retained; the Modem tab that edited it was removed 2026-09-02 (v2.82.0), rules kept declared and inert |
| `ugoVersion` | e.g. `6.3.1`. **Absent = not installed** |
| `tilesVersion` | e.g. `2.0`. **Absent = not installed** |

`ugoVersion` and `tilesVersion` are shown on the **Media** tab but stored at the top
level, *not* under `media`: clearing an aircraft's media writes `media: null`, which
would take them with it every time. They are software on the aircraft, not a property
of one month's load. `UGO_LATEST` / `TILES_LATEST` in the page decide the badge —
green on the latest build, amber when behind, and *Not installed* when the field is
absent, which is the state to leave an aircraft in when it has no tiles at all.

Fleet-wide as of 2026-08-23: `wifiVisibility` is `public` on all 44 aircraft except
**AQA, AQJ and AS51**, which are `hidden`.

`retrofitLocation` is `Jeddah` on the 37 retrofit aircraft done at base, `Airbus` on
the linefit pair, and five outstation: **AS60 Malta, AS59 Jordan, AS67 Qatar,
AS61 Qatar, AQL Malta** — those five also carry `retrofitStart`/`retrofitEnd`.
Start/end dates for the Jeddah aircraft are still to come.

**`LOCATION_FLAGS` maps a location to its flag**, so the cell needs only one word —
never "Doha, Qatar". Unlisted locations still render, with a 📍. **`LOCATION_HOME`
decides what is unremarkable**, and is a Saudi base only. Everything else — an
outstation MRO *and* the `Airbus` line — reads bold amber via `isOutstation()`, because
neither happened at base. `ksa` is kept as a synonym so that value still resolves.
The Location column also sorts away-first, so the exceptions group instead of
scattering alphabetically among 37 Jeddahs.

`retrofitLocation`, `wifiVisibility`, `activatedDate` and `simRoaming` are stored
at the **top level**, deliberately *not* under `maintenance` — clearing a flag
writes `maintenance: null`, which would take them with it every time an aircraft
was marked serviceable. `activatedDate` is editable on **both** the Maintenance
profile and the Fleet page's Activation Date column; a Fleet save therefore writes
roster fields to `/fleet` and this one to `/aircraft`.

`retrofitLocation` is not `completionLocation`. Completion is where the *software*
load finished and is constrained to Jeddah/Riyadh; retrofit location is where the
physical installation happened and can be any MRO anywhere. If those ever turn out
to mean the same thing operationally, collapse them — do not keep both in sync.

`media.comments` is deliberately separate from `note` so editing one cannot
clobber the other.

**HBC+ software (v2.201.0).** For an HBC+ / linefit tail (`isHbcAircraft`) Middleware,
OTA patches, Media, UGO/Tiles and SIM do not apply. (v2.226: readers go through `hbcSoftwareOf`, which also
takes the latest matching `software_update` activity.) Its software is FLS6 + SBC config +
Local config, normally set from the **AVR form's HBC+ Software block** (`#avrHbcWrap`,
`AVR_HBC_FIELDS`): prefilled from `/aircraft`, only CHANGED values are PATCHed, dated the
visit end. The Fleet ✎ editor carries the same six fields for corrections.

### `/editors/{uid}` — allowlist, readable only by that uid, never client-writable

### `/activities/{id}` — what was actually done to an aircraft

`aircraft`, `date` (DD-Mon-YYYY), `location` (free text), `category`, `title`,
`task`, `outcome`, `notes`, `loggedAt`, **`visitId`** (v2.117 — the AVR this activity
belongs to, or absent; a report DERIVES its members by matching it, so nothing is stored
twice), and a `details` sub-object whose fields depend on the category
(`partReplaced`/`partNumber`/`oldPart`/`newPart` plus `removalReason`, `shopStatus`,
`shopRef`, `shopFinding`; `softwareName`/`version`; `modemType`/`commissioningResult`).

`details.recordType` is `baseline` on records written by **Record Installed
Serials** and absent on everything else. It marks the record as *inventory* — a
statement of what is fitted — rather than a day's work, and that is the only
thing that keeps a few hundred of them off the Timeline. `isBaselineRecord()` is
the one place it is read.

A hardware record is the whole life-event of a unit: what came off, what went on,
why, and — filled in later — what the shop found. The Hardware tab reads all of it.

`category` is one of `hardware_rr`, `software_update`, `modem_commissioning`,
`troubleshooting`, `maintenance`, `configuration`, `inspection`, `modification`,
`other`. **`ACTIVITY_CATEGORIES` in the page is the one definition** — it carries
the label and the Timeline kind together, so adding a category is one line there
plus the regex in the rules.

This is the only record of maintenance work. The aircraft history reads it and
the Timeline derives from it — there is no Timeline collection and nothing is
entered twice.

### `/avr/{id}` — Aircraft Visit Reports (v2.117)

The grouping layer above `/activities`, read by the Activity tab's **Reports** view
(renamed from "Visit Reports" in v2.123). Holds only **visit-level** facts; the report's
work list is DERIVED (see *§4 Activity*). On all four node lists (rules + backup/restore/verify).

| field | notes |
|---|---|
| `aircraft` | bare tail |
| `ref` | `AVR-<TAIL>-<YEAR>-<nnn>`, auto (`avrNextRef` = max suffix + 1 for that tail+year) |
| `dateStart` / `dateEnd` | `DD-Mon-YYYY`; equal = single day. The report auto-includes the tail's derived Timeline events **within this window** |
| `reportType` (v2.123) | what KIND of report — `visit` \| `remote_support` \| `flight_test` \| `test_flight` \| `other`; default `visit`. **The rule validates any lowercase slug** (`/^[a-z_]{2,30}$/`), so a new kind is one line in the `REPORT_TYPES` const and needs **no rules change**. Shown as a header badge + banner |
| `mode` | `on_site` \| `remote` \| `ota` \| `monitoring` — how WE engaged (the coloured chip). Distinct from `reportType` and from each attendee's `mode` |
| `location`, `locArea`, `locHangar`, `bay` (v2.132) | The location HIERARCHY: `location` = airport (free text, e.g. Jeddah); `locArea` = `line`\|`hangar`; `locHangar` = `old`\|`new` (only when hangar); `bay` = the stand/bay text (reused). `avrPlaceDetail()`/`avrLocationFull()` compose the label ("Jeddah — New Hangar H5"). Legacy `hangar` (`inside`\|`outside`\|`na`) is still read as a fallback but no longer written; its rule is kept for old records |
| `pins` (v2.132) | map `{ <repoEntryKey>: true }` — auto-generated (derived) Activities rows explicitly added to this report. Unioned into `avrReportMembers` even outside the date window. Rule: `pins/$k` must be boolean. A whole-record PUT carries `existing.pins` forward |
| `summary` | free text; "✨ Generate from activities" builds a grouped bullet list. Shown **at the top** of an opened report (v2.123) |
| `status` | `draft` \| `published` — viewers see published only; the tab is public |
| `attendees` | keyed sub-object `{ name, company, role, mode }` per person, all optional. **`mode`** (v2.123) = `present` \| `remote` — physically on the aircraft vs supporting remotely; `present` is the default and is **NOT stored** (only a non-default `remote` is written). Rendered as an on-aircraft/remote badge |
| `createdAt` / `updatedAt` | ISO stamps |

Polled with the other low-traffic nodes, so `saveAvr` **mirrors `avrLive` locally**.
Adding a field needs a rules edit first (`$other: false`) — except a new `reportType`
value, which the slug rule already allows.

⚠️ **An AVR puts ITSELF on the Timeline (v2.133.1).** `timelineActivities()` has a
`kind:'visit'` pass emitting one entry per AVR on its `dateStart` (all report types) — so
a bare Remote Support report with no logged activity is still visible. It is **derived**
(carries `avrId`; editing the report date moves it). Draft reports show only to editors;
published ones are public. The row edits via `openAvrEditor` and — being a report — carries
no add-to-report control. **`avrReportMembers` filters out `kind:'visit'`** so a report
never lists its own visit entry as a member. A Maintenance Issue can link to it
(`originVisitId`/`resolutionVisitId`).

⚠️ **IFE is derived by type, not stored.** The dossier's IFE row comes from `ifeSystemOf`
→ `IFE_BY_TYPE` (A321XLR = Panasonic Astrova as of v2.123); add a type there as confirmed.
An unmapped type omits the row. Distinct from the stored **IFC** (`/fleet system` + the
`/fleetSpecs ifcPrevious`/`ifcNote`).

### `/issues/{id}` — Maintenance Issues, the SERVICE-availability axis (v2.133)

A push-keyed top-level node (`issuesLive`). The **third axis**: the IFC/WiFi **service**
being inoperative or degraded on an aircraft that is *still flying* — independent of the
programme (`fleetStatus`) and of the airframe (`ops`/AOG). So a failed-MODMAN AS76 with
dead WiFi has an OPEN issue but **no** `ops` state — it must not read as AOG. On all four
node lists (rules + backup/restore/verify); polled with the low-traffic nodes AND in the
initial fetch, and `saveIssue` **mirrors `issuesLive` locally** (the polled-node lesson).

| field | notes |
|---|---|
| `tail` | bare registration |
| `service` | `wifi` \| `ifc` \| `both` — `ISSUE_SERVICES` |
| `impact` | `inop` (full) \| `degraded` (partial). Drives the Fleet sub-badge (INOP red / DEGRADED amber) and `svcStateForTail` (worst open: inop > degraded) |
| `severity` | `major` \| `minor` — how bad. `ISSUE_SEVERITIES` |
| `priority` | `high` \| `medium` \| `low` — how urgent; ranks the Open list (`ISSUE_PRIO_RANK`) |
| `reason` | short, e.g. "MODMAN failure"; + optional `detail` |
| `customer` | who was informed; default "Saudia" |
| `discoveredDate` | DD-Mon-YYYY — when we FOUND the fault (context; the remote-support day). **Not** the official date |
| **`informedDate`** | DD-Mon-YYYY — when the customer was told. **THIS is the OFFICIAL inoperative-from date the Display team consumes.** By design it differs from discovery (AS76: found 06-Sep, informed 07-Sep → official = 07-Sep) |
| `resolvedDate` | DD-Mon-YYYY, empty while OPEN. Setting it closes the issue. Days-down = `informedDate → resolvedDate\|today` (`issueDaysDown`) |
| `originActivityId` / `resolutionActivityId` | `/activities` ids — the investigation that opened it and the fix (e.g. MODMAN R&R) that closed it |
| `originVisitId` / `resolutionVisitId` (v2.133.1) | `/avr` ids — the link can point at a **Report** instead of an activity (e.g. the remote-support AVR that found the fault). The editor's one picker lists both (Reports + Activities, `v:`/`a:`-prefixed values → `issueParseLink`); the card chip opens a report as a PDF or the activity editor (`issueLinkChip`) |
| `resolutionNote`, `loggedAt`, `loggedBy` | free text + ISO stamp + editor email (kept across an edit) |

**Surfaces (all DERIVED, nothing stored twice):** the Activity **🔧 Maintenance** view
(`renderIssueFeed`, Open/Resolved cards); the Fleet Connectivity Status sub-badge +
**Service** filter (`row.dataset.svc`); the Timeline `kind:'service'` entries (opened on
`informedDate`, restored on `resolvedDate`), on the Overview and the Activities repo,
editable in place (✏️ → `openIssueEditor`, keyed by `issueId`). Editor:
`openIssueEditor`/`saveIssue`/`deleteIssue` (`#issueEditOverlay`). ⚠️ `$other:false` — a
new field needs its own `.validate` rule and a whole-record PUT drops blanks (they are
deleted before the write) so an empty string is never stored.

### `/units/{unitId}` — the unit register: one physical box, and its life

**This is the single source for serial numbers and fitment history.** `/hardware`
holds what is true of an equipment *type*; `/units` holds what is true of an
individual box.

| field | notes |
|---|---|
| `lruId` | catalogue id — which equipment this is |
| `serial` | the identity. Unique **within** an `lruId`; two different LRUs may share a number. For a **dual-identity box** it is the PRIMARY serial (the IFE server's **Kontron S/N**) |
| `altSerial` (v2.122) | the SECOND serial of a dual-identity box (the IFE server's **Eclipse S/N**). Surfaced only for LRUs whose catalogue entry carries `altSerialLabel` (currently the IFE server); shown/edited on the Serials tab beneath the primary, saved by `saveUnitAltSerial` (PATCH `/units/{id}`, mirrored). Any future two-serial box gets it by adding `serialLabel`/`altSerialLabel` to its LRU — no code change |
| `partNumber`, `altPartNumber`, `revision`, `modDots`, `vendor`, `notes` | per-unit attributes. **Declared in the rules; `partNumber`/`altPartNumber` still have no UI** — they are where the two IFE-server part numbers and mod dots/revisions go when there is a UI for them |
| `addedAt` | ISO stamp |
| `fitments/{id}` | `aircraft`, `position`, `state`, `condition`, `fittedDate`, `removedDate`, `removalReason`, `shopStatus`, `shopRef`, `shopFinding`, `activityId`, **`roaming`**, `notes`, `loggedAt` |

A **fitment** is one box, on one aircraft, for one period. A unit fitted twice has
two fitments, which is what makes total time on wing and change counts add up
across airframes.

**Unit lifecycle (v2.199.0) — a serial is one box for life, not one installation.**
A box removed → shop → returned serviceable → fitted again (any tail) gains a NEW
fitment on its EXISTING record; it is never a "duplicate". `unitLifecycle(u)` derives
`on_wing` · `in_shop` (last shopStatus pending/in_shop) · `serviceable` (repaired /
no_fault) · `scrapped` · `spare`. **`serialReuse(lruId, serial, opts)` is the one gate**
every install path calls (Hardware ＋Add, inline blank row, Maintenance R&R): it blocks
only *on wing on another tail*, *scrapped*, *fitted before its last removal*, or an
*alt-serial mismatch*; `historic` (both dates = backfill) skips the state checks; an
in-shop box saves with a 🟡 "update the shop report" warning. Renaming a serial to one
already on record offers **`mergeUnitInto`** (one PATCH: fitments moved, old unit
nulled — no other node stores a unit id). The **Unit History** modal
(`openUnitHistory`, click any serial on the Hardware tables; `↻ N` chip when fitted
≥2×) shows every fitment with removal reason + shop ref/finding. The bulk backfill
grids (Record Installed, bulk removal) deliberately keep the strict check.
⚠️ Worked case: IFE server **483220010 / ECL 050** — off AS61 14-Apr-2026 (RMA
300084790, COMe replaced, repaired), fitted ASL 25-Sep-2026; the "483220010 EX / 050
EX" workaround record was merged into it.

**The worked example is SIM `899660 000000 002859`** (2026-08-25) — the only unit in
the register with more than one fitment, and the only one fitted to more than one
airframe. It was on **ASK** 18-Mar-2025 → 16-Apr-2025, came off, and is now on **ASC**
from 10-Apr-2026. Two fitments on one unit, and every surface reads it correctly
without a special case:

| surface | shows |
|---|---|
| 4G SIM register | **two rows** — ACTIVE on ASC, and REMOVED `ex-ASK` (29d closed span) |
| Serials tab | **two rows** — one per *fitment*, ASC on-wing and ASK removed (29 days) |
| Hardware → SIM → ASK | current `…092828`, **removals 2**, changes 3, `firstFit: false` |
| Hardware → Removed Units | the ASK removal joins the shop queue |

⚠️ **A backfilled fitment must not flip the card's status**, and the reason it does not
is that `simLatestFitment()` sorts on `removedDate || fittedDate` — *not* on `loggedAt`.
Adding ASK's 2025 period today leaves the 2026 ASC fitment latest, so the card still
reads Active on ASC — which is what the register's *status* derivation depends on even
now that the table lists every fitment. **Anything that picks a "latest" fitment must sort by the DATE**, or
entering history will rewrite the present.

⚠️ **`unitsAtSlot()` is the exception and sorts by `loggedAt`** — a fine proxy while
every fitment was entered in the order it happened, which a backfill breaks: ASK's slot
now lists its three cards in entry order, not chronological order. It is harmless today
because `hardwareFitment()` only ever calls `.find(on_wing)` and takes lengths off that
list, never renders its order. **Sort it by date before displaying it.**

**`state` (`on_wing` \| `removed`) is what says a unit came off — not the presence
of a removal date.** That distinction is the whole point: the historical backlog is
known by serial now and the dates are dug out later. Everything undated still
counts, sorts last, and is listed as outstanding on the Serials tab.

Derived, never stored: what is fitted at a slot (`fittedUnitAt`), days on wing
(`fitmentDaysOnWing`, needs both ends and returns `null` rather than guessing),
total time on wing (`unitDaysOnWing`), and change counts (`unitsAtSlot(...).length`).

**Why not more fields on an activity.** An activity is an *event*; a part number,
revision or mod dot belongs to the *box*. Storing them on the event would repeat
them on every event for that unit and let the copies drift — and an activity cannot
meaningfully carry a serial with no date, which is exactly what the backlog needs.

`/activities` keeps its role as the event and shop log and links to a fitment by
`activityId`. **Serials are no longer stored on an activity at all**: Add New
Activity's Old/New part fields now write to `/units` via `unitWritesForActivity()`.

### `/modmans/{id}` — the MODMAN register, one record per physical box

⚠️ **Read through `satcomRows()`, which exposes a FIXED field list** — add any new field
there or it reads blank everywhere (v2.201.1: `removalReason`). A box's Unit History is
**derived** by `modmanUnit(id)` (v2.202.1): every record sharing the primary serial becomes
one fitment of an `'mm:<id>'` unit-shaped object. **Refit (v2.229.0):** a repaired box going back on
an aircraft is a NEW record with the same serial (`hwRefitModman`); `satcomRows()` marks the older record
`refittedTo`, and a removed + Repaired/NFF + not-refitted one `serviceable`. ⚠️ Count physical boxes with
`modmanBoxRows()`, never `Object.keys(modmansLive)` — a refitted box has two records. **Maintenance R&R (v2.229.2)**
writes `/modmans` via `modmanSwapPlan()` (new activities only — an edit does not re-write the register) and never
`/units` (`unitWritesForActivity` returns null for MODMAN). **HBC+ (Astronics) records carry
placeholder `kontronSn` `'0'`/`'N/A'`** (ASBA, ASBB) — never display Kontron for them
(v2.204.1); the stored values are left as-is pending the user's call.

**The Satcom tab's node, and a deliberate exception to "no duplicate nodes".** Unlike
the SIM register (which has no node and derives from `/units`), a MODMAN carries
identifiers `/units` has no field for — two Taurus sets and a Hughes MAC — so it gets a
dedicated, **authoritative** home. Everything is STORED on the record, not derived:

| field | notes |
|---|---|
| `kontronSn` | Kontron S/N — the identity; unique in the register (the Add-MODMAN duplicate check keys on it) |
| `eclipseSn` | Eclipse S/N |
| `taurusOldMgId`, `taurusOldTid`, `taurusNewMgId`, `taurusNewTid` | the two Taurus identifier sets |
| `hnsChassisId`, `hnsEsn`, `hnsMac` | the Hughes trio |
| `aircraft` | bare tail; shown `ex-TAIL` once removed |
| `status` | `active` \| `fault` \| `spare` \| `removed` — see the ⚠️ derivation below |
| `installDate`, `removalDate` | `DD-Mon-YYYY`; drive the days pill and the removed derivation |
| `commTaurus`, `commHughes` | commissioning per antenna, `done` \| `todo` (v2.77) — stored only as an OVERRIDE; see the ⚠️ below |
| `notes`, `addedAt` | comment (no longer shown — the Comments column became Commissioning in v2.77.0); ISO stamp |

⚠️ **A removal date DERIVES Removed status.** `satcomRows()` returns `status: 'removed'`
(and `ex-TAIL`) whenever `removalDate` is present, regardless of what is stored — so a
box that has come off reads correctly even if its stored `status` still says `fault`.
The three legacy `removed` entries have no dates and keep their stored value. Anything
picking a status off a Satcom row must read the DERIVED status, never the raw field.

⚠️ **Commissioning is mostly DERIVED, and stores only an override.** `satcomRows()`
returns `commTaurus`/`commHughes` = `na` for a spare or removed box (a box not on an
aircraft has no commissioning state — this WINS over any stored value), else the stored
value, else the default (`active` → `done`, otherwise `todo`). Only an on-wing box is
editable, so **`na` is never written** and the rules stay `done|todo`. ⚠️ Adding these
two fields needed a `database.rules.json` edit **first** — `/modmans/$modman` ends with
`"$other": { ".validate": false }`, so any field not in the allowlist is rejected and
the save fails with Permission denied. A new MODMAN field = a rules edit, deployed
before the page.

Polled with the other low-traffic nodes; saves are one PATCH of leaf paths to
`/modmans.json` and are **mirrored locally** (the node is polled, not streamed).
Registered in all four node lists (rules + backup/restore/verify).

### `/mediaCycles/{MMYY}` — the monthly media cycles (v2.189.0)

`size` (required, exact, `^[0-9.]+ (GB|TB)$`), `partNumber`, `start` (release = day 1), `end`
(close), `contentDelivered`, `downloaded`, `disksDuplicated`, `disksToTeam`, `notes`, `updatedAt`.
Written only by the **Media Cycle form** (`openMediaCycleEditor` / `saveMediaCycle`, a whole-record PUT).
`MEDIA_CYCLES` is rebuilt **in place** from it by `rebuildMediaCycles()`, so every older reader
(`Object.keys(MEDIA_CYCLES)`, `mediaCycleWindow`, widgets, Cycle view, Timeline close rows) is
unchanged. `MEDIA_CYCLES_SEED` in code is only the offline fallback. ⚠️ An explicit `end` wins over
the derived "day before next start". A cycle with no `start` is **upcoming**: a greyed widget, no
report. With a `start` and no `end` it gets an **In progress** report. Polled, and in the initial fetch.
The Media Loading Report (derived, never stored) reads this node, `/mediaLoads`, and the
`/assets` Media Disks whose `content` names the month.
Two non-month keys (v2.192.0): `light` (`size`, `hidden`) and `none` (`hidden`), the Light Media /
No Media widget settings. Any record may carry `hidden: true` to drop its widget from the Media strip.
All of it is edited in the Media page's ＋ Add form (Media Widgets & Cycles).
⚠️ **Disks are LOCKED at cycle close (v2.191.0).** Once `end` has passed, `autoSnapshotClosedCycles()`
copies the matching disks into `disks/{id}` + `disksSnapshotAt` (write-once in the rules) the next time a
signed-in editor has the page open. After that the report reads only the copy: re-tagging a disk for the
next month must never rewrite an old report. `disksSnapshotAt` with no `disks` = locked, none tagged.

### `/mediaLoads/{id}` — every media load ever, one record per load

`aircraft`, `cycle` (MMYY, absent on a DEV load), `loadedAt` (ISO), `source`, `loggedAt`.

⚠️ **This is the source of truth for media.** `/aircraft/{tail}/media` used to hold the
current load and was *overwritten* on every update, so the previous load — and its
Timeline entry — vanished. A load is an **event**, and events are kept.

**Current media is DERIVED**, in `rebuildAircraftData()`, as the newest record for that
tail. That one seam is why the change was small: fourteen places read `a.media` and
they all read the object that function builds. It falls back to the stored value while
the log is still loading, so a slow poll shows the last known load rather than a blank.

⚠️ **`/aircraft/{tail}/media` is SUPERSEDED but not deleted** — nothing reads it for
current media now. Left in place rather than cleared, like `simRoaming`.

⚠️ **Polled, not streamed** — the page already holds three streams and the budget
allows no seventh. **It must be in the INITIAL fetch as well as the poll**: it was left
to the poll alone once, and since the Media widgets are built from it, every monthly
card was missing for the first 25 seconds of each page load.

### `/hardware/{lruId}` — what belongs to the unit, not to an aircraft

`swVersion`, `partNumber`, `vendor`, `notes`, and `issues/{id}`
(`title`, `detail`, `rootCause`, `resolution`, `status` open|resolved, `loggedAt`).

**An issue answers four questions in this order**: what is it (`title`), what happens
(`detail`), **why** (`rootCause`), what do we do (`resolution`). `rootCause` was added
in v2.51.0 because the SIM card's *SIM Missing / Failed* issue had a cause established
by DevOps while its detail still read "for unknown reason" — folding the two together
would have buried a cause inside a symptom and left the card contradicting itself.
It is where an engineering or DevOps finding goes; all four render only when non-empty.

**Serial numbers are deliberately NOT here.** They live in `/units` — see above.

### `/assets/{id}` — support-resource register (v2.162.0)

The kit used to maintain and operate the fleet — **not** an aircraft fitment, so it
lives in its own node, not `/units` (no tail, position or on-wing state). Fields:
`category` (`software_usb`|`media_disk`|`laptop`), `nsgSerial`, `mfrSerial`, `make`,
`model` (laptop), `type` (`SSD`|`HDD`, disks), `content`, `totalSize`, `location`,
`custodian`, `status` (`available`|`in_use`|`maintenance`|`retired`, laptop), `addedAt`.
Keyed by a generated `asset_…` id (the 28 seeded Media Disks are keyed by NSG serial).
Rendered on the Hardware page's **ASSETS** tab; scalable via `ASSET_CATS` — add a
category there plus a rules regex and it appears as its own filter with a table.
Software USB and Media Disk share the disk layout; Maintenance Laptop has its own.

### `/visits` — the only world-writable node in the database

`total` and `daily/{YYYY-MM-DD}`, both plain integers. **A write is accepted only
when it equals the stored value plus one** (or is the first write, equal to 1), so
the rule doubles as the compare-and-swap: a concurrent visit is rejected rather
than overwriting, and the client re-reads and retries. RTDB has no increment verb
over REST — this is what replaces it.

Deletes, decrements, jumps, non-numbers, malformed day keys and unknown children
are all rejected (12 curl cases verified). The residual exposure is that anyone
can inflate the counter one increment per request; nothing else in the database
is reachable this way. If that ever matters, the fix is an authenticated
endpoint, not tighter rules here.

---

## Fleet status — one field, not two

`fleetStatus` on `/fleet/{tail}` is the **only** status field. Since **v2.222/2.223**
it is a **phased journey**, not Active/In Retrofit (those, plus Planned / Installed /
Decommissioned, are retired; the rules accept only the new values; legacy strings still
read through `normFleetStatus()`):

| journey | phases (`FLEET_STATUSES`, phase no.) |
|---|---|
| retrofit | Power OFF (1) → Power ON (2) → Software Loading (3) → Commissioned (4) → Commercial (5) |
| linefit  | Delivered (2, `line:true`) → Commissioned (4) → Commercial (5) |

Mod start = arrives and powers down (Power OFF). Power ON = first power-up, loading can
begin. **Commissioned = the Activation date** (first time on the network). **Commercial
= the old Active** — in commercial service. Mod end and the First Connected Flight
(`/flights` kind `connected`) follow.

**Never compare the string — use the gate helpers:**

| helper | true for | drives |
|---|---|---|
| `isCommercial` / `commercialFleet()` | Commercial | every in-service COUNT: IFC Fleet left half, SSID Visibility, KPIs, Active pill |
| `isSystemOn` / `systemOnFleet()` | phase ≥ 2 (Power ON, Software Loading, Delivered, Commissioned, Commercial) | every EDITING page: Software, Media, Hardware, Maintenance/Activity, Timeline. ⚠️ `activeFleet()` was **renamed** to this in v2.222 |
| `isRetrofitPhase` | phase 1–4, **not linefit** | "on ground under mod": Fit column `IN RETROFIT`, Hardware "Mod start" header |
| `isPreService` | phase 1–4, any fit | IFC Fleet right half (**In Progress**), activity-picker tag |
| `inProgramme` | phase ≥ 1 | programme population (`programmeFleet()`, nav badge, IFC System card HBC+) |

**Delivery flight landed ⇒ delivered** (v2.228, `autoDeliverLanded`): a Future tail
(`delivered: false`) whose delivery flight has landed reads delivered for everyone and an
editor's page writes it once — linefit + Delivered if blank, Delivery Date from the flight
if none. No manual "Delivery → Delivered" step for a linefit with a recorded flight.

**Activation ⇒ Commissioned, forward only** (`statusAfterActivation`): an Activation
date on an aircraft at phase 1–3 (incl. linefit Delivered) moves it to Commissioned, on
all three save paths — Fleet table (staged visibly before Save), Edit modal, Maintenance
page. Commercial is always a deliberate manual step.

**Fleet table.** Status = one coloured badge per phase (grey / amber / blue / purple
Delivered / teal / green Commercial); the edit select offers `statusOptionsFor(a)` —
the aircraft's own journey by `fit`. The Status filter lists the phases. The default
sort (Activation, newest first) puts **Commercial tails with an activation date FIRST**,
newest first, and **every other status LAST** (user, v2.237.0 — reversing v2.223's
pre-service-on-top). Key `actSortKey`: Commercial + date → the real 8-digit date key;
anything else → `phase × 1e6 + YYMMDD` (≤ 7 digits, always below a real date), so the
tail end reads Commissioned → SW Loading → Power ON/Delivered → Power OFF → none, newest
date (activation, else Mod start) first within each. ⚠️ A single-column sorter: flip to
oldest-first and the non-Commercial group comes to the top. A tail with an activation
date but still **Commissioned** (ASBF) sits at the end until it is set Commercial.
⚠️ At 1280px the table was already ~14px over its wrapper; `COMMISSIONED` adds ~19px.

`fit` (retrofit/linefit — how WiFi got on) and `fleetStatus` (where it is in the journey
now) stay independent. Picking **In Retrofit** in the Fit view sets Power OFF (a tail
already mid-mod keeps its phase); picking a fit clears a retrofit-phase status.

**`activationAge()`** renders the `1y 26d` pill beside each activation date. Calendar
aware — whole anniversaries, then days since the last one — not days/365, so an
aircraft activated on 1 Oct reads `1y 0d` on 1 Oct. It returns `''` for no date or a
future date, so no pill is drawn rather than one reading `-3d`.

⚠️ **`sortTable()` is now the click handler only.** `applyTableSort(tableId, col, dir)`
does the work without touching the recorded direction, and `populateFleetTable()`
re-applies `lastSort['fleetTable']` on every rebuild. Without that, a live update
rebuilt the rows in roster order while the header kept showing its arrow — which is
what happened to the default sort the first time, and had been silently happening to
any user sort on any table.

**Activation date is `activatedDate` on `/aircraft/{tail}`**, not on the fleet
record — the same field the Maintenance tab edits. The Fleet page shows it as the
Activation Date column and can edit it there too, which is why a Fleet save writes
to two nodes: the roster fields to `/fleet`, `activatedDate` to `/aircraft`. It is
never inferred; blank shows as "Not set".

---

## Single sources — do not reintroduce duplicates

Two facts were each stored twice, which let an editor change one and leave the
dashboard contradicting itself. Both are now derived from exactly one field.
**If you add a page, read these helpers — don't re-derive.**

- **Linefit / HBC+ scope** → `isLinefit(a)` reads `fit === 'linefit'` only.
  The old `/aircraft` `status === 'excluded'` is deleted and rejected by rules.
- **Completion** → `isCompletedStrict(a)` is
  `swVersionOf(a) === latestSwVersion() && completionLocation`.
  The Status column is a *view* via `aircraftStatusOf(a)`, not a stored field.
  The old stored `status` is deleted and rejected by rules.

So an editor sets **Middleware version** and **Completion Location**, and the
Status badge, row highlight, type cards, station cards, Timeline and global
widgets all follow. (Verified: one upgrade moves all of them 24 → 25.)

⚠️ **The one deliberate exception: `/modmans` (Satcom, 2026-08-31).** It stores Kontron
and Eclipse serials that also live in `/units` for the 40 fitted boxes — a knowing
duplicate, taken because `/modmans` must also hold two Taurus sets and a MAC that
`/units` cannot, and the user chose a dedicated authoritative node over extending
`/units`. The duplication is **not yet resolved**: the plan is to have the **Modem tab
read Kontron/Eclipse from `/modmans`** (Ideas raised but not built), which restores a
single source. Until then, do not "fix" the two by writing one from the other — that is
the pending design decision, not a bug.

### Three populations, one definition each

Two axes decide who counts: `fleetStatus` (phase — see *Fleet status*) and `fit`
(linefit A321XLR run HBC+/SBC software, carry no media, own hardware).

```
projectScope()      whole programme (phase ≥ 1)         — Fleet page, nav badge
systemOnFleet()     system ON (phase ≥ 2), any fit      — Maintenance, Hardware, Timeline, editing
swFleet()           system ON + retrofit                — Software, Media and their widgets
hbcFleet()          system ON + linefit                 — HBC+ / SBC only
commercialFleet()   Commercial only                     — in-service counts / KPIs
```

⚠️ Since v2.222 a Power ON tail is IN `swFleet()`, so Software/Media percentages count
it as pending until its loads are entered — deliberate (that is the gate the user
wanted). `middlewareScope()`, `mediaScope()`, `hbcScope()` are the lengths. No inline
`isLinefit` filters — every caller goes through a helper. Read figures live.

**Timeline rows carry no repeated words.** Two rules do it:

- The **kind pill is hidden under a kind filter** — every row is that kind, so the
  pill only restates the selected filter. It returns under "All".
- The grey subtitle is the **most specific fact**, never the category:
  `activitySubtitle()` gives the part for a hardware job (with position when there
  is one), software + version for a load, modem + result for a commissioning. The
  category is the fallback only where it still varies row to row.
  `dedupeSubtitle()` then drops it if the title already says it — substring, not
  equality, so "Modman Replacement" swallows "MODMAN".

The Add Activity form is where this is won or lost: its Title placeholder used to
read "e.g. KRFU Replacement", which taught people to put the part in the title and
guaranteed it read twice. It now prompts for the symptom or task per category, with
a hint saying the part is captured separately.

**The Timeline follows the system-on gate** (v2.222): `inScope()` in
`timelineActivities()` is `isSystemOn`, so a tail's work shows from Power ON.

Note the software widget counts aircraft *on the latest middleware*, while
completion additionally requires a location — they can legitimately differ by
an aircraft showing "⚠ needed to count as done".

---

## Hardware tab — the LRU catalogue is code

**Page shape (v2.163.0).** The sub-menu is **AIRCRAFT · ASSETS · SIM · MODMAN ·
SERVER · KANDU · KRFU · ANTENNA · CWAP**, built in `renderHwToggle` (AIRCRAFT and
ASSETS are prepended; the LRU groups follow `HW_GROUPS`, now SIM-first). `hwView`
defaults to `'aircraft'`.

- **AIRCRAFT** is the old By-Aircraft accordion, moved out of the filter bar into
  the sub-menu. Its scope is `hwAircraftFleet()` = **Active + In Retrofit (46)**,
  not `activeFleet()` (44). It sorts by `hwAcSort` (default activation-newest) via a
  Sort dropdown shown only on this tab; each header shows Reg · Type · Fit, then
  Activation (`fmtDate`, dd-Mon-yyyy) + a days-in-service pill, with the location
  pill (`retrofitLocation`, non-Jeddah only) and On-Wing/Removed counts pushed
  right (`.hw-ac-right`). In-retrofit tails have no `activatedDate` → show "—" and
  sort to the bottom.
- **ASSETS** is the `/assets` register (see the data-model entry). Its own filter
  pills + tables; the shared Type/Sort dropdowns are hidden on it.
- **Equipment tabs** (SIM/MODMAN/SERVER/KANDU/KRFU/ANTENNA/CWAP) are uniform with
  the other pages: a leading **"#"** column and **clickable sortable headers**,
  reusing the shared `sortTable`/`renumberVisibleRows`/`updateSortIndicators` under
  ONE table id **`hwGroupTable`**. Because column indices differ per tab, the stored
  sort (`lastSort['hwGroupTable']`) is cleared on tab switch and re-applied after
  every re-render by `applyHwGroupSort()`. Cells carry `data-sort` (dates via
  `dateSortKey` padded to 8 digits, status→rank, days→number). The Type (aircraft
  type) filter applies here too; the unit metadata strip sits **below** the table so
  the filter bar reads directly above it.

`HARDWARE_LRUS` in the page is the single definition of which line-replaceable
units the programme fits: `{ id, label, fit, aliases }`. It is code, not data,
because the set changes with the programme rather than with an editor.

**Retrofit and linefit are separate entries even where the name matches** — they
are different units with their own serials and their own issues. The MODMAN is the
clearest case. The two lists can share alias spellings without colliding, because
the *aircraft's* fit decides which list a match belongs to.

**Quantity varies by aircraft FAMILY, not by subtype.** `lruQtyFor(lru, type)` tries
exact `qtyByType` first, then `qtyByFamily` keyed on `typeFamily(type)`, then `qty`
(default 1). Any LRU fitted more than once anywhere in its fleet becomes
**position-tracked** — the fitment list shows one row per aircraft *per position*
and the activity carries `details.position`.

**CWAP is three on every A320-family narrow body and five on the A330** (user,
2026-08-23), and that holds **regardless of fit** — the linefit A321 XLR pair carry
three like everything else in the family, so `lf_cwap` exists as well as `cwap`.

`typeFamily()` maps `A318/A319/A320/A321` → `A320_FAMILY` and `A33x` → `A330`.
⚠️ **It is deliberately a family rule and not a list of subtypes.** The fleet runs five
type strings today (`A320-214`, `A321-211`, `A321-251NX`, `A321-253NYXLR`, `A330-343`);
enumerating them is exactly what left the two A321 variants silently falling back to 1,
and a sixth variant would have done it again. Anything outside the two families still
falls back to `qty` — an A350 reads 1, obviously wrong rather than plausibly wrong.
`qtyByType` still wins where one subtype genuinely differs.

**The part is picked, not typed.** The Add Activity form's Part dropdown is built
from `HARDWARE_LRUS`, filtered to the selected aircraft's fit and rebuilt when the
aircraft changes — add a part to the catalogue and it appears there with no other
wiring. New records store `details.lruId`, so the link to the Hardware tab is exact;
`activityMatchesLru()` falls back to alias matching only for records typed as free
text before the picker existed. Part number is **not** asked for on the activity:
it belongs to the unit and is defined once on the Hardware tab.

**Baseline serials are entered in bulk, not one modal at a time.** Recording what
is already fitted across ~40 aircraft x ~10 LRUs is ~400 trips through a form
built for logging one replacement. **Record Installed Serials** on the Hardware
tab is a grid for it, offered two ways because a baseline is collected both ways:

- **By Aircraft** — a tail expands to every LRU it carries, one blank per unit,
  position-tracked units split per position (CWAP 1/5 … 5/5).
- **By Equipment** — one unit straight down the fleet: all the SIM cards, then
  all the MODMANs.

The draft is keyed `lru|tail|position` and **survives switching between the two**,
so a half-finished pass is never lost. Three things are load-bearing:

- **Typing must never re-render** — the field being typed into would lose focus.
  `blType()` moves the draft, that input's own class and the counters, nothing else.
- **Rows are built once into `blRowCache` on open.** Recomputing fitment per
  keystroke would re-walk `/activities` for every aircraft on every character.
- **The tool is additive only.** A position with a serial already on record is
  read-only — changing a fitted serial is a *swap*, it needs a reason and a
  removed unit, and that is Add New Activity's job. A record that named the part
  but captured no serial does **not** lock the row: the position is genuinely
  unknown and has to stay fillable. Duplicate serials — typed twice, or typed
  against one already on record — block the save and are named, because a serial
  is one physical unit in one place.

Every entry is written as an **ordinary first-fit `hardware_rr` activity**
(`details.newPart`, no `oldPart`), so there is still exactly one place serials
live and `hardwareFitment()` reads them unchanged. Save is a **single multi-path
PATCH** to `/activities`; the rules validate each child on its own.

A blank batch Location falls back to `retrofitLocation` and then to nothing —
deliberately **not** to `completionLocation` the way the Add Activity form does.
That is where the *software* load finished, and copying it onto a few hundred
fitment records would invent the install location instead of leaving it blank.

**Fitment is derived, never stored.** `hardwareFitment(lru)` reads **`/units`** —
`unitsAtSlot()` collects every fitment at an aircraft-and-position, and `current` is
the one still marked `on_wing`. ⚠️ **It does NOT walk `/activities`**; that was the
pre-v2.13.0 implementation, which matched `details.partReplaced` against an alias, and
this document described it long after `/units` replaced it. `/activities` is the event
log; `/units` is the register. Three cases, all distinguished:

| case | record | shows as |
|---|---|---|
| first fit | `newPart` only | serial + install date, tagged "first fit", 0 removals |
| swap | `oldPart` + `newPart` | new serial, removals count +1 |
| removed, nothing refitted | `oldPart` only | "removed — none fitted" |

An aircraft with no recorded change reads "no record" — a gap in the record, not a
missing unit. **Removals count units that came off**, not changes, so a first fit
never reads as a removal.

**The Removed Units section is the shop queue.** `hardwareRemovals(lru)` lists every
unit ever taken off this LRU across the fleet, newest first, with its
`removalReason` and the shop's verdict (`shopStatus`, `shopRef`, `shopFinding`).
⚠️ It reads **`/units`** — `unitEntries()` then `unitFitments()` — and those fields
live on the **fitment**, not on an activity. The older note here said they lived on the
removal activity; that was true before `/units` existed. A removal recorded only as a
fitment (which is what the SIM backlog is) still reaches this queue. "Shop report" PATCHes
`/activities/{id}/details`, so a finding can be filled in long after the removal
was logged.

**SIM roaming** is on `/aircraft/{tail}/simRoaming`, not on the card: it is a
subscription state that survives a card swap. The Roaming column appears only for
the SIM units, and editing it writes to `/aircraft` while the LRU's own fields
write to `/hardware` — one Save, two correctly-targeted writes.

⚠️ **The linefit list is still mostly a placeholder.** Seven of its eight entries
mirror the original retrofit set because the real linefit equipment list has never been
supplied. **`lf_cwap` is the one confirmed entry** — the user stated the A32x rule
covers linefit — and is commented as such in the array so a later pass does not sweep
it away with the guesses. Retrofit has 10 units to linefit's 8: Waveguide Adapter and
Coax Cable J12 stay retrofit-only, unconfirmed either way. Correcting the rest is an
edit to `HARDWARE_LRUS` and nothing else.

Retrofit units, in RF-chain order: SIM Card, IFE Server, MODMAN, KANDU, KRFU,
RX Antenna, TX Antenna, Waveguide Adapter, Coax Cable J12, CWAP.

**Known issues are added AND edited through one modal.** `openIssueModal(lru, issue)`
builds it; `hwIssueEditingId` is the only difference between the two modes, exactly as
`addActEditingId` works on the Activity tab, so a correction cannot drift into a second
slightly different set of fields.

⚠️ **`hwIssueEditingId` must be cleared on close** — left set, the next **Add** would
overwrite whatever was last edited. `close()` does it, and it covers Cancel and the
backdrop alike.

**Add PUTs, edit PATCHes, and that difference is deliberate.** Add writes a whole
record and stamps `loggedAt`. An edit merges only the fields the form owns, so
`loggedAt` stays *when the issue was logged* rather than when a typo was fixed, and a
field added to the schema later is not silently dropped by a rebuild from the form
alone — the same reasoning as `ACT_FORM_DETAIL_FIELDS`. ⚠️ **An emptied box must write
`null`**: omitted from a PATCH it would simply leave the old value standing.

Before v2.51.0 an issue could only be added or deleted, so the only correction was
delete-and-retype — which threw away `loggedAt`, and would have left `rootCause`
unreachable on every issue logged before it existed.

The two-pane shell reuses the `.maint-*` classes — they style a generic
list/detail layout and the prefix is historical. Worth unifying under a neutral
name when something else needs the same shell.

### AIRCRAFT header — milestone timeline (v2.231–v2.235)

Each By-Aircraft card header is a white card: **tail (19px, the largest text)** · matched
`.hw-tag` pair (type keeps its case, fit) in a fixed 164px slot · **`hwAcMilestoneTrack(a)`**
centred · On-Wing / Removed in the right corner. Linefit (no `retrofitStart`) keeps the plain
Activated label + `hwSiteChip()`.

- **Points at true dates**, each tail on its own scale: Mod start → Mod end → Activated in
  date order (an activation inside the window sits inside it). Mod start / Mod end captions
  are **always below**, each pinned to its own dot (end mirrored: date, then label);
  **Activated always above**. Green beacon = activation; days in service / in mod in a tile.
- **Install site rides on the rail**, centred on the window, joined to its length:
  `[📍 Jeddah | 13d mod]` — Jeddah muted, any other site amber, blank dashed "—" (never a
  guessed Jeddah). The source is `/fleet/{tail}/retrofitLocation`.
- **In mod: progress against a nominal 30 days** (`HW_MOD_NOMINAL_DAYS`, never shown): the
  window is drawn to the 30-day mark, the amber bar fills days/30; past 33 days
  (`HW_MOD_OVERRUN_DAYS`) everything turns coral.
- ⚠️ **Collision handling is measured, not guessed.** Fixed caption widths (`--w1/--w2/--w3`
  on `.hw-ms-track`) let CSS `max()` keep Mod end clear of Mod start; **`hwMsFit()`** runs after
  `renderHwContent` and on resize to flip a squeezed Mod end to start at its dot, lift a site
  chip that covers a dot, drop its day count, and re-anchor the Activated caption if they
  still clash. A window too short for any of that (AS61) slides just clear.
- ⚠️ **Testing it in the hidden Browser pane:** viewport emulation sends **no** `resize` event,
  and a hidden pane runs no rAF / ResizeObserver callbacks — so a re-fit never fires there.
  Dispatch `new Event('resize')` (or call `hwMsFit()`) and then audit. Audit every row at
  375 / 1000 / 1300 / 1600px for caption overlaps, out-of-track text and dot alignment; one
  screenshot is not proof.
- ⚠️ **Don't animate on insert** (the removed grow-in): the page re-renders on every live data
  change, so an entry animation replays constantly — and screenshots catch it half-drawn.

---

## Operational state — the second axis, and why it is not a third status

`fleetStatus` says where an aircraft is in the **WiFi programme**. `ops.state` says
whether the **airframe is available today**. They are genuinely independent — an
Active aircraft can go AOG this morning and be back tonight without its programme
status moving — so this is not the "one field, not two" situation above. `OPS_STATES`
defines all eight in one place: In Service, AOG, A-Check, C-Check, Scheduled
Maintenance, Storage / Parked, Painting, Cabin Modification.

⚠️ **FUTURE is shown in this column but is NOT an ops state** (v2.99.0). It is a roster
fact — `/fleet/{tail}/delivered === false` — rendered as a FUTURE badge that overrides
the ops cell, with `row.dataset.ops = 'future'` so the "Future Aircraft" Operational
filter can isolate it. It is not in `OPS_STATES` and not in the `ops.state` rule enum;
a Future aircraft normally has no `ops` at all. `opsOutFleet()` guards `delivered !==
false` so it never counts as out of service.

⚠️ **In Service is the ABSENCE of a value, not a stored one.** 42 of 44 aircraft are
normal at any moment; writing `in_service` to all of them would mean 44 records to
keep true instead of the two that are actually out. The rules enforce it — the stored
enum has no `in_service` — and going back in service writes **`ops: null`**.

**`out: true` on the state is the whole definition of "unavailable".** It is what
gives the Fleet column its badge, the Timeline its pinned entry and the Fleet
Composition strip its red card. A new state joins all three by being added to
`OPS_STATES` with that flag — there is nothing else to wire.

### Home bar carousel and /notices (v2.262.0)

`homeHighlights()` returns the messages, each with a stable `k`; `homeHelloKey` holds the one
on show. A new automatic message is one `out.push({ k, tone, icon, html, go })` there (`go`
may be `tab:fleet`). `/notices/{id}`: text (≤ 90), tone (info|important|good), until
(DD-Mon-YYYY, inclusive), createdAt, createdBy. Locked: in `LOCKED_NODES`, dropped at sign-out.

### Upcoming (v2.261.0)

`/fleet/{tail}/upcoming: true` beside `delivered: false` — the next airframe(s) due. NOT an
ops state. `isUpcoming()` is also true when a delivery flight is pending. `undelivKey`
sorts them below the aircraft in service, soonest first (retired last); `nextDeliveryCard()` draws the fourth Fleet card.
`autoDeliverLanded` clears it. A `deliveryDate` on an undelivered tail is an EXPECTED date.

### Retired / Decommissioned (v2.260.0)

Operations **Retired** (`ops.state = 'retired'`, `since` = the retirement date) with Status
**Decommissioned** (`fleetStatus`, phase 6) marks an airframe that has left the fleet for good
(user, 2026-12-20). The Fleet row editor and the ✎ modal set one from the other; `isRetired()`
is true for either. It stays on the roster, every list and in all history, but is out of the
fleet, software and media counts and off the Watchlist / AOG pill.
⚠️ **Counts** use `programmeFleet` / `isCommercial` / `swFleet` / `mediaFleet`; **tables** use
`swListFleet` / `mediaListFleet`, which include retired. Its software and media rows are
read-only. A media cycle that CLOSED before the retirement date still counts the aircraft, so
past Media Loading Reports do not change. Hardware lists and fitted counts still include
it — the units are physically on board.

### History: two disjoint nodes, so they cannot drift

`ops` holds the OPEN period. `opsLog` holds CLOSED ones. Nothing is ever in both, so
the pair cannot disagree — which is why this is not the duplicate-field trap. A period
is archived into `opsLog` by the same PATCH that overwrites or clears `ops`, keyed by
its own start (`19_aug_2026_aog`), so saving twice rewrites one record instead of
adding a second.

⚠️ **A CHANGED STATE IS A NEW PERIOD.** The reason and expected return on record
describe the period being *left*, so they must not fall through into the one being
started — an aircraft moving from AOG into a C-Check would otherwise inherit "Engine
borescope finding". Three places enforce it and they must agree: `populateFleetTable`
(what the cell shows), `handleFleetEdit` (what is staged) and `commitFleetChanges`
(what is written). This was a real bug, caught by inspecting the PATCH body rather
than the screen.

⚠️ **`ops: null` and `ops/<field>` are never in the same PATCH** — Firebase rejects a
multi-path update where one path contains another. `ops` and `opsLog` are *siblings*,
so archiving beside the clear is fine.

⚠️ **The RETURN date is captured, not assumed (v2.101.0).** Before this, going back In
Service **always** archived `until` = today, silently discarding the date the user had
set — ASAD returned 05-Sep but recorded 06-Sep. Now the Fleet ops cell shows a
**"Returned on"** field when the current state is out and In Service is selected
(`opsReturning` in `populateFleetTable`, staged as `ops/until`, defaulting to today), and
`commitFleetChanges` archives `p['ops/until']` as the `until` (falling back to today only
if unset). ⚠️ `ops/until` belongs to the period being **closed**, so it is read straight
from the pending set — NOT through `opsPick`, whose "fresh period" blanking would wipe it.

### Editable in the Activity tab (v2.101.0) — same single source

The Activity tab's detail panel has an **Operational History** section listing every
period from `opsPeriodsForAircraft(id)` (the OPEN one from `ops`, key `__open`; CLOSED
ones from `opsLog`), each with ✏️ Edit / 🗑 Delete and an ➕ Add. A modal
(`openOpsPeriod` / `saveOpsPeriod` / `deleteOpsPeriod` / `initOpsEditModal`, overlay
`#opsEditOverlay` reusing the `.ac-edit-*` shell) writes **straight to `ops` / `opsLog`** —
NOT a `/activities` record (user's explicit choice: single source, no drift). So the same
edit corrects the Fleet column, the pinned banner and the Timeline at once. Rules were
unchanged — the `ops`/`opsLog` fields already existed. ⚠️ Editing a closed period keeps
its original `opsLog` key (no re-key on a `since` change, to avoid orphaning); closing the
open period from here archives to `opsLog` + clears `ops` in one PATCH (siblings — fine).

### Where it shows

| | |
|---|---|
| Fleet tab | **Operational State** column, 8th, after Status. Badge, then the since-date with a days pill, the reason (clipped, full text in the tooltip) and the expected return. Edit mode offers the date, reason and return **only** while a state that means "out" is chosen (a new period dates today), and a **"Returned on"** date when switching an out aircraft back to In Service (v2.101.0) |
| Fleet filter bar | **AOG** quick pill = every out-of-service aircraft (hidden `opsout` axis, v2.101.0). The full **Operational** dropdown (In Service + the states in use, via `fbPresentOptions`) lives inside the grouped **Filters** dropdown (v2.100.0) |
| Activity tab | **Operational History** section — every period, editable in place (v2.101.0, see above) |
| Fleet Composition | a red **Out of Service** card, rendered only when something is out |
| Timeline | a pinned block above the day list, plus dated `operational` entries — see below |

⚠️ **The Fleet table fitted its viewport exactly before this column** — 1165px inside a
1165px wrapper at 1280 — and an eighth column took it to 1180. `.fleet-compact` trims
the side padding from 15px to 11px, reclaiming 80px. **Styled by class, not by
`#fleetTable`**: the frozen head is a floating copy that inherits `className` and never
the `id`.

---

## Timeline — derived, never stored

`timelineActivities()` is the one place the three sources are folded into a
single shape (`{ iso, kind, tail, type, location, title, sub, ecl? }`; `ecl` is an
optional raw Eclipse S/N that `renderRow` / `renderRepoRow` draw as a blue `ECL` pill
via `tlEclPill()`, on the dual-identity MODMAN and IFE-server rows):

| kind | source | date it uses |
|---|---|---|
| **Activation** | `/aircraft` — every Active aircraft that has one. Title is `Entered Service` | `activatedDate` |
| **Operational** | `/aircraft/{tail}/ops` for the open period, `opsLog` for closed ones. A closed period yields **two** rows — going out, and `Returned to service` on its `until`. **Plus `Aircraft Delivered` (v2.173)** — a whole-roster pass emitting one row per tail from `/fleetSpecs/{tail}.deliveryDate`, gated to `DELIVERY_TIMELINE_FROM` (`'2024-01-01'`), carried on the same kind. It sets `delivery:true` so `renderRow`/`renderRepoRow` mark it 🛬 with **no** `tl-ops-out` red accent and no location pill, source tag "Fleet" | `ops.since` · `opsLog.since` / `.until` · `deliveryDate` |
| Software | `/aircraft` completion fields — `Middleware {swVersion}` for retrofit, `SBC Configuration A.13` for the linefit pair when `beamcfgStatus === 'done'`; **plus `OTA Patch #2`/`#3`/`#4`** (v2.106, #4 v2.227) | `completionDate` · `otaPatchUTC` · `otaPatch3UTC` · `otaPatch4UTC` |
| Media | `/aircraft/{tail}/media` | `loadedDateUTC` |
| **Commission** (v2.108) | `/activities` with `category === 'modem_commissioning'` | `date` |
| **Modification** (v2.110) | `/aircraft` retrofit window — **NOT an activity**. A **MOD START** row on `retrofitStart` and a **MOD END** row on `retrofitEnd` carrying the days grounded (`groundedDaysLabel`). Both carry `retrofitLocation` as the location pill (install site). Line-fits skipped; a start with no end reads **ONGOING** (one row) | `retrofitStart` · `retrofitEnd` |
| Maintenance | `/activities` whose category maps to `maintenance` | `date` |
| Hardware | `/activities` with `category === 'hardware_rr'`, **plus SIM fitments and MODMAN boxes** (below) | `date` · `fittedDate`/`removedDate` · `installDate`/`removalDate` |

Category → kind lives in `ACTIVITY_CATEGORIES`: `hardware_rr` → Hardware,
`software_update` → Software, `modem_commissioning` → **Commission** (v2.108),
**everything else → Maintenance** (`modification` included — it is a plain maintenance
category again; the Modification *kind* comes from the retrofit window, above, not from
this category). Commission has its own cyan `tl-kind-commission` pill; Modification its
own slate `tl-kind-modification` MOD START / MOD END pills (`.tl-mod` row accent, 🔧 / 🏁).

**Modification is derived, whole-roster, like the MODMAN/SIM passes** — `timelineActivities()`
iterates `aircraftData` (NOT Active-only), so an **In-Retrofit** airframe shows its Mod Start
too. This is the single source: the same dates edited on the Fleet page (`retrofitStart` =
"Mod Start", `retrofitEnd` = "Mod End", ONGOING pill) drive both the Fleet column and the
Timeline. Title is `${a.system || systemDefault(fitOf(a))} retrofit` (e.g. "Eclipse retrofit").
⚠️ v2.109 briefly made Modification a *hand-entered activity* (a `details.modEnd` field on the
Add-Activity form) — REVERTED in v2.110 because the Timeline came up empty (nobody types them;
the data was in the retrofit column all along).

**SIM cards and MODMAN boxes are derived onto the Hardware kind (v2.102 / v2.103)** —
the same "nothing written, nothing backfilled" reasoning as Activation. Each period of
service yields up to two Hardware rows naming the unit's S/N:

- **SIM** — a pass over `simUnitEntries()` + `unitFitments()`. `SIM Card fitted` on
  `fittedDate`, `SIM Card removed` on `removedDate`; sub is `S/N ` + `formatSimSerial()`
  (grouped in sixes). ⚠️ **SIM events are OWNED by this pass**, so the `/activities` pass
  **skips SIM `hardware_rr` records** (`SIM_LRU_IDS.includes(details.lruId)`) — a Serials-tab
  swap writes BOTH an activity and the fitment (the 4 fitments carrying an `activityId`), and
  without the skip AQJ/ASV's 16-Aug swaps showed twice.
- **MODMAN** — a flat pass over `modmansLive` (one record per box, dates stored on it, NOT
  per fitment). `MODMAN fitted` on `installDate`, `MODMAN removed` on `removalDate`.
  **v2.170** — a MODMAN is a dual-identity box, so the row now reads the Hardware way:
  the **Kontron S/N in the `sub` text** (`S/N {m.kontronSn}`) and the **Eclipse S/N as a
  blue `ECL 000` pill** carried on a new item field `ecl` (raw `m.eclipseSn`, rendered by
  `tlEclPill()` → `eclipseSnDisplay()` strips the `SN_` prefix). An **A321XLR** carries a
  single-serial Astronics box, so it keeps the plain `S/N {astronicsSn}` and no pill. ⚠️
  **No de-dup guard** — MODMAN swaps are NOT also on `/activities`, so a box reaches the
  Timeline once. The lone free-text `Modman Replacement` activity (ASBB 18-Aug, empty
  `lruId`) coexists with its register rows; left for the user to keep or delete.
- **Every other LRU (v2.172)** — a pass over `unitEntries()` (skipping `SIM_LRU_IDS` +
  `modman`/`lf_modman`, which the two passes above own) emitting `{label} fitted` on
  `f.fittedDate` and `{label} removed` on `f.removedDate` for every fitment — the IFE
  server, KANDU, KRFU, RX/TX antennas, CWAP, waveguide, coax. `sub` is `S/N {u.serial}`;
  a **dual-identity** LRU (`isDualEclipseLru()` — currently only the IFE server) also sets
  `ecl = u.altSerial` for the Eclipse pill. Multi-position units carry the slot on the
  fitment (`f.position`) so the row reads `CWAP 1 fitted`. **This is what surfaces server
  R&Rs with serials** — an R&R writes the fitment to `/units` (`unitWritesForActivity`),
  so every past fit/remove is imported on its own date and every future swap appears the
  moment it is logged, nothing back-filled. The `hardware_rr` **activity** row stays the
  *context* (no serial injected). ⚠️ **v2.171 briefly injected the server's Kontron+Eclipse
  onto the R&R activity row itself — REVERTED in v2.172** once the derived rows carried the
  serial, or the same S/N showed twice per swap. (`isDualEclipseLru()` survives, used here
  for the pill.) `isBaselineRecord()` guards the `/activities` pass, NOT this one, so the
  initial baseline fit of each box IS a row here — ~95 rows across the roster's history,
  spread over their real dates and folded behind the 7-day window on Home.
- **OTA patches (v2.106)** — a pass over `aircraftData` emitting one **Software**-kind row
  per patch stamp: `OTA Patch #2` from `otaPatchUTC`, `OTA Patch #3` from `otaPatch3UTC`, `OTA Patch #4` from `otaPatch4UTC` (v2.227)
  (both full UTC timestamps; sub is the `hh:mm UTC` time). Location-independent, like a
  media load.

⚠️ **The SIM, MODMAN and OTA-patch passes are NOT Active-only (v2.105 / v2.106).** They
run over the **whole roster** — the fitment passes require only a real tail
(`if (!byTail[tail]) return;`), the OTA pass emits for every aircraft carrying a stamp —
because a physical box/card fitment or an over-the-air patch is a real event whatever the
airframe's service state, and it is precisely **while a tail is still In Retrofit** that a
MODMAN/SIM is first fitted (ASO, 08-Sep, was invisible under the old gate). The
Activation, Software-completion and **Maintenance/Hardware activity** passes keep the
Active-only rule (`inScope` — still defined, still used by the activity pass). All these
passes carry **no location pill** — a fitment/box/patch stores no location and inventing
one from the aircraft would be a guess (same as a media load).

**Baseline serial records are excluded** (`isBaselineRecord()`). They state what
is fitted rather than describing a day's work, and there is one per unit per
aircraft — letting them in would bury whatever day they were entered on under a
few hundred rows.

The kind filter drives the day counts as well as the rows, so a tile reading
"2" under Hardware means two hardware activities that day, not two of anything
else. Default sort is **newest first**. The title carries no count.

Filters live in `TIMELINE_KINDS`. **Software / Hardware / Media** are the three quick
pills (the loading streams); the **Show** dropdown holds the full single-select set —
**All / Activation / Software / Hardware / Media / Commission / Modification / Maintenance /
Operational**. Adding a kind is one line in `TIMELINE_KINDS`; the dropdown derives from it.

### Flight kind and the Live Activity bar (v2.210.0)

Every `/flights` record emits one **Flight** row (dated by its UTC departure day); for a tail with a recorded
delivery flight it replaces the Operational "Aircraft Delivered" row. The row is a boarding-pass line
(`flightRowMainHTML`) whose chip / route / 🎫 button open the flight card. **Live Activity** (`#liveActivity`,
`renderLiveActivity`) sits under the Watchlist and exists only while a flight is `enroute`: LIVE · kind ·
flight · HZ-tail · DEP ━✈━ ARR · time left · FR24, one line (Watchlist height), click for details; redrawn
every 30 s by its own interval, removed at landing by the phase tick.

### Pinned — what is out of service right now

`#timelinePinned` sits between the calendar strip and the day list and lists every
Active aircraft whose `ops.state` is an `out: true` state, **longest out first**.

**Three groups since v2.206.0** (now titled 📌 Watchlist): **🚨 AOG — Unplanned**
(`ops.state === 'aog'`, red band) first, then **🛬 Planned ground time** (every other
`out: true` state — checks, mods, storage, painting; purple band), then **🔧 Maintenance**
(flying, open `/issues`). A group with no rows is not drawn. A tail that has entered
service keeps showing under Planned until its ops period is closed — that is data, not a bug.

⚠️ **It is built from the roster, NOT from the filtered items**, and is deliberately
**not subject to the kind filter**. It is a standing banner rather than one of the
day's activities, so filtering to Media must not be able to hide the fact that two
aircraft are on the ground.

**Nothing is pinned by hand.** `out: true` on the state is the entire rule, so an
aircraft pins itself the moment it goes AOG and unpins itself when it is back — there
is no pin to set, and no stale pin to clear. That was a deliberate call (user,
2026-08-30) over a manual pin flag.

The same aircraft also appears as a dated row in the list, on the day it went out.
That is not duplication: the pinned block answers *what is out now*, the dated row
answers *what happened that day*, and only the second one survives the aircraft
returning.

⚠️ **Going out and coming back must not read alike.** Under a kind filter the pill is
hidden, so the two are marked on the ROW — `tl-ops-out` takes a red accent and ⚠,
`tl-ops-back` takes green and ✔ — the same reasoning as the Activation milestone.

**Collapsible, collapsed by default (v2.88.0).** The banner had grown tall enough to
push the day list off the first screen, so it now shows as a single header line —
`📌 Out of Service`, an `N Aircraft` pill, the registrations inline (`ASD · ASO · …`),
the `N of 44` count and a chevron — and the whole header is the expand/collapse
control (`toggleTimelinePinned`, state in `timelinePinnedExpanded`). The toggle is a
**DOM-only class flip** (`.tl-pinned.expanded`), not a `renderTimeline()`, so opening
it does not redraw the day list; `renderTimeline` reads the flag to restore state on a
real redraw. The inline summary lives in `.tl-pinned-summary` and is hidden by CSS once
expanded; the rows in `.tl-pinned-items` are hidden by CSS until then.

⚠️ **The rows re-use `.tl-row`, so kill its divider and padding here.** `.tl-row`
carries its own grey `border-bottom` and `9px 14px` padding for the day list. Left
alone inside a `.tl-pin`, that stacked on top of `.tl-pin`'s own pink divider and
padding — a **double line and doubled row height** (the v2.88.0 bug the user reported).
The fix: `.tl-pin` carries the single divider (`.tl-pin + .tl-pin`), and
`.tl-pinned-items .tl-pin .tl-row` sheds its border and tightens to `6px 12px`. Any
future strip that borrows `.tl-row` inherits the same trap.

### Activation is a milestone, and it is DERIVED

Entering service is the event the other three kinds are work towards, so it renders
differently: the row carries `.tl-milestone` — a Saudia-green left accent, a tinted
wash, the registration and title in green, and a ✈ mark.

⚠️ **The marker is on the ROW, not only the pill.** A kind pill is deliberately hidden
under a kind filter (it would only restate the filter), so a milestone that relied on
its pill would stop looking like one exactly when someone filtered to milestones.

**Nothing was written and nothing needed backfilling.** `activatedDate` has been on
`/aircraft` since the Fleet restructure, so all 42 activations — back to 01-Oct-2024 —
appeared the moment the source was added, and a date corrected on the Fleet or Activity
tab corrects the Timeline with it. Storing these as `/activities` records would have
duplicated a fact the roster already holds and let the two drift. **If a fourth
milestone is ever wanted, derive it the same way — do not write records for it.**

Because `TIMELINE_KINDS` is the one definition, adding the entry gave the pill row
*and* the collapsed mobile dropdown the new option with no other wiring.

Note the ✈ is deliberately **not rotated**: fonts orient that glyph differently, so a
fixed rotation points it sensibly in one and sideways in the next.

**Every month in the calendar strip gets a tile**, the current one included, so the
strip is navigable by month and this month's total reads first. The current month
is **open by default** (its days follow, after a `›` separator); earlier months are
folded. Clicking any month tile toggles it — collapsing the current month leaves
every month visible as a single tile each.

`timelineMonthOverrides` records only months the user actually clicked;
`timelineMonthIsOpen()` falls back to "is it the current month". That way the
default stays correct when the month rolls over, rather than freezing whatever was
current at page load. Month tiles keep the position their dates would have had, so
the grouping is right in both sort directions.

Tile geometry is load-bearing: `.cal-tile` is a **flex column** with
`margin-top: auto` on `.cal-tile-count`. The strip stretches every tile to the
tallest, and as a plain block the count band sat wherever the content ended — which
left a white sliver under the shorter month tiles. Day number and month
abbreviation also share one fixed-height slot so the two tile types match without
either being padded to fit.

**The day list shows `TIMELINE_VISIBLE_DAYS` (7) day cards**, the rest behind one
Show more control that names how many are hidden. The Overview is a screen, not an
archive.

Location pills show the station code via `locationCode()` — `LOCATION_CODES` maps
Jeddah→JED, Riyadh→RUH, Dammam→DMM, and anything else (a one-off MRO) passes
through unchanged. **Display only**: the stored value is untouched and is still
what `LOCATION_PILL_COLORS` is keyed on, and the full name is in the pill's
tooltip.

Nothing writes a Timeline record. Adding a maintenance activity makes it appear
on the Timeline on the next `updateMetrics()`, which the save already calls.

---

## Filter bar — the one way to build a filter

**Every filter in the app is declared in `FILTER_BARS` and rendered by one
component.** Hand-writing a pill row in markup is not a thing any more. This is
the pattern for current and future filters, at the user's explicit instruction
(2026-08-23).

The old shape was a `.filter-groups` block — one wrapping row of `.qf-btn` pills
per axis — sitting above a separate `.table-actions-row` for Edit/Reset. On a
phone that came to **218px of filters plus 30px of actions before a single row of
data**, about a third of the screen. It is now **one 46px row** carrying both:
filters on the left, that page's actions on the right.

```
[Type ▾] [Fit ▾] [Status ▾] [SaudiaWiFi ▾] ········· [🔒 Edit] [↺ Reset]
```

### Declaring one

```js
{ id: 'fitview', label: 'Fit', options: [
    { v: 'retrofit', l: 'Retrofit' },
    { v: 'linefit',  l: 'Linefit' },
] },
```

- `id` — doubles as the row's `data-<id>` attribute, which is where the value is
  read from unless `rowValue` says otherwise.
- `label` — the short word on the trigger. Keep it short; it shares a row.
- `options` — an array, **or a function** evaluated at render time. Aircraft
  types and media cycles are functions, so they follow the data with no wiring.
- `rowValue(row)` — only where the matched value is not the dataset attribute.
  Software's Status uses it to collapse "anything not completed" to `pending`.
- `hidden: true` — the filter takes part in matching but renders **no trigger**, and
  stays out of the collapsed mobile sheet. The Media `age` axis uses it: it exists only
  to be driven by the Current / Old quick pills (v2.85.0). A hidden filter still counts
  toward `fbActiveCount()` and is cleared by Reset, so a lit pill shows on the badge and
  clears normally. Only give a pills-only axis a `hidden` filter when a visible dropdown
  already reaches the same rows below 980px, or the values become unreachable on a phone.

There is also one **bar-level** field beside `filters`/`quick`/`search`:

- `quickAfter: '<filterId>'` — render the quick pills right **after** that trigger
  inside `.fb-groups`, instead of the default position before every dropdown. Media uses
  it to place Current / Old **between** Status and Cycle. Without it the pills render
  first, unchanged for every other bar. Because `.fb-groups` is `display: contents`, the
  interleaved `.fb-quick` is still a direct flex child and still obeys its own 980px
  show/hide rule.

That one entry gets you the trigger, the popover, the filtering, the trigger
summary, the mobile count badge and the Reset behaviour. Before, each filter cost
a pill row in markup **plus** a `set*Filter()` **plus** a state variable **plus** a
branch in `apply*Filters()` **plus** a branch in `reset*()` — five places to keep
in step, which is why the axes had started to drift into each other.

### Selection is a Set, and empty means All

`fbSel(bar, id)` returns a `Set`. **Empty = All.** Encoding "no filter" as an
empty set rather than a magic `''` value is what lets `fbActiveCount()`, the
`has-value` styling and the badge all work without knowing anything about a
particular filter. Multi-select in the **dropdowns** falls out of it for free. (The
quick **pills** are deliberately single-select on top of the same Set — see *Quick
pills* below — so the two surfaces read one state but behave differently.)

Two call shapes:

- `fbRowMatch(barId, row)` — every filter on the bar against a table row. The
  table pages' `apply*Filters()` are now three lines each.
- `fbMatch(barId, filterId, value)` — one filter against a value, for the
  Activity tab, which filters the model rather than DOM rows.

### Popovers are placed in the VISUAL viewport, not the layout one

⚠️ **This is the trap that broke the menu on a pinch-zoomed phone.** `position: fixed`
and `window.innerWidth`/`innerHeight` all resolve against the **layout** viewport,
which does not change when you pinch-zoom — the *visual* viewport shrinks to a window
into it. So a `bottom: 0` sheet sat at the bottom of the whole page, off-screen, while
the backdrop (also fixed, covering the layout viewport) still dimmed: the user saw a
flash and no menu, and the next tap hit the backdrop and dismissed it.

`fbVisualRect()` returns `window.visualViewport`'s offset and size (falling back to
the layout viewport where it is unsupported), and `fbPosition()` places everything in
those coordinates. Three things it must do, all of which were found by testing:

- **Set the sheet's `left`/`width`/`top` explicitly** and `right: auto`, or the CSS's
  `left: 0; right: 0` fights the width.
- **Override `min-width`.** `.fb-pop` has `min-width: 216px`, which held the sheet
  wider than the visible area at a deep zoom. `.fb-sheet` sets `min-width: 0`.
- **Cap `max-height` from the visual height before reading `offsetHeight`.** The
  panel's own cap is in `vh`, which is the layout viewport, so it can exceed what is
  visible; and reading the height before applying the cap gives a stale number.

**A viewport change repositions the menu, it does not dismiss it.** `window.resize`
used to call `fbClose()` — which also meant a mobile browser showing or hiding its URL
bar closed the panel the instant it opened. `resize` and `visualViewport`'s
`resize`/`scroll` all call `fbReposition()` now. Document scroll still closes an
*anchored* popover, because it would otherwise float away from its trigger; the sheet
is anchored to nothing and just follows.

### Responsive: one row at every width

Both control sets are always in the DOM and **CSS picks one**, so there is no
resize listener to keep in step. Below **700px** `.fb-groups` is hidden and a
single `Filters` trigger with a count badge shows instead; its popover renders as
a bottom sheet with every group stacked and a Clear all / Done footer.

⚠️ **`display: contents` on `.fb-groups` must stay in the stylesheet, not inline
on the element.** It was inline first, which outranked the media query, and both
the individual triggers and the collapsed one rendered at once.

### Things that are load-bearing

- **A pick updates the popover in place; it never rebuilds it.** An `innerHTML`
  rebuild detaches every other checkbox in the panel — a second click then lands
  on a node no longer in the document and does nothing — and it throws away the
  scroll position of a long list. `fbSyncOpen()` touches only the group's All box
  and the trigger behind the panel.
- **`fbClose()` repaints the whole bar.** Only the open trigger is kept current
  while a panel is up, so the others (and the collapsed/expanded twin) are stale
  until it closes.
- **`fbRender()` under an open panel repaints the trigger only.** Calling the
  full sync there would take the clear-all branch and untick the panel the user
  is standing in.
- **The mobile sheet is exempt from close-on-scroll.** An anchored popover is
  positioned in viewport coordinates and must close when the page moves under it;
  the sheet is pinned to the bottom and anchored to nothing, so dismissing it on
  a stray scroll would be a bug.
- **`fbTypeOptions()` guards against a non-array.** The scope helpers are a mix:
  `swFleet()`/`systemOnFleet()` (was `activeFleet()`) return arrays but **`projectScope()` returns a
  COUNT**. Passing the number in threw inside the popover build, which left the
  trigger looking open with nothing under it. The Fleet bar uses `fleetRoster`.

### Quick pills — one click for the values that matter

A bar may declare a `quick` list beside its `filters`: one-click pills for the handful
of values worth reaching without opening a menu. The 4G SIM bar has **Active, Spare,
Global, Local**; the Media bar has **Current, Old** — both on one `age` axis, so they
are mutually exclusive (see *Current / Old* below).

```js
quick: [
    { filter: 'simstatus', value: 'active', label: 'Active' },
    { filter: 'roaming',   value: 'global', label: 'Global' },
],
```

**They are not a separate filter.** Each pill drives a value in the same `Set` its
dropdown drives, so the two can never disagree — clicking *Spare* turns the pill green
*and* the Status trigger reads `Status: Spare`.

⚠️ **Pills are single-select PER AXIS (v2.79.0, user).** A click shows ONLY that value,
*replacing* whatever the axis held — so `Active` then `Spare` lands on just Spare in one
click, not two (the old additive toggle made you deselect Active first, which the user
called out as friction). Re-clicking the lit pill clears its axis (back to All). Pills on
*different* axes still combine — `Active` + `Global`, `Active` + `To-Do` — because
`fbQuickToggle` only ever clears the ONE axis it was given. **Multi-select within an axis
now lives only in the dropdowns** (`fbPick`, unchanged), which is the whole point of the
split: pills for a fast single jump, the checkbox menu for combining values.

⚠️ **Exception — a bar may declare one WHOLE-BAR-exclusive pill (v2.94, satcom To-Do).**
`bar.exclusive` names an axis that no other filter may combine with: picking it clears the
whole bar (its own bespoke `onclick`, e.g. `satcomTodoPick`, calls `fbClear`-of-axes), and
picking *any* other pill or dropdown value clears it (`fbExclusiveClear(barId, filterId)`,
called from both `fbQuickToggle` and `fbPick`). Used so satcom's four quick pills — three on
the Status axis plus To-Do on its own hidden axis — behave as one radio group. Search stays
orthogonal. A pill may also carry `isOn(barId)` for a bespoke lit-state predicate.

⚠️ **Shown only above 980px, and that number is MEASURED.** Four pills (264px), three
dropdowns (267px) and three action buttons (268px) plus gaps and padding need 855px of
bar, and the bar is the viewport less 100. Below it the pills hide and the dropdowns
carry everything — nothing becomes unreachable. **A bar with more dropdowns than the
SIM one would need a higher threshold**; `.fb-filters` scrolls sideways rather than
breaking, but re-measure before giving another bar a `quick` list. The Media bar reuses
the same 980px and fits (three dropdowns, **two** pills not four, plus the search box,
which shrinks first) — verified in the preview; if a fourth dropdown or pill lands there,
re-measure.

### Free-text search

A bar declares `search: 'placeholder text'` and gets a box in the row. A row opts in
by carrying **`data-search`** — anything without it is simply not searchable rather
than being hidden by a query it cannot answer.

**Every word must match**, so `asv 235` narrows rather than widens. The SIM rows put
the raw serial, its grouped form, the tail and the `ex-` tail in `data-search`, so
`235940`, `117002 235940`, `AS53` and `ex-AS53` all find what you would expect.

⚠️ **Typing must not re-render the bar** — the box would lose focus on every keystroke.
`fbSearchInput()` sets the query and re-filters the ROWS only. The box's value is
re-rendered from `fbQuery` when something else does rebuild the bar (a pill click), so
the text survives.

The query counts toward `fbActiveCount()`, so the collapsed mobile badge includes it,
and `fbClear()` clears it — Reset empties the box.

⚠️ **A bar that filters a MODEL (not DOM rows) re-renders on apply — so it must guard
the focus itself.** The Overview timeline has no `data-search` rows; its `apply` is
`applyTimelineFilters → renderTimeline`, which rebuilds everything **including
`fbRender('timeline')`**. That would tear the search box out from under the user on
every keystroke, exactly what `fbSearchInput` avoids for table bars. The fix lives in
`renderTimeline`: it **skips its `fbRender` call while the timeline search box is the
active element**. Any future model-filtered bar with a search needs the same guard.

### Single-select filters

A filter declared `single: true` is an exclusive choice: the popover renders
**radios**, and a pick REPLACES the set instead of adding to it. The set is still
the state — size 0 is All, size 1 is the answer — so the trigger text, the badge
and `fbMatch()` need no special case.

⚠️ **A radio never reports `on: false`** — the browser just moves the dot — so
`fbPick()` cannot treat a single-select pick as a toggle. It clears and adds.

**A bar with exactly one filter names it on the collapsed trigger.** `Filters ▾`
with a count is right when there are several axes to summarise; with one there is
nothing to summarise, so `fbCompactLabel()` returns that filter's own trigger text
instead — `Show`, then `Show: Media`.

### The Reset / icon-button pattern

Every bar ends with a **Reset** button, and they now share one component (v2.87.0,
user): `class="qf-btn icon-btn reset-btn"` wrapping an `.ib-icon` (`↺`) and an
`.ib-label` (`Reset`). The principle — the user's, for this project and future
designs — is **shed the text, keep the icon**: a labelled icon that collapses to a
tidy icon-only circle as the row runs out of room, the same idea as the timeline
sort's `Newest First → an arrow`.

- **One global rule:** `@media (max-width: 700px)` — the width every filter bar
  collapses its filters at — the `.reset-btn` drops its `.ib-label` and becomes a
  32px circle. So a phone shows a clean `↺` instead of `↺ Reset` on every tab.
- All six table Reset buttons and the Timeline Reset use it. Reuse it for any future
  icon action by giving the button this markup; the collapse comes for free.
- The Timeline's Reset (`.tl-reset`) sits past the sort group; its `resetTimeline()`
  clears the kind, the search **and** the sort, which also drops the Overview's
  focused view (widgets + pinned return).

### What is not converted

- **Serials** still uses a native `<select>` and a search input. It was never part
  of the space problem. Bringing it onto the component is the obvious next step.

### The Fleet "logical bar" (v2.100.0) — pills, a Type dropdown, one grouped Filters

The Fleet bar is the exception to "one trigger per axis" (user, 2026-09-06). It reads:

```
[All 99] [Active 43] [AOG 5]  [Type ▾]  [Filters ▾]  N aircraft  [search]
```

- **Three count pills, one radio group.** `All / Active / AOG` each carry a
  `count: () => n` function whose value renders as a bullet inside the pill
  (`.fb-quick-count`) — `fleetPillCount(mode)` (All = roster, Active = fstatus Active,
  AOG = `opsOutFleet().length`). They are bespoke pills (`fleetView(mode)`): a click
  **clears the whole bar** then sets just that axis, so exactly one is ever lit.
  `fleetIsAllMode()` (All's `isOn`) is now "**nothing** narrows" — every axis empty
  and the search box empty — so picking a Type or a Filters value un-lights All.
- **AOG = every out-of-service aircraft, not just the `aog` state** (v2.101.0). A
  **hidden `opsout` axis** (`rowValue`: `dataset.ops` ∉ {`in_service`,`future`}) drives
  the pill; same media-`age` / satcom-`todo` hidden-axis pattern. The pill keeps the
  label "AOG".
- **Type is its own trigger with per-type counts.** `fleetTypeOptions()` sets `n` on
  each option; `fbPopHTML` already renders `o.n`, and `fbTriggerText` now appends `(n)`
  for a single pick → `Type: A330 (31)`. ⚠️ Picking a fleet Type **clears the `fitview`
  narrowing** (fbPick, fleet-only) so all N of that type show and the count is honest.
- **Configs live in the same Type dropdown** (v2.130.0). `fleetConfigOptions()` (distinct
  `/fleet/{tail}/config` codes + counts) is appended after the aircraft types, so the one
  dropdown lists both `A330 (31)…` and `32U (7)`, `333 (8)…`. Because a value can now be a
  type OR a config, the `type` axis carries a **bespoke `rowMatch`**: `sel.has(dataset.type)
  || sel.has(dataset.config)`. Safe because no type value equals any config code, so one
  shared Set never confuses the two; `fbPick`'s fleet-Type `fitview` clear already covers
  it (same `filterId === 'type'`). `row.dataset.config` is set in `populateFleetTable` and
  joins `dataset.search`, so the search box finds by config too. The read-only Type cell
  shows the config as a second `.cfg-pill` bullet beside the type pill (`.type-config`).
- **One "Filters" dropdown** stands in for every `grouped: true` filter (Fit / Status /
  Operational / SSID). `fbRender` renders non-grouped triggers, then appends the group
  trigger (`fbRenderGroupTrigger`, key `barId:__more`, badge = `fbGroupedCount`).
  Opening `__more` builds a multi-group popover (like the mobile sheet, but anchored):
  `fbToggle` special-cases it, `fbPopHTML(barId, groups, titled, scope)` renders titles
  + a foot, and `scope: 'group'` makes Clear call `fbClearGroup` (only the grouped axes,
  never the Type or pills). ⚠️ `fbSyncTrigger` must special-case `__more` too — it has no
  single filter to summarise, so it updates the badge from `fbGroupedCount`; without the
  branch it calls `fbTriggerText(barId, undefined)` and throws.
- **Typing bypasses filters** (`searchClears: true` on the bar). `fbSearchInput` clears
  every filter set on the empty→non-empty transition (then re-renders once and restores
  focus/caret), so a tail hidden by the current filter (e.g. `ASAG` under a Fit view) is
  found. Mid-word keystrokes only re-filter rows — a repaint per keystroke would lose the
  box's focus.
- **Responsive:** `.fb-filters[data-bar="fleet"] .fb-quick` shows at **every** width, so
  a phone keeps the three pills + search and only Type + Filters collapse into the compact
  button.

⚠️ Every one of these hooks (`count`, `grouped`/`__more`, `searchClears`, option `n` in
the trigger) is **opt-in** — the other six bars declare none and render exactly as before.

(Historical: SSID visibility was once smuggled into the Status pill row as `ssid:*`; a set
per filter made it its own axis, and it now lives inside the grouped Filters dropdown.)

---

## Table sorting — one philosophy, four tables

Every data table opens on a **date column, oldest first**, placed second right after
`#`. That is deliberate: the question these pages answer is "what happened when", and
the oldest row is the one that has been waiting longest.

⚠️ **One tab is a deliberate exception.** **Media** opens on *loading date, newest
first* — it asks what has just arrived rather than what has waited longest.

⚠️ **It could not be a column sort, for the same reason**: descending on a date column
puts the "no value" sentinel at the TOP, because that sentinel is built for the
ascending default. It is a **build order** with `lastSort` applied only when the user
clicks a header — the move the SIM tiers already made.

| table | opens on | constant |
|---|---|---|
| Software | Installation Date (`completionDate`) | `SW_DEFAULT_SORT` |
| Media | Loading Date, **NEWEST first** — a build order, not a column | `mediaLoadKey()` |
| Fleet | Activation Date (`activatedDate`) | `FLEET_DEFAULT_SORT` |
| 4G SIM | Installation Date (fitment `fittedDate`) | tiers — see below |

**v2.163.0 added a fifth surface**: the Hardware **equipment tables** (SIM, MODMAN,
SERVER, KANDU, KRFU, ANTENNA, CWAP) now use this same DOM sorter under one shared id
`hwGroupTable`, with a leading `#` column and clickable headers. They open in build
order (tail) rather than a date; the stored sort is cleared on tab switch because the
column indices differ per tab. The Hardware **AIRCRAFT** tab is an accordion, so it
sorts via its own dropdown (`hwAcSort`, default activation-newest), not column clicks.

### Four rules that apply to every one of them

1. **A date column's `data-sort` MUST go through `dateSortKey()`.** `sortTable` tries
   `parseFloat` first, and `parseFloat('2026-05-19')` is `2026` — so a raw ISO key made
   every date within a year compare equal, and date columns silently sorted by year
   alone. `dateSortKey` strips the separators to give a real number (`20260519`).

2. **Undated rows sort to the END, never the front.** They carry a sentinel instead of
   an empty key. ⚠️ **The sentinel must have the same number of digits as a real key**:
   `99999999` for `DD-Mon-YYYY` (8 digits), but `99999999999999` for the Media table,
   whose `loadedDateUTC` is a full timestamp and produces 14. A short sentinel sorts
   undated rows to the front, which is exactly wrong and looks like a data bug.

3. ⚠️ **`dir` is a numeric MULTIPLIER, not a string.** `applyTableSort()` does
   `dir * (a - b)`, so `{ dir: 'asc' }` makes **every comparison `NaN`** and the rows
   come back in build order — with no error anywhere. It cost a debugging pass on the
   Modem table, where the roster is alphabetical so the result looked plausibly
   sorted. **Use `1` or `-1`**, like all four other `*_DEFAULT_SORT` constants.

4. **The default sort is RE-APPLIED on every rebuild**, not set once:
   ```js
   const s = lastSort['<table>'] || <TABLE>_DEFAULT_SORT;
   lastSort['<table>'] = s;
   applyTableSort('<table>', s.col, s.dir);
   ```
   These populate functions run again on every live update. Without this a teammate's
   edit hands the rows back in build order while the header still shows its arrow —
   which is what happened to the Fleet table the first time, and had been silently
   happening to any user sort on any table.

5. **Anything that changes which rows are visible, or their order, must call
   `renumberVisibleRows()`** — the `#` column is a position in the list, not an id.

### When one column is not enough: the SIM tiers

`applyTableSort()` sorts **one column** and has no concept of grouping. Where an order
needs more than that it becomes the **build** order in the populate function, and the
header calls its own handler rather than `sortTable()`.

The 4G SIM register is the case: only cards on an aircraft *with* a date can be
sorted by when they went on, so it is three tiers (`SIM_TIER`) —

| tier | rows | order |
|---|---|---|
| 0 | Active or Faulty **with** an install date | the chosen mode |
| 1 | Removed, **or** fitted but undated | oldest first, undated last |
| 2 | Spares | the absolute end |

— and Installation Date cycles four modes (`SIM_DATE_SORTS`) instead of toggling two:
Newest first → Oldest first → Most days → Fewest days. The header **names** the active
mode, because four states cannot be told apart by an arrow.

⚠️ **Days and date are the same fact for a card still on wing**, so Most days sorts
identically to Oldest first. Both exist because the questions differ, not the answers.

⚠️ **A build order and `lastSort` are mutually exclusive.** `populateSimTable()`
re-applies a column sort *only if the user clicked one*; the date header clears
`lastSort` so the tiers come back. Reset clears both.

---

## Widget vocabulary

### The rules that hold across every strip

1. **One markup, one set of variants.** Every card is `.media-widget` with a
   `media-widget-<variant>` modifier — `latest` green, `previous` blue, `older` amber,
   `alert` red, `no_media` grey. Fleet, Media and 4G SIM all use it, so the pages read
   as one system rather than three hand-rolled sets. **Do not write a new card shape.**

2. **Counts on a strip should SUM to their population.** A status with no card is a
   status counted nowhere, and the strip then misstates the total. This is why the SIM
   register gained a Fault card the moment Fault became a status.
   ⚠️ **The 4G SIM strip is the one deliberate exception**: Removed gave up its card
   (2026-08-25, user's call) so the strip shows what is *live*. 39 + 1 + 5 = 45 of 53;
   the other 8 are removed and one click away in the Status filter.

3. **A composition is a SPLIT, not another count.** Two shares of one track that always
   fill it, because it shows a ratio rather than progress towards anything —
   Fleet's **SSID Visibility** (public/hidden) and 4G SIM's **Roaming Plan**
   (global/local). A split answers a different question from the cards beside it and
   must not be read as a fourth one.

4. **Colour carries meaning, and it is the same meaning everywhere.** Green in service,
   blue available, **amber closed-or-behind**, red needs action, grey nothing set. A
   green number, a green badge and the green widget all mean the same thing — which is
   why the SIM serial, its status badge and its widget share hues.

   ⚠️ **This rule is checkable, and it had silently broken.** Until v2.52.1 the SIM
   register's `REMOVED` and `SPARE` badges were `#eef1f3`/`#6b747c` — *byte for byte
   identical* — so two different states rendered the same and neither matched the
   serial two columns away. **When you add or change a status, put the badge, the
   serial and the widget side by side and check they agree**; nothing enforces it.

   **Removed is amber, not grey** (user, 2026-08-25). Grey reads as *switched off*
   rather than *taken off*; a removed card is a **closed span**, which is what amber
   already says on that very row's days pill. Grey now means only "nothing set".
   Red still belongs to Fault alone — a faulty card is a job, a removed one is history.

5. **Figure convention:** count at the left edge of the bar, percentage at the right
   (`margin-left: auto` on the percentage).

### Per-page

- **4G SIM** — Active Cards (green) / Faulty Cards (red) / Spare Cards (blue), plus the
  **Roaming Plan** split. The split counts only cards **still fitted** — one that came
  off has no live plan. Local takes slate rather than the SSID card's red: it is the
  other half of a composition, not an exception state.
- **Fleet widgets** — Active Fleet, In Retrofit, and **SSID Visibility**: a single
  track split between public (from the left) and hidden (from the right), the two
  shares always filling it, because it shows a composition rather than progress
  towards anything. Hidden takes the **Maintenance card's red** everywhere it appears —
  the split bar, its figure, and the `wifi-hidden` badge on both the Fleet table and
  the Activity profile — because it is an exception state, not a category of its own. It counts the **Active** fleet only — an aircraft still in retrofit
  has no SSID on air to be public or hidden.
- **Global widgets** — four fleet-wide KPI cards (`#globalWidgets` / `.global-widgets`):
  Software Loading ×2 — `Retrofit` (Middleware) and `Linefit` (SBC Configuration A.13, the
  HBC+ pair) — then Media Loading and Maintenance. **Since v2.127 they are hidden by
  default** (real estate is precious, especially on a phone) and brought back from the
  status bar's **Widgets** chip (`toggleGlobalWidgets()`, remembered in
  `localStorage.globalWidgetsOn`). `syncTimelineFocus()` is their single display owner:
  shown only when `globalWidgetsOn && !timelineFocused`. When on, they sit at the top of the
  content area, above whichever tab is active.

  **Three levels, in this order:** programme chip (`.metric-fit`) → category
  (`.metric-label`) → specific item (`.metric-sublabel`) → figures → bar.

  **The category is the quiet one, deliberately.** `.metric-label` is 10.5px, 700,
  +1.3px tracking, and the *same* neutral grey on all four cards — it classifies the
  card. `.metric-sublabel` is 15px, 600, sentence case, and carries the card's own
  colour, because it is the line that says what is actually being tracked. They used
  to be the same size and weight, which is why they read as one block.

  **The pill takes the CARD's colour, not the programme's** (`.metric-card.X
  .fit-chip`). `Retrofit` therefore looks green on the software card and teal on
  media — the programme is identified by the word, and the colour's job is to belong
  to the card. A blue pill on a green card was the thing that looked bolted on. The
  progress track is tinted the same way, so the bar reads as part of the card rather
  than sitting on a grey wash. The chip
  row is rendered **even when empty** so the headings line up across all four cards;
  on a phone the cards are stacked with nothing to line up against, so an empty one
  collapses (`.metric-fit:empty`).

  **`margin: auto 0 9px` on `.metric-figures` is load-bearing.** It pins the figures
  and the bar to the bottom of the card, so a heading that wraps to two lines costs
  the alignment nothing — every card's numbers and bar stay on one line without
  reserving blank space for the wrap. Verified with a 32-character media label.

  **All four carry a programme pill**, because the scope differs and the reader
  should not have to know that: `Retrofit` on Software and on **Media** (both count
  `mediaScope()`/`swFleet()` — Active retrofit), `Linefit` on SBC, and **`Fleet Wide`**
  on Maintenance, which counts `systemOnFleet()` (was `activeFleet()`) — every system-on aircraft, both
  programmes. "Retrofit + Linefit" says the same thing in 18 characters and stops
  reading as a subtle label on a 165px card; `Fleet Wide` is ~62px and states the
  scope outright.

  **Columns follow card width, not device.** Content width is the viewport less 40
  (body) and 60 (content). Four cards break at **960px** — set by
  "SOFTWARE LOADING" splitting to two lines below ~200px of card, not by the
  figures, which hold one line far lower. Two cards break at **440px**, chosen so a
  phone zoomed to 85% (~460 CSS px) still gets 2×2 rather than four tall cards.

  **The card height is `min-height: 166px` and nothing more.** An earlier version
  forced 190px, and `clamp(190px, 25vw, 260px)` when two-up, chasing a square
  proportion — which opened a 40–80px band of dead space between the labels and the
  figures, because the content only needs ~131px. A card that is full at 1.9:1 reads
  better than one that is square with a hole in it. Ratio is now an *outcome* of the
  column count, not a target.

  ⚠️ Two cascade traps here, both already bitten: the grid rules must be
  `.dashboard-grid.global-widgets` (0,2,0), because the generic `.dashboard-grid`
  collapses to one column at 768px later in the sheet and would win at equal
  specificity; and the two-up `min-height` override must sit **after** the base
  `.global-widgets .metric-card` rule, for the same reason.
- **Local widgets** — `.media-widget-strip` rows inside a tab, showing that
  tab's own breakdown. All strips scroll sideways in one row; they never wrap.

Figure convention everywhere: **count at the left edge of the progress bar,
percentage at the right edge** (`margin-left: auto` on `.metric-pct`).

---

## Tabs (9)

⚠️ **Current menu (v2.187.0): Home · Software · Hardware · Media · Maintenance · Fleet — all
public** (`RESTRICTED_TABS = []`). 4G SIM and Satcom are no longer menu items: Satcom lives
at **Hardware > MODEM**, 4G SIM at **Hardware > SIM** (the `#sim` page is dormant), and
`switchTab('sim'|'satcom')` redirects there. The paragraphs below are history.

Public order (before v2.187): **Overview, Software, Media, Fleet, 4G SIM, Satcom**. Behind sign-in:
**Activity, Hardware, Serials**.

**Satcom went in public** (2026-08-31), like the 4G SIM register it is modelled on — it
carries serials, but so does SIM, and `/units`/`/modmans` are public-read anyway. To
gate it: add `data-restricted="1"` to its tab button and `'satcom'` to `RESTRICTED_TABS`.

**4G SIM went public on 2026-08-25**, once it was signed off; it was restricted only
while it was being built. Editing it still needs sign-in, like every other page — the
tab gate governs who *browses*, never who writes.

**The Modem and Schedule tabs were removed on 2026-09-02** — Satcom (the `/modmans`
register) is now the single reference for modem commissioning, and the forward-looking
schedule was no longer needed. The `/schedule` node was deleted; the modem data at
`/aircraft/{tail}/modem` was kept (its rules stay declared and inert, like `se4`).

**Every tab below is its own `###` heading**, so one can be pulled without the
others: `./scripts/doc.sh media`. They were a numbered list until 2026-08-28, which
meant any tab question cost the whole section; Media is now ~320 tokens. ⚠️ **Keep
them as headings.** Folding one back into a list takes the granularity away from all
of them.

### 4G SIM — the SIM card register

One row per **FITMENT**, derived from `/units` where `lruId` is `sim` or `lf_sim`.
**There is no `/simcards` node, deliberately** — `/units` is already the single source
for a serial and its fitment history, and a second home for the same cards would drift
from it exactly the way the old duplicated status fields did.

⚠️ **It was one row per CARD until v2.52.0**, and that hid history: the table read only
`simLatestFitment()`, so a card that moved between airframes showed its current posting
and silently dropped every aircraft it had been on. Searching `ASK` returned two rows
when three cards had served it. A card now appears **once per period it served** —
`899660 000000 002859` is ACTIVE on ASC *and* REMOVED `ex-ASK` with its closed 29-day
span. **A spare has no fitment and is still exactly one row**; there is nothing to
expand and it must not fall out of the register.

Three functions, and the split between them is the point:

| | |
|---|---|
| `simRowFor(id, u, fit, byTail)` | shapes ONE row from a card and one of its fitments (`null` for a spare) |
| `simCards()` | one entry per **card**, state from the latest fitment — the inventory view |
| `simRows()` | one entry per **fitment** — what the table lists |

**The widgets and the Type filter read `simCards()`, deliberately.** Active / Faulty /
Spare are counts of physical cards, so they stay against **53 cards** rather than 54
rows however much history accumulates. The footer names both when they differ
(`3 of 54 entries · 53 cards`) and falls back to the plain card wording when they agree.

⚠️ **Staging is keyed by ROW, not by unit** — `${unitId}:${fitmentId}`, or the bare
unit id for a spare. `pendingSim` used to be keyed by unit id and `commitSimChanges()`
resolved the fitment through `byId[id].fitmentId`, *the latest one*. The moment a
second row existed that was a live corruption path: editing the history row's dates
would have written them onto the current fitment. Every edit control binds `data-sim`
to `c.key` and the commit resolves through `byKey`.

⚠️ **A card cannot be on wing twice.** Editable history rows put "set this old fitment
back to Active" within reach, which would leave one physical box reading as fitted to
two aircraft. `commitSimChanges()` refuses it by name and leaves Edit mode open, the
same way an installation date with no aircraft already was.

**Roaming** and **Comments** are per-fitment as of v2.53.0 — each row edits its own,
and only a spare's go to the unit. See the `/units` section above.

Columns: `# | Installation Date | SIM Card # | Roaming | Aircraft | Type | Status |
Removal Date | Comments`. Two of those placements are deliberate: **Removal Date sits
beside Status**, so `REMOVED` and the day it came off read as one fact, and **Roaming
sits with the card number**, because the plan belongs to the card rather than to the
airframe. Installation Date is column 2 and the default sort, oldest first, like the
other tables; every column sorts, so the register reads by card or by aircraft.

**The register's own columns are centred**, headers included — it is short values, so
centring reads as columns rather than ragged edges. Comments stays left: it is a
sentence, and a centred sentence is hard to scan.

**The installation pill is colour-coded by what it is saying.** Green while the card is
Active and the count is running, amber once it is closed, and **neutral for a Fault** —
the days are real but the card is not healthy, and the colour must not say it is. The
green is scoped to this table; the Fleet, Software and Media pills stay neutral, where
an age is context rather than a health signal.

**The installation pill measures time on wing, and changes meaning when the card comes
off.** While it is fitted the span is open-ended and counts to today; once a removal
date exists the pill shows the **closed** span install→removal and takes
`.age-pill-closed` (amber), because that number will never change again and should not
look like one that is still moving. `activationAge()` is now a thin wrapper over
`dateSpan(from, to)`, where a blank `to` means "until today" — the Fleet, Software and
Media columns are unaffected.

**A fitted card with no removal date shows an `On-Wing` pill** in the Removal Date
column rather than an em dash: the absence of a date *is* the statement that it is
still on the aircraft.

**Serials render grouped in sixes** (`899660 000000 005903`) — 18 digits in one run
cannot be checked against a physical card. Two functions, and the difference matters:

| | |
|---|---|
| `formatSimSerial(v)` | plain text. Used for `data-search` and anywhere a string is needed |
| `simSerialHTML(v, status)` | the CELL. Promotes the **last six digits** and tints the whole serial by status |

**The last six are what actually identify a card here** — every serial on the programme
shares its opening digits — so they are bolder and a shade larger, with the leading
groups dimmed to 0.55 rather than dropped, since reading a number off a physical card
still needs them.

**The serial carries the card's state as colour**, the same hues as the badges and
widgets: Active green, Fault red, Removed dark amber, Spare blue. **The whole row
agrees** — serial, `ex-TAIL`, status badge and the closed days pill are one colour per
state, and all four badges are bordered like the `On-Wing` pill beside them so they
read as pills rather than flat washes. Tokens are reused, not invented:
`#fdf3e3`/`#8a5a12`/`#efd9ae` is the amber `.ver-behind` and `.fit-in-retrofit` already
use, and every pairing clears WCAG AA (removed 5.38:1, spare 6.1:1, active 7.06:1,
fault 6.23:1, `ex-TAIL` 4.83:1 on white — **check this when picking a new one**, the
first amber tried for `ex-TAIL` came in at 4.05:1 and had to be darkened). A green number, a
green badge and the green widget all mean the same thing.

⚠️ **`simSerialHTML()` returns MARKUP, so it is for the cell only.** `data-search` must
keep using the plain form — markup in a search haystack would make a query like "span"
match every row. Verified: it matches none.

Display only either way: the stored serial, the `data-sort` key and the duplicate check
all use the raw value.

**There is no Fit column.** Every aircraft in this programme is retrofit by default, so
the column and its filter said nothing.

**`SIM_STATUSES` is the one definition** — badges, edit dropdown and filter together.
**All three are DERIVED from fitments; nothing about a card's status is stored**, so it
cannot go stale against its own history.

| status | condition | Aircraft column |
|---|---|---|
| Active | latest fitment is `on_wing` | the registration |
| **Fault** | `on_wing` **and** `condition: 'fault'` — fitted but inoperative, needs replacing | the registration |
| Spare | no fitment at all — never flown, in hand with the team | *Not fitted* |
| Removed | latest fitment is `removed` | **`ex-ASV`** — where it came off |

⚠️ **Fault is still `on_wing`** — that is the whole point of it. It is the fitment's
`condition`, not its `state`, so a faulty card is not pretending to have been removed.
**Removed wins over Fault** in the derivation: once a card is off the aircraft it is
history, not a job.

**Sorting the register is THREE TIERS, not one order** (`SIM_TIER`):

| tier | rows | order |
|---|---|---|
| 0 | Active or Faulty **with** an install date | the chosen mode |
| 1 | Removed, **or** fitted but undated | oldest first, undated last |
| 2 | Spares | the absolute end |

A spare has never been fitted so it has nothing to sort *by*; a removed card's install
date is history and would otherwise push current cards down the list. A fitted card
with no date drops to tier 1 for the same reason — a blank in the middle of a
date-ordered list is worse than a blank at the end.

**Clicking Installation Date cycles four modes** (`SIM_DATE_SORTS`): Newest first →
Oldest first → Most days → Fewest days. The header names the active one, because four
modes cannot be told apart by an arrow.

⚠️ **`applyTableSort()` cannot express any of this** — it sorts one column with no
concept of tiers. So this is the **build** order and the date header calls
`cycleSimDateSort()` rather than `sortTable()`. Every *other* header still goes through
`sortTable()`, and doing so drops the tiers for that sort, which is what you want when
you ask for "by serial". Reset clears both.

⚠️ **Days and date are the same fact for a card still on wing** — days is today minus
the date — so Most days sorts identically to Oldest first, and Fewest to Newest. Both
are offered because "which has been on longest" and "which went on first" are different
questions to ask, even when the answer happens to be the same list.

Widgets are **Active Cards / Faulty Cards / Spare Cards**, in the shared
`.media-widget` markup and variants the Fleet and Media strips use, plus a **Roaming
Plan** split.

The three counts are states a card can be in; the split is a different axis — which
plan the fitted cards are on — so it is drawn as two shares of one track, the same
shape as the Fleet tab's SSID card, rather than a fourth count. It counts everything
that is **not removed**, because a card that came off has no live plan.

⚠️ **The counts no longer sum to the register**: Removed lost its widget on
2026-08-25 at the user's request. Removed cards are still reachable from the Status
filter — they are history rather than a number to watch. Local takes slate rather than
the SSID card's red: it is the other half of a composition, not an exception state.

⚠️ **A `Retired` status was added in v2.42.0 and removed again in v2.43.0** at the
user's request — status is just Active and Removed for a fitted card now. The
`lifecycle` field is still declared in `database.rules.json` and nothing writes it; no
record ever carried it, so the rule is inert rather than orphaning data. Drop it from
the rules whenever, or reuse it if the idea comes back.

**Edit mode covers both dates, Status, Roaming and Comments.** Status is two writes
wearing one control, and `handleSimEdit()` is where that is resolved:

- **Status writes the fitment's `state`, plus `condition` for Fault.** Active writes
  `on_wing` and clears the fault; Fault writes `on_wing` *and* the flag; Removed writes
  `removed`.
- **Only reachable states are offered.** A fitted card gets Active/Removed; a spare's
  status is read-only, because Spare means "no fitment" and going back to it would mean
  deleting history, which is Record Removed's job.
- **A spare's date cells are not editable** and say why on hover — dates belong to a
  fitment, and it has none.

**A spare is assigned to an aircraft from the table itself.** In Edit mode the
Aircraft cell is a picker on every row and a spare's installation date is typeable —
choosing a tail and saving **creates the fitment**, in the same shape Record Installed
writes (`aircraft`, `state: 'on_wing'`, `loggedAt`, `fittedDate`), so the card reads
identically on the Serials and Hardware tabs. The row flips Spare → Active on save.

- ⚠️ **An installation date with no aircraft is refused, not dropped.** There is no
  fitment for it to belong to, so the save stops with a message naming the card and
  keeps Edit mode open rather than silently discarding what was typed.
- **On a card that already has a fitment the picker CORRECTS which tail it names.** It
  is not a way to move a card between aircraft — that is a removal and a refit, two
  fitments, and belongs on the Serials tab.
- **The picker is the only field that repaints the table on change**, because Type is
  derived from the aircraft and the row would otherwise show a new tail against the old
  type. Everything else is a text box, where re-rendering would pull the cursor out
  mid-typing.
- A spare's **removal** date stays uneditable — there is nothing to remove yet.

**Add SIM adds a card either way.** Choosing *Spare* writes a bare unit with no
fitment; choosing *Active* asks for an aircraft and an installation date and writes a
fitment in the same shape Record Installed uses, so the card reads identically on the
Serials and Hardware tabs. The aircraft picker is the whole roster, not just the active
fleet — a SIM often goes in while the aircraft is still in retrofit.

⚠️ **All 41 SIM installation dates were cleared on 2026-08-25 at the user's request.**
39 of them read `24-Aug-2026` and 2 read `16-Aug-2026`: they were the timestamp of the
bulk baseline entry, not when the cards actually went on. The 13 non-SIM `fittedDate`
values and all 7 SIM `removedDate` values were left untouched. Snapshot before the
change: `~/Documents/fleet-backups/2026-08-25-before-sim-date-clear`.

⚠️ **Roaming and the comment live on the FITMENT** (`fitments/{id}/roaming`,
`global` \| `local`, and `fitments/{id}/notes`) — **not on the card**, and not on the
aircraft. They describe one *period of service*: the same SIM can run a different plan
on the next airframe, and a removal note is about that removal rather than about the
card for ever.

**A spare has no fitment to hold them**, so an unfitted card keeps them at unit level
(`/units/{id}/roaming`, `/units/{id}/notes`). That is now the *only* thing unit-level
roaming and notes mean, and assigning a spare **carries both onto the new fitment** —
without that, assigning a card would silently blank them.

⚠️ **A fitted row does NOT fall back to the unit, deliberately.** A fallback cannot
express *explicitly not set*: the ASK period on `…092859` has no plan on record and
would inherit ASC's, which is the exact bug this replaced — until v2.53.0 both fields
were card-level, so editing either row of a two-fitment card changed both.

⚠️ **Unit-level values were left in place on the 44 fitted cards** when the 45 values
were migrated onto their fitments (2026-08-25). Nothing reads them for a fitted card,
so they are inert — but they are a **duplicate that can drift**, and clearing them is a
data decision rather than a side effect. Snapshot:
`~/Documents/fleet-backups/2026-08-25-before-fitment-roaming-notes`.

`/aircraft/{tail}/simRoaming` is **superseded** twice over: it holds one stale record
(AQJ `active`) and nothing reads it. Left in place for the same reason.

**Edit mode covers Roaming and Comments only.** Fitting and removing a card are
*fitment* writes, and Record Installed / Record Removed on the Serials tab already own
those — doing them from here as well would be a second write path to the same history.
**Add SIM** creates a spare with **no fitment**, which is exactly what makes it read as
Unused.

Widgets: Installed / Unused / Removed, counted from the same derivation.

**Activity, Hardware and Serials are shown only to a signed-in editor.**
`RESTRICTED_TABS` lists them, `canViewRestricted()` is the test — currently just
`canEdit()`, so the editor allowlist is the boundary — and `applyTabVisibility()`
runs from `updateAuthUI()`, i.e. on every auth transition. The buttons are
`display:none` **in the markup**, not only by script, so they never flash on screen
for an anonymous visitor. `switchTab()` refuses a restricted tab when signed out and
falls back to Overview, which also covers signing out while sitting on one; it now
takes the button as an argument instead of reading the global `event`, which is what
lets the gate redirect programmatically. A `🔓 Sign in` item sits in the strip where
the hidden tabs would be, because that is where someone looks for them.

⚠️ **This is a UI gate and nothing more.** `/activities`, `/hardware` and `/units`
are still `.read: true`, so anyone with the database URL can still read every serial
and every activity with one `curl`. Hiding the tabs changes who *browses* the data,
not who *can* read it. Actually restricting it means changing `.read` in the rules
and signing in before the first read — the migration written up under *Making this
private* in `DISASTER-RECOVERY.md`, which also has to deal with `connectLiveSync()`
firing before authentication and with `backup.sh` losing anonymous access.

### Satcom — the MODMAN register

⚠️ **Since v2.187.0 this is Hardware > MODEM**, not a menu tab. The markup moved whole into
`#hwModem` inside `#hardware`, with the same ids (`satcomTable`, `satcomWidgets`, fb bar
`satcom`). When `hwView === 'modem'`, `renderHwContent()` hides `#hwHead`/`#hwFilterBar`/
`#hwContent` and shows it. It calls `populateSatcomTable()` **only when not in
`satcomEditMode`**, because live polls repaint Hardware. The title is `MODEM` with an "N/M on
wing" pill; the widget strip comes next, then a `hw-filterbar`. The head is recoloured by
**class** `.hw-modem-table` (pale head, green-tint group row, `#e6ecf1` foot line), so the
frozen-head copy inherits it. Everything below still describes the table itself.

One row per **physical MODMAN box**, read from `/modmans` (see that node's data-model
entry). Modelled on the 4G SIM register — on-wing, spare, faulty and removed boxes all
appear, so a spare in the store and a box that came off an airframe are both accounted
for — but it is a **different shape**: status/aircraft/dates are STORED on the record,
not derived from a fitment. `satcomRows()` builds the rows (applying any staged edit);
`populateSatcomTable()` renders them; `renderSatcomWidgets()` draws the one widget row;
`commitSatcomChanges()` saves; `openAddModman()`/`initAddModmanModal()` add a box.

Columns (v2.95): `# | Install Date (days pill) | Removal Date | Eclipse S/N | Kontron S/N
| Astronics S/N | Taurus Old (MG ID · TID) | Taurus New (MG ID · TID) | Hughes (Chassis ID
· ESN · MAC) | Aircraft | Status | Commissioning Status (IPHO · Taurus · Hughes)`.
**Astronics S/N was added (v2.95, user)** inside the MODMAN Details box after Kontron — the
A321XLR (Airbus HBC+ linefit) MODMAN is an **Astronics** part, a different supplier from the
retrofit Eclipse+Kontron box. The three serials (Eclipse · Kontron · Astronics) share a
`.satcom-serial` class: **10px, tight padding, one-line body, wrapping heads** so the third
column adds ~40px rather than a full column (the table was already ~1281px at 1280, so it
now scrolls ~47px — acceptable on the HSCROLL table). **Supplier-specific N/A (v2.96, user):**
`satcomRows()` derives `isAstronics = ac.type === 'A321XLR'`; the serial columns that do not
belong to a box's supplier render a static grey **N/A** pill (`.sn-na`) via `serialCell()`,
in read AND edit mode (no input) — Eclipse/Kontron N/A on an Astronics box, Astronics N/A on
a legacy box (and on any off-wing/unassigned box, which default to legacy). ⚠️ **Eclipse
S/N shows without its `SN_` prefix (v2.107, user)** — `eclipseSnDisplay()` strips the leading
`SN_` for **display only** (`SN_066` → `066`), threaded through `serialCell`/`idCell` as an
optional `fmt`; the **edit input keeps the raw stored value**, so a save never loses `SN_`,
and the record, edit field and search haystack all keep the full form. The cell's `data-sort`
uses the stripped value. Astronics/Kontron serials are untouched. ⚠️ **Add MODMAN modal
(v2.96):** `syncAddModmanSerials()` greys the non-applicable serials for the chosen airframe,
and the **required identifier follows the supplier** — Astronics S/N for an XLR box (it has no
Kontron), Kontron S/N otherwise — with dedup keyed on whichever applies; only the applicable
serials are written. ⚠️ **New on-wing box defaults (v2.104, user):** a non-spare box written
by the modal now starts `commTaurus`/`commHughes` = **`todo`** (IPHO left Disabled, no
`iphoStatus` written), so a freshly-assigned tail begins un-commissioned — not the `active`→
`done` `defComm` default. Comments was
**removed** (v2.77) and replaced by the Commissioning pair. **Removal Date moved**
(v2.77.2) from the far end to the front of MODMAN Details, between Install Date and Eclipse
S/N, so install → removal reads left to right; its head wraps to two lines
(`.satcom-rem-head`) to stay as narrow as a date. **IPHO** (added v2.78.0 as a standalone
"IPHO Mode" column) **moved INTO the Commissioning Status box** (v2.79.0, user) as its
leftmost sub-column and was renamed just "IPHO" — the box now spans **three** columns
(IPHO · Taurus · Hughes); see its own paragraph below. **Grouped two-row headers** name
the modules with the `.has-grouphead` machinery — Taurus Old a muted slate, Taurus New
Gilat indigo, Hughes `#005DAC`, plus two v2.77 masters: **MODMAN Details**
(`.satcom-group-details`, `#08492a`, now `colspan=6` over `#`/install/removal/**three
serials**) and **Commissioning Status** (`.satcom-group-comm`, teal `#0f766e`, `colspan=3`).
`publishGroupHeadHeight()` measures whichever grouped table is on the **active** tab.
⚠️ **`data-col` must equal the DOM cell index** — `sortTable()` uses it directly — so the
body td order is authoritative (0-indexed, after v2.95's Astronics insert): Install 1,
Removal 2, Eclipse 3, Kontron 4, **Astronics 5**, Taurus-Old 6/7, Taurus-New 8/9, Hughes
10/11/12, Aircraft 13, Status 14, IPHO 15, then the two commissioning cells 16/17 (those two
are NOT sortable — no `data-col`; IPHO at 15 IS sortable). ⚠️ v2.95's insert re-numbered
every `data-col` and `sortTable(...)` arg from 5 onward (and the two rowspan heads Aircraft
12→13, Status 13→14) — the reminder below is not theoretical. Any column insert/move
re-numbers every `data-col` and `sortTable(...)` arg after it.

The **group dividers** are a left border on the first column of each group
(`.satcom-group-start`); the Hughes block is closed on its right by that same class on the
**Aircraft** column. The **Commissioning Status is a boxed triple column** (v2.79, was a
double before IPHO joined): `.satcom-group-start` on its left edge — now the **IPHO** cell,
moved there from the Taurus cell in both head and body — and `.satcom-comm-end` (a right
border) on the Hughes cell, with the Taurus cell borderless between them: one box, three
inner columns (IPHO sortable, the two commissioning pills not).

⚠️ **A removal date DERIVES Removed status** (v2.76.4). `satcomRows()` returns
`removed`/`ex-TAIL` whenever a removal date is present, whatever the stored status — the
user asked for a removal date to mark a box removed rather than having to also set the
Status dropdown. In edit mode, `handleSatcomEdit()` auto-marks Removed when a removal
date is typed (and repaints), and clears the removal date when a non-removed status is
picked, so the two can never contradict. The three legacy `removed` entries have no
dates and are untouched. **Removed wins over Fault**, the same convention as SIM: a dead
box that was removed reads REMOVED, with the fault in the comment.

Status colours reuse the SIM badge classes (`sim-active`/`sim-fault`/`sim-unused`/
`sim-removed`); the active status is labelled **ACTIVE** while the Removal Date column
shows a small **On-Wing** pill (scoped `#satcomTable .sim-onwing`, `nowrap`, 9px) meaning
"no removal date yet, still on the aircraft" — the two used to both say On-Wing and read
as one fact twice. Install Date is the three-tier build order + four date modes the SIM
register uses; every other column goes through `sortTable()`. **Public** (see Tabs).

**Commissioning (v2.77).** Two pills per box, one per antenna, tiny (the ON-WING scale).
`SATCOM_COMM` is the two EDITABLE states (`done` green, `todo` amber); a third, `na` grey
(`SATCOM_COMM_NA`, via `satcomCommMeta()`), is **derived** for spare/removed boxes and
wins over any stored value — a box off an aircraft has no commissioning state, so it shows
a static N/A pill and offers no dropdown (only an on-wing box is editable). It is
**never written**, so the rules stay `done|todo`. `renderSatcomWidgets()` is now **one row**
of five: Active/Spare/Removed (/register) and Taurus Comm./Hughes Comm. (/active) — Fault
and Both were dropped at the user's request.

**Filter bar (v2.77.3; reworked v2.94, user).** Quick pills are **Active · Spare · Removed ·
To-Do**. Bar filters are now just **Status + Commissioning** — the separate IPHO dropdown was
**removed** and folded into Commissioning (v2.94).

⚠️ **To-Do is whole-bar exclusive (v2.94)** — the old sticky per-axis behaviour was dropped.
It is no longer the `comm` axis; it has its own **hidden `todo` axis** (rowValue `'yes'` when
either antenna is To-Do **OR** IPHO Disabled) driven by a bespoke `satcomTodoPick()` and the
generic `bar.exclusive` mechanism: the pill's click clears every other filter, and picking
*any* other pill/dropdown value clears it (`fbExclusiveClear()`, called from `fbQuickToggle`
and `fbPick`) — so exactly one of the four quick pills is ever lit. The free-text **search
stays orthogonal** (never clears To-Do; To-Do never wipes it).

**Commissioning is now per-module (v2.94, user).** Six options in one dropdown — **Taurus
To-Do·Done, Hughes To-Do·Done, IPHO Enabled·Disabled** — matched by a bespoke
`filter.rowMatch(row, sel)` (a new `fbRowMatch` hook: a filter with `rowMatch` overrides the
single-value membership test) that ORs the ticked states across the `commtaurus`/`commhughes`/
`ipho` dataset fields. N/A antennas/IPHO match nothing.

**IPHO (v2.78.0 as "IPHO Mode"; moved into the Commissioning box and renamed "IPHO" in
v2.79.0).** A column showing the **aircraft's top-level `iphoStatus`** (the
SAME field the Modem tab uses — one source of truth, not a modman field; the Software
tab's own IPHO Mode column was removed on 2026-09-01, see below). It is the leftmost column
of the Commissioning Status box (see the box paragraph above), now `data-col=15` (was 14
before v2.95's Astronics insert) and still sortable. `satcomRows()` looks up the
box's tail in `aircraftData`: a tiny green
**ENABLED** / amber **DISABLED** pill (`#satcomTable .status-badge.ipho-on/off`, auto-9px).
⚠️ **Applies to ANY retrofit box on wing OR any A321XLR (v2.104, user; was active-retrofit
only in v2.97)** — `iphoApplies = !offWing && (fit==='retrofit' || isAstronics)`. The
`&& Active` gate was dropped: a box assigned to a still-**In Retrofit** tail (e.g. ASO) read
a non-editable N/A and its mode could not be set, though In Retrofit is exactly when the box
is fitted. It now shows an editable cell **defaulting to Disabled**. **Grey N/A** (`.ipho-na`)
only for off-wing (spare/removed/unassigned) rows — no longer for not-yet-Active airframes.
Editable in Edit mode (Disabled/Enabled dropdown, `data-field="iphoStatus"`); a
staged value overrides the aircraft value so the pill updates before Save. ⚠️
`handleSatcomEdit()` now **repaints on an `aircraft` change** (v2.96) so switching a box's
tail flips the serial AND IPHO cells between value and N/A live. ⚠️ **Cross-entity write:**
`commitSatcomChanges()` splits `iphoStatus` out of the `/modmans` PATCH into a **second
`/aircraft` PATCH** keyed by tail (Enabled→`completed`, Disabled→`null`), mirrors it onto
`aircraftLive`, `rebuildAircraftData()`s, and repaints the Software tab. **Filtered via the
Commissioning dropdown** now (IPHO Enabled/Disabled options) — the standalone IPHO dropdown
was removed in v2.94. **No data migration was needed (v2.78)** — the 4 tails the
user wants Disabled (AS56, AS59, ASR, ASI) were already null and every other active
retrofit aircraft already `completed`. ⚠️ **User direction (2026-09-01):** Satcom is to
become the single source of truth for `iphoStatus`; the **Software IPHO control was
removed on 2026-09-01** (with the SES column, when the Software tab became
software-only). The **whole Modem tab** is still to be removed (not done yet).

⚠️ **TID ↔ Chassis-ID check (v2.77).** Taurus-New TID and Hughes Chassis ID encode the
same unit number; `satcomIdNum()` reads the significant digits (leading zeros ignored, the
run before `HNS` for a chassis) and `satcomTidMismatch()` flags a disagreement. When they
differ both cells render bold + underlined red (`.satcom-mismatch`) with a "TID and Chassis
ID Mismatch" hover note. Read-view only. Real mismatches exist (AS66, ASAC, ASAD).

**Column width (v2.77).** To cut horizontal scroll the STATUS badge was shrunk to the pill
scale (`#satcomTable .status-badge`, 9px) and Removal/Aircraft/Status/IPHO Mode/Commissioning
were pulled to content width with `.satcom-tight` (`white-space:nowrap; width:1%`); table
cell padding is `7px 9px`. The Removal Date and IPHO Mode heads override that nowrap
(`.satcom-rem-head`, `.satcom-ipho-head`, `white-space:normal`) so the head wraps to two
lines while the body pill/date stays on one. ⚠️ `width:1%` + `nowrap` is the
shrink-to-content idiom — it does not mean 1% wide.

### 1. Overview

starts with the Timeline (calendar strip + grouped-by-date
list). One divider per day, nothing between aircraft. Beware
`.timeline-items li`: it must stay `.timeline-items > li`, or the descendant
match hits nested per-aircraft `<li>`s and double rules return.

**The control row is the shared filter-bar component** (v2.86.0, user), exactly
like every table tab — `.tl-controls` holds a `.fb-filters[data-bar="timeline"]`
plus the sort group and a Reset button. The bespoke `.tl-kind-pills` /
`.tl-kind-menu` twin, the 4-step pill shedding and the `timelineKindFilter` /
`setTimelineKind` / `applyTimelineKindFromBar` / `renderTimelineKindPills`
machinery are all **gone** — the component renders the quick pills, the `Show`
dropdown (single-select) and the collapsed button, and `renderTimeline()` reads
the kind from `fbSel('timeline','kind')` (empty = All) and the query from
`fbQuery['timeline']`.

- **Quick pills:** Software · Hardware · Media (≥980px). Activation, Maintenance
  and Operational live in the `Show` dropdown. `TIMELINE_KINDS` is still the one
  definition of the set; Maintenance was added as a filter option in v2.87.0.
- **Search** matches an aircraft tail, a kind word, or any word a row renders —
  built by `timelineHaystack()` over tail/kind/type/location/title/sub/ops.
  ⚠️ This bar's `apply` re-renders the whole Timeline, so `renderTimeline()`
  **skips its own `fbRender('timeline')` while the search box is focused** — an
  `innerHTML` rebuild would drop focus every keystroke (the trap `fbSearchInput`
  exists to avoid; table bars dodge it because their apply only re-filters rows).
- **The sort group** still sheds its own labels in steps
  (`Newest First → Newest → New → a bare arrow`, at 689/619/589px) — those are
  independent of the component and unchanged.

**Focused view (v2.87.0, user — reduce clutter).** The moment a kind or search
takes hold *while the Overview is the active tab*, the global KPI widgets
(`.global-widgets`) and the Pinned banner hide and the page scrolls to the
Timeline, leaving only the filtered result. Reset (or clearing the search) brings
them back. Load-bearing:
- `syncTimelineFocus()` toggles widget + pinned **visibility** and is idempotent;
  it runs at the end of every `renderTimeline()` **and** on every `switchTab()`,
  so a timeline filter left set never blanks the widgets on another tab.
- The Pinned banner's show/hide moved OUT of `renderTimeline` — that block only
  stamps `pinnedEl.dataset.count`; `syncTimelineFocus` decides display.
- `applyTimelineFilters()` (the bar's `apply`) grabs the scroll **once**, only on
  the default→focused transition, so a second keystroke does not yank the page.
  A background `renderTimeline()` (a data stream) updates visibility but never
  scrolls.

**Reset** uses the project-wide `.icon-btn`/`.reset-btn` pattern — see *Filter
bar → The Reset / icon-button pattern*. `resetTimeline()` clears the kind, the
search and the sort (back to Newest First), which drops the focused view.

**The calendar strip is a four-level drill-down** (v2.112–v2.114, user) so it
cannot grow without bound: **year → month → week → day**. It is built from the
filtered `dateKeys` inside `renderTimeline()`, grouped `year → month → day`.
- **Year tile** (`.cal-tile-year`, brand-green header, stacked-pages box-shadow):
  earlier years fold to one tile; the current year is open (its months on show).
  State: `timelineYearOverrides` / `timelineYearIsOpen()` (default open = current
  year) / `toggleTimelineYear()`. Year groups are fenced by `.cal-year-sep`.
- **Month tile** (`.cal-tile-group`, blue header): a past month folds/opens via
  `timelineMonthOverrides` / `timelineMonthIsOpen()` (default open = current
  month) / `toggleTimelineMonth()` — plain `›` sep + all its days.
- **The CURRENT month is special** (`.cal-tile-current`, faint green accent): it
  never fully collapses — it opens on **this week only** (Sunday-start, Saudi),
  older days folded, and `toggleCurrentMonthFull()` (state
  `timelineCurrentMonthFull`) swaps to the whole month, **split week by week**.
  Caret says which: `▸` this-week, `▾` whole-month. The tile's sub-line reads the
  live week number (`WEEK 37`) in week view, `N days` in full view.
- **Week markers** (`.cal-week-sep`, "W" over the number) front each week's run of
  day tiles. Weeks run **Sunday→Saturday**: `weekStartSundayISO()` keys a day to
  its week, `weekNumberSunday()` is the Sunday-week-of-year (week 1 contains 1 Jan).
  `curWeekSunday` is the **most recent** week that has activity, so an empty
  current calendar week never blanks the strip.

⚠️ **Tile aspect ratio (v2.116).** The tiles are fixed-width; the sub-line
(`.cal-tile-month`) and count (`.cal-tile-count`) are `white-space:nowrap` (9px,
tight tracking, ellipsis) so `12 MONTHS` / `10 DAYS` cannot wrap and stretch the
tile tall-and-thin. `body { text-size-adjust:100% }` stops mobile pinch-zoom
font-boosting, which was the real trigger for the reflow.

**Reset doubles as Back-to-top** (v2.115, user). `#timelineResetBtn`'s onclick is
`timelineResetOrTop()`: past `TIMELINE_TOPBTN_AT` (500px) of scroll on the
Overview, `syncTimelineTopBtn()` adds `.to-top` — the button morphs to a green
`↑ Top` (label "Top", tooltip "Back to top") that scrolls to the top; at the top
it is `↺ Reset` again. Driven by one rAF-throttled `scroll` listener (registered
in the `load` handler) and re-synced on every `switchTab()` so it reverts off the
Overview. The pinned `.tl-controls` keeps it on screen throughout.

⚠️ **`timelineHaystack()` must fold in the MOD START / MOD END phase label**
(v2.111): a modification row's phase is drawn on the row from `modPhase`, not from
title/sub, so without adding `mod start` / `mod end` to the haystack a search for
either returned an empty Timeline.
### 2. Software

 (tab id is still `aircraft`) — **one** widget row of three cards:
a Middleware split (Completed left, Pending right, the two shares filling the track
— the same shape as the Fleet tab's SSID card) plus Jeddah and Riyadh. The version
each side accounts for sits **under** the bar in that share's colour, so neither
figure has to carry a version string beside it.
The split card lists the registrations still behind, which is the actionable part
and also matches the station cards' height. **Completion by Aircraft Type was
removed** (2026-08-23) — six cards restating what the table below already says.
⚠️ The strip holds two wrapper spans set to `display: contents`, because the version
card and the station cards come from different render functions; that is what makes
all three direct flex children so they size as one row.
Main table only — the retrofit active fleet's software. `SW_VERSIONS` is ordered
oldest-first and the **last entry is "latest"** — add a version there and it gains a
widget, an edit option, retitles the global card and demotes the previous one. No
other change needed.
⚠️ **The HBC+ table was pulled off this tab on 2026-09-01** (user) for a future
dedicated HBC+ page. The `<h3>` heading and `#hbcTable` markup are gone and the
`populateHbcTable()` call was dropped from the render path — but `populateHbcTable()`
and `hbcFleet()` are **kept**, the `#hbcTable` CSS is **kept**, and the `/fleet`
linefit data is untouched. Re-add a `<table id="hbcTable">` on the new page and the
renderer fills it unchanged.
**Middleware Install Date is column 1** (renamed from *Installation Date*,
2026-08-28) and **Install Location is column 7** (renamed from *Base*; it was column
9 before IPHO/SES were removed on 2026-09-01). The field behind each is unchanged —
`completionDate` and `completionLocation`.

⚠️ **The table opens NEWEST middleware install first** (user, 2026-08-28), not oldest
— it now answers "what was just done". **It is a BUILD order, not a column sort**, for
the reason Media and Modem are: descending on a date column floats the "no value"
sentinel to the TOP, because that sentinel is built for an ascending default. No row
in this table lacks a `completionDate` today, but **ASD and ASO do**, and they join it
the moment they go Active. `SW_DEFAULT_SORT` was deleted rather than left pointing at
an order the table no longer opens in.

**With no column sorted there is no arrow, so the header says `Newest first`** in
8.5px under the label, and stops saying it the moment a column sort is active. That
needs the headers to call **`sortAircraftTable()`** rather than `sortTable()` — the
generic one knows nothing about this note, the same shape as `sortModemTable()`.

⚠️ **The note is RE-CREATED, not just toggled.** `updateSortIndicators()` does
`th.textContent = label + arrow`, which destroys every child of the header — so a span
placed in the markup is gone the first time indicators run. `syncAircraftOrderNote()`
rebuilds it and must therefore run **after** `updateSortIndicators()`. It is keyed by
**class, never id**: `syncFrozenHeads()` clones the live `<thead>`, and an id in there
would exist twice in the document.

**Filters are Type and Location, plus a free-text search box** (IPHO and SES were
removed on 2026-09-01). ⚠️ **Status was removed at the user's request (2026-08-28)** —
the whole fleet is completed, so it could only filter to everything or to nothing. The
Status **column** stays; `row.dataset.status` is left in place and is now read by
nothing. ⚠️ **The IPHO and SES filters and their columns went on 2026-09-01** (user):
this tab now tracks only the software components. `sesMigrationValue()` was deleted with
them. IPHO stays filterable/editable on the Satcom tab; `mg101Status` (the
SES/MG101 field) is left in the data but has **no editor anywhere now** — it awaits a
home on a future modem/SES page.
The **search box** is `search:` on the aircraft bar; rows carry `row.dataset.search`
(registration + software version + type + install location), the same mechanism the
SIM/Satcom bars use. `fbPresentOptions()` stays — the Fleet bar still uses it.

⚠️ **Cell padding on this table is 8px, not the 10px `#hbcTable` keeps.** It dates from
when the table had **eleven** columns and measured **1197px against a 1165px wrapper**;
dropping IPHO/SES on 2026-09-01 left **nine** columns with room to spare, so the 8px is
no longer needed for fit but is **kept** so the table and its frozen-head copy match.
⚠️ **It is written TWICE on purpose**: `#aircraftTable` for the table (an id beats a
class, and an id rule was already there) and `.sw-compact` for the **floating
frozen-head copy**, which inherits className and never id. Change them together or the
copy pads differently from the data under it.

Installation date carries a `25d` age pill from the same `activationAge()` the
Fleet tab uses — deliberately the identical treatment, so the two tables read the
same way. The field behind it is **`completionDate`**, unchanged; only the column's
label and position moved. Undated aircraft sort to the end on `99999999` and read
*Not set*, which today is exactly the four still behind on middleware.
**OTA PATCH#2 is column 2** (renamed from *OTA Patch Date* on 2026-09-01),
immediately after Middleware Install Date, because the patch is pushed over the air
*after* the middleware load — the two read as one sequence. Only the label changed;
the field is still **`otaPatchUTC`** on `/aircraft/{tail}`, top level beside
`completionDate` rather than nested, for the same reason `ugoVersion` is.

⚠️ **It is a full ISO stamp, so it carries the Media table's two traps**, which the
other date columns on this tab do not: `activationAge()` parses `DD-Mon-YYYY` or
`YYYY-MM-DD` only, so the stamp is **sliced to its first 10 characters** or the pill
silently never draws; and `dateSortKey()` returns **14 digits**, so the undated
sentinel is `99999999999999` — an 8-digit one sorts unpatched aircraft to the FRONT.

**Stored ISO, displayed and typed DAY-FIRST.** `parseOtaStamp` / `toOtaInput` /
`readOtaField` mirror `fmtDate` / `toDMY` / `readDateField` exactly, and nothing else
parses this value. `parseOtaStamp` round-trips through a real `Date`, so `31-02` and
`25:00` are rejected rather than rolled forward, and **`08-17-2026` is rejected** —
a month-first entry cannot get in. ⚠️ On `false` the handler returns **without
staging**, so a typo cannot clear a stamp that was already good.

⚠️ **The age pill sits BELOW the date, beside the time — not inline after it.**
Inline, the column measured 140px and pushed the table from exactly fitting its
wrapper (1165px at a 1280px viewport) to 1198px, so a laptop gained a sideways
scroll it never had. Stacked it is 102px and the table fits again. This is the same
fix, for the same reason, as the Modem tab stacking its dates above their pills.
**Re-measure if anything is added to this table** — it fits with 0px to spare.

40 aircraft carry a patch, which is exactly `swFleet()`. The four without are the two
linefit (own table) and the two In Retrofit — so the column has no blanks today, and
the "Not set" branch is what a newly activated aircraft will show.

**OTA PATCH#3 and OTA PATCH#4 are columns 3 and 4** — `otaPatch3UTC` / `otaPatch4UTC`
(#4 added v2.227.0, user 2026-10-21), each a copy of the #2 column in every respect:
ISO stamp, fourteen-nine sentinel, sliced date/age/time stack, `readOtaField` edit,
own `.validate` rule in `database.rules.json`. The table is now **11 columns**
(Aircraft → 5 … Comments → 10). A new patch reaches **eight places** — rule, header,
row cell, `handleAircraftEdit` field test, `AC_MOVE_AC` re-key list, `renderSwVersionWidgets`
card, `avrDossierRows` + `swLabels` (AVR), and the Timeline OTA pass — `fn.sh --grep
otaPatch4` lists them. ⚠️ **#4 tipped both widths at 1280px**: the table measured 1164px
in a 1163px wrapper (fixed by `#aircraftTable .col-comment` min-width 180→168) and four
completion cards at 320px measured 1320px in a 1165px strip (fixed in
**`.sw-strip .media-widget`**, 320→270 — the rule that pins the width; `.sw-split`'s
min-width is overridden by it and changing it does nothing). A fifth patch will need
both re-measured.

⚠️ **The label says "Installation" but the field is the software COMPLETION date.**
On this tab that reads correctly — it is when the middleware was installed — but do
not confuse it with the Fleet tab's **Install Site** (`retrofitLocation`, where the
physical equipment went on) or with `retrofitStart`/`retrofitEnd`, the grounding
window. Three different facts; only this one is about software.
### 3. Media

monthly media loading for the main fleet only (linefit excluded).
Columns: `# | Loading Date | Aircraft | Type | Status | Media Loaded | UGO | TILES | Comments`.
**Loading Date is column 2 and the default sort**, oldest first
(`MEDIA_DEFAULT_SORT`), with the same `activationAge()` pill the Software and Fleet
date columns carry. The field is `media.loadedDateUTC`, unchanged.
⚠️ **Two traps here that the other two date columns do not have**, both because this
value is a full timestamp rather than `DD-Mon-YYYY`:
`activationAge()` parses only `DD-Mon-YYYY` or `YYYY-MM-DD` and returns `''` for
anything else, so the stamp is **sliced to its first 10 characters** before being
passed — without that the pill silently never renders. And the undated sentinel is
**fourteen** nines, not eight: `dateSortKey()` turns a real value into a 14-digit
number like `20260808123319`, so a shorter sentinel would sort aircraft with no
media to the FRONT instead of the end.
The cell keeps its `YYYY-MM-DD HH:MM UTC` format rather than the `DD-Mon-YYYY` used
everywhere else — the load time is operationally meaningful here, and that predates
this change.
UGO and TILES are editable in the tab's Edit mode; an empty box clears the field,
which is how an aircraft is marked as not having it at all. A value that does not
match the rules' pattern is refused at the input and never staged, so it cannot take
the atomic save down with it.
### 4. Activity

(tab id is still `maintenance`, like Software's is still `aircraft`.)

⚠️ **Fully redesigned v2.117–v2.121 (2026-09-10).** The old aircraft-first two-pane
(`renderMaintList` / `renderMaintDetail`, `.maint-split`) is **gone** — those functions
still exist but are unused. The tab is now the **activity repository + Aircraft Visit
Reports (AVR)**, and it is **public** (removed from `RESTRICTED_TABS`; viewers see
PUBLISHED reports read-only, editing gated on `canEdit()`). See the memory note
`activity-avr-redesign-v2117` and CHANGELOG v2.117–v2.121 for the full shape. In brief:

- **`renderMaintenancePage()`** now runs `fbRender('maintenance')` → `renderActivityFeedOnly()`
  (the bar's `apply`, so search keeps focus) → `renderAvrExtras()`. `avrView` toggles the
  two feeds (`setAvrView`); `avrSyncBarFilters()` flips each filter's `hidden` per view
  (Kind for the repo, Mode/Status for visits).
- **Activities view (default)** — `renderActivityRepo()` renders the whole
  `timelineActivities()` set (via `timelineRepoEntries()`) grouped by date. **Every row
  (v2.132) gets a 📋 add-to-report button** via one unified `openAddToReportMenu(event, key)`
  (replaced `openAssignMenu`): `/activities` rows (carrying `actId`) link by
  `assignActivityToVisit` → `/activities/{id}/visitId`; derived rows PIN by
  `repoEntryKey()` into `/avr/{id}/pins` (`pinDerivedToVisit`/`unpinDerived`).
  `renderRepoRow` registers each row in `repoRowByKey` so the menu can resolve a derived
  row. `visitsContaining(x)` decides the green **AVR ref chip** — which is now a
  `<button>` that opens the report as a PDF in a new tab (`printAvr`) — and the menu's
  "already in report" marking. `/activities` rows also get ✏️ `openEditActivity`; derived
  rows still carry a source tag and are edited on their own tab.
- **Visit Reports view** — `renderAvrFeed()` / `renderAvrCard()`. A report's members
  (`avrReportMembers`) = the tail's derived Timeline events in the visit window PLUS its
  assigned activities PLUS non-SIM/MODMAN `/units` fit-remove events in-window (so a
  component R&R shows). Each expanded card carries the **aircraft dossier**
  (`avrDossierHTML`: specs, connectivity, installed serials with `removedUnits`, MODMAN)
  and a Print/PDF button (`printAvr` → `#avrPrint` + `body.printing-avr`). Add/Edit modal
  is `openAvrEditor`/`saveAvr`; "✨ Generate from activities" fills the summary
  (`avrAutoSummaryText`). The editor's Location block (v2.132) is airport → Area
  (Line/Hangar) → Old/New → stand/bay, toggled by `avrOnAreaChange`.
  - **The report template (`printAvr` + card, v2.132):** the "Work Carried Out" Details
    cell is ONE line — bold title then descriptors joined by ` · `, never `<br>`. The top
    block is one line only (aircraft · dates · location); the modification window lives in
    the renamed **Specifications** section (was Hardware, `avrDossierRows` unchanged) and
    reads `a.retrofitStart/End` (the Fleet retrofit fields, `node:'ac'`). The retrofit
    "Completion" row is labelled **Activation**.
  - **Report layout (v2.179–v2.184, `buildAvrReportDoc`).** Masthead `.mast` (navy title band +
    framed Report Reference, then the three leading facts Registration / Visit Date / Location,
    Type + Config as pills under the registration) → Summary / Report / Follow Up notes →
    one-line **Engagement & People** `.ep-bar` → **Aircraft & Configuration** (milestone strip
    `.cfg-strip` + 2×2 label⟷value `.spec-card`s via `kvRow`/`specCard`, report-only labels in
    `RPT_LABEL`) → Installed / Removed equipment → Work Carried Out. ⚠️ Activation inside the mod
    window (mod end = return to service) draws the proportional `.ms-prop` track. The Installed
    / Removed / Work-Carried-Out tables are wrapped in **`.tbl-card`**. **Removed Equipment is
    sorted oldest-removal first** (`equipRemoved` by `dateSortKey(toISODate(removed))`,
    tie-break install date then serial). ⚠️ `.tbl-card` uses `overflow:hidden` on screen
    (rounded corners) but **`overflow:visible` under `@media print`** — otherwise a long,
    multi-page table is clipped at the page edge instead of flowing. Small blocks (`.mast`,
    `.ep-bar`, `.cfg-strip`, `.spec-card`) keep `break-inside:avoid`; the table cards flow.
**Add New Activity** writes one `/activities` record and nothing else — the
aircraft history and the Timeline both derive from it.
**Every activity card carries ✏️ Edit as well as 🗑 Delete.** Edit reuses the same
modal — `prepareActivityModal()` builds it and `setActivityModalMode(id|null)` is
the only difference between the two — so a correction can never drift into a
second, slightly different set of fields. `addActEditingId` carries the mode and is
cleared on cancel, on backdrop close and on success, because leaving it set would
make the next **Add** overwrite whatever was last edited.

⚠️ **An edit PRESERVES the detail fields the form does not own.**
`ACT_FORM_DETAIL_FIELDS` lists the seven it does (`lruId`, `position`,
`removalReason`, `softwareName`, `version`, `modemType`, `commissioningResult`);
everything else on `details` is copied forward untouched. Rebuilding `details` from
the form alone would silently drop `shopStatus`/`shopRef`/`shopFinding` — written
weeks later by the Shop report — and would lose `recordType: 'baseline'`, which
would promote a serial record onto the Timeline. `loggedAt` is preserved too: it is
when the work was logged, not when the typo was fixed.

⚠️ **Editing never writes `/units`.** The serial inputs are disabled in edit mode
with a note pointing at the Serials tab. A serial is one physical box in the
register, and changing a fitted one is a *swap* needing a reason and a removed
unit — not a text correction. Re-running `unitWritesForActivity()` on an edit would
also mint duplicate units against an `activityId` the register already holds.
No rules change was needed: `.write` on `/activities/$id` is per-record, so a PUT
to an existing id was already allowed.
**Installed Equipment** is no longer a standalone panel — `aircraftFitment(a)` now
feeds the AVR **aircraft dossier** (with `removedUnits` per slot). The old widget strip
(Open Issues / Serviceable) and the aircraft-first maintenance-flag editing are gone from
this tab; the flag data (`maintenance.open`/`reason`) is still editable on the Fleet ✎
per-aircraft modal. Filters on the shared bar are now search + Type + Kind (repo) and
Mode + Status (visits) — no station filter (removed fleet-wide in v2.99).
**Operational History** (v2.101.0) is kept, now **fleet-wide** in `renderAvrExtras()`
(editor-only, under the Visit Reports view): every out-of-service period across the roster
(`opsPeriodsForAircraft` per tail), editable in place through the ops-period modal — see
*Operational state → Editable in the Activity tab*. These are **not** `/activities`
records; they read and write the `ops`/`opsLog` single source, so they cannot drift from
the Fleet column or Timeline.
### 5. Hardware

**v2.187.0: public** (read-only signed out), second in the menu. Sub-tabs: AIRCRAFT · ASSETS ·
SIM · **MODEM** (the former Satcom page, see above) · MODMAN · SERVER · KANDU · KRFU · ANTENNA
· CWAP. The paragraph below is the original v1 description.

the LRU catalogue on the left in two fit groups, the selected unit
on the right: profile, known issues, fitment, removed units. See *Hardware tab*
above. Serials are derived from `/activities` and never stored here.
### 6. Serials

the data-gathering surface for `/units`. One flat table, one row
per *fitment*, with **Record Installed** and **Record Removed** above it and CSV
export. Deliberately not another two-pane shell: the job is getting serials in
and completing dates later, not navigating a hierarchy. The date fields are
editable in place — that is where the backlog gets finished — and the "Dates
Outstanding" widget is the progress bar for it.
### 7. Fleet

owns the roster: add / edit / remove, incl. linefit. **Grouped two-row header**
(Satcom's `.has-grouphead` pattern, rebuilt v2.98.0–.2), three column groups:

- **Aircraft** — Tail (1, + a derived Flightradar24 link icon) · Type (2, tiny
  `.type-pill`) · **Delivery** (3, `dd-mmm-yyyy` + age pill, `deliveryLong()`) · Operations (4)
- **Connectivity** — System (5, `FLEET_SYSTEMS`: Eclipse/HBC+/GX/Inmarsat/Viasat/Thales/
  SITA, badge `sys-${sysSlug()}`) · Status (6, `fleetStatus`→Active/Inactive) · **SSID** (7,
  `wifiVisibility` Public/Hidden — column relabelled from SaudiaWiFi) · **Activation Date**
  (8, the programme default sort, `FLEET_ACT_COL`; date + age pill stacked via `.deliv-stack`
  since v2.100.0, matching Delivery)
- **Retrofit** — Mod Start (9) · Mod End (10) · Install Site (11) · **Fit** (12)
- then Comments (13) · Actions (edit only)

⚠️ **Column order and `data-col` indices have been renumbered twice** (v2.98.0 added
the groups, v2.98.1 swapped Connectivity ahead of Retrofit). `FLEET_AGE_COL = 3`
(Delivery, All-mode sort), `FLEET_ACT_COL = 8` (Activation, programme sort). If you
reorder again, every `data-col`, both constants, and `fleetDefaultSort`/`fleetView`
move together.

**Fit column reads six values** via `fitview` (see `/fleet` `scope`): Retrofit · Linefit ·
In Retrofit · In Scope · No Scope · Not Started, one editable dropdown
(`FLEET_FIT_CHOICES`) that `handleFleetEdit` decomposes into fit / scope / fleetStatus.
**Mod Start / Mod End** reuse `/aircraft` `retrofitStart`/`retrofitEnd`, **editable here
since v2.98.2** (slim `.mod-bar`; N/A for linefit; Mod End shows an amber **ONGOING** pill
when a start is on record with no end yet). A Fleet save therefore writes to **two nodes**:
roster fields (`fit`, `scope`, `system`, `fleetStatus`, `comments`) to `/fleet`, and
`activatedDate`, `wifiVisibility`, `retrofitLocation`, `retrofitStart`, `retrofitEnd` to
`/aircraft`. ⚠️ Empty `fit`/`scope`/`system`/`fleetStatus` commit as **null** (an empty
string fails the enum rules) — see `commitFleetChanges`.

The filter bar was rebuilt into the **"logical bar"** in v2.100.0 — **All / Active / AOG**
count pills, a **Type** dropdown with per-type counts, and one grouped **Filters** dropdown
(Fit / Status / Operational / SSID); typing bypasses filters. See *Filter bar → The Fleet
"logical bar"* for the full mechanics (`fleetView`, `fleetPillCount`, `grouped`/`__more`,
`searchClears`, the hidden `opsout` axis behind AOG). It keeps a **live `N aircraft` count
chip** (`extra()` + `syncFleetCount`; 45 programme / 99 All) and the Fit narrowing opens on
the programme (Retrofit + Linefit + In Retrofit; In Scope / No Scope / Not Started hidden
until All, a Type pick, or ticking one). A **`.th-order` "Newest first"** note sits under
the default-sort column and hides on manual sort (`syncFleetOrderNote`, after
`updateSortIndicators`; clicks route through `sortFleetTable`).

**Density + design language (v2.98.1–.2):** the whole table fits one laptop screen with
no horizontal scroll down to ~1265px — cell padding 5px, 9–10px pill/badge fonts,
comments clipped with hover title, all styled **by `.fleet-compact` class** (the frozen
head is a clone that copies className, never id). **Every header and value is
centre-aligned.** `.table-scroll-wrapper` now carries the shared soft border + radius
(`1px #e8ebee`, 10px — the same the filter bar and timeline blocks use), so all
page-level tables read as one system.

Removing deletes only the `/fleet` entry; `/aircraft` history survives, so re-adding
the registration restores it.

---

## Media module specifics

Editors type **one string** — `2026-08-16 04:22:00 (ME-SVA-UGO-0826)` — and
`parseMediaEntry()` derives all four stored fields. Seconds optional; source
parses with or without parentheses; bad input is flagged inline and never
staged.

⚠️ **A source ending in `DEV` is accepted and carries NO cycle** (user,
2026-08-26) — `ME-SVA-UGO-DEV` is the development/default load. There is nothing
to age it against, so it reads as **NO MEDIA**, but the **date is kept**: the day the
default load was activated is a real fact. `MEDIA_DEV_SOURCE` is the one test.
It therefore **sorts by its date, not to the end** — the end of the table is for
aircraft with no loading event at all, and a DEV aircraft had one.

⚠️ **`commitMediaChanges()` gates on `loadedDateUTC`, NOT on `mediaCycle`.** It used
to gate on the cycle, which meant a record without one was **silently dropped** — the
entry staged, Save reported success and wrote nothing. The cycle fields are written as
`null` for a DEV record, so an aircraft moving from a dated load to the default one
clears them rather than keeping a stale month.

- A cycle is **MMYY** (`0826`). `cycleSortKey()` maps it to YYYYMM so January
  correctly outranks the previous December; `previousCycle()` rolls the year.
  **Never compare cycle strings directly.**
- ⚠️ **Cycle `0526` is LIGHT MEDIA — the baseline, not a stale May load** (user,
  2026-08-25). It is the mini package carrying just enough for the wireless IFE to
  work, put on at installation before the aircraft joins the monthly cycle. Calling it
  *May 2026 / older* claimed a newly installed aircraft was months behind when it is
  simply not on the cycle yet.

  `MEDIA_LIGHT_CYCLE` is the one definition, `isLightMediaCycle()` the one test.
  `mediaStatusType()` returns **`light`**, checked **before** the latest/previous
  comparison so the baseline keeps its identity even in a month where it would
  otherwise count as current. **Keyed on the CYCLE**, so it follows the source string
  on its own — any record whose `mediaSource` is `ME-SVA-UGO-0526` parses to `0526` and
  is baseline.

  It ranks **second last, above only No Media**, in the widget strip *and* in the Cycle
  view list: it is not a point in the monthly sequence, so listing it between two months
  would misplace it. **Violet**, deliberately clear of the green/blue/amber
  progression, because the aircraft is not behind. (⚠️ Since v2.85.1 the **Current / Old**
  pills count Light Media as **Old** — "everything except the current running cycle,"
  the user's rule — even though its colour still says "not behind." The two are not in
  conflict: the pill answers *is it the current cycle?*, the colour answers *is it
  behind?*, and the baseline is neither.)
  ⚠️ The two records still store `mediaDisplay: 'May 2026'`. Nothing reads it for
  display — `cycleToDisplay()` derives the label — so it is superseded rather than
  wrong, the same way `simRoaming` is.

- **`MEDIA_CYCLES` defines each cycle's release date**, and that is all that is
  stored: `{ '0826': { size: '791 GB', start: '26-Jul-2026' } }`. ⚠️ **The END is
  DERIVED** as the day before the next cycle's start — September opening on 25-Aug is
  exactly what makes August run 26-Jul to 24-Aug. Storing both would let them
  contradict each other. Code, not data, like `SW_VERSIONS`: one line a month.

- **Two figures per cycle widget, and the difference is the point.** The figure and bar
  track the **live** count — aircraft on that media right now, which falls as they move
  on. Below the bar sit the window and a pill counting every aircraft that **ever** took
  it, which only rises. August will read fewer and fewer live while "35 loaded" stays
  true.
  ⚠️ **A missing log must never empty the strip.** A cycle any aircraft currently
  carries gets a card even with no log at all, its total falling back to the live count.

- **The Cycle view** (`cycleview`, `single: true`) is a VIEW, not a row filter. Empty
  means current media. Pick a cycle and every in-scope aircraft is listed against *that*
  cycle — takers with their date, the rest reading `NOT LOADED`, because the blanks are
  how a missed month is spotted. Read-only in that view: a save there would write a new
  load rather than correct the historical one being looked at.
  ⚠️ **A view change must REBUILD, not re-filter.** `applyMediaFilters()` only toggled
  row visibility, so picking a cycle did *nothing* — the rows still showed current
  media. Guarded on `mediaViewRendered`, exactly as the Modem table is.
  ⚠️ **Only cycles declared in `MEDIA_CYCLES`** are offered, plus the two out-of-cycle
  kinds. An older month with no release date has no window to view against — but its
  records, its count and its **widget** all remain.

- ⚠️ **The DEV load has no cycle code**, because the rules accept four digits only. It
  takes a **pseudo-cycle** (`MEDIA_DEV_VIEW`) used for views and counts and **never
  stored**; `loadCycleKey()` is the one place that mapping lives.

- **Missed months** come from `missedCycles(tail)` — the cycles between an aircraft's
  first load and now that it never took. July straight to September reports August.

- **The Timeline emits one row per LOAD**, not one per aircraft, which is what makes
  past entries persist. A derived **cycle-closed** row lands on each cycle's end date
  with the total and percentage — never stored, like the Activation milestone.
  ⚠️ Because a late load still counts toward its cycle (user's call), that figure can
  **rise after the close date**: it is the cycle's total, not a frozen snapshot.
  ⚠️ **No "late" remark on a load row** (user, 2026-09-29, v2.206.1). A post-close load
  (ASAA took September on 29-Sep because October disks were still being duplicated) is
  just that cycle's load on the Timeline. The MLR is where lateness is reported: it
  counts toward completion, is tagged Late in the log and named in the Finish line, but
  **Last aircraft / Roll-out / Content-to-last-aircraft use the last load INSIDE the
  window** (`lateLoads` vs `onTime` in `mediaReportData()`), or one straggler stretches
  the cycle's headline spans. A Light Media row is titled "Light Media", not
  "Media Light Media" (v2.206.2). A new aircraft typically shows Light Media then the
  running month within hours — both rows are correct.

- `mediaStatus` is **never stored** — it is relative to the newest cycle in the
  fleet, so a stored value goes stale the moment a newer cycle lands.
  `mediaStatusType()` derives it: latest (green), one month back (blue), older
  (amber), none (grey).
- Widgets are built from cycles actually present, newest first, and so is the Cycle
  view's option list. A new cycle creates its own widget and Cycle-view option with no
  code change (verified with a simulated September). ⚠️ **The Month row-filter (`cycle`)
  was removed in v2.85.0** — the Cycle *view* plus the search box cover picking a month,
  and it was a third dated-cycle control on one row. Do not reintroduce it without the
  user asking.
- ⚠️ **The widget strip starts at August 2026** (`MEDIA_WIDGET_MIN_CYCLE = '0826'`,
  v2.85.0, user). Dated cards older than that — July 2026 and earlier — are dropped from
  the **strip only**; their loads, counts, rows and Cycle-view option all remain. The
  gate is on `dated` in `renderMediaWidgets()`; Light Media (its own bucket) and No Media
  are not months and are not governed by it.
- **The No Media card carries no `N loaded` pill** (v2.85.0, user): No Media means
  nothing was ever loaded on those aircraft, so a loaded count is meaningless. `card()`
  takes a `hideTotal` flag; every dated cycle still shows its total.
- **Current / Old** are quick pills on a hidden `age` axis (v2.85.0–.1): Current = the
  latest running cycle, Old = **everything else**. See *Filter bar → Quick pills* and
  *Declaring one* (`hidden`, `quickAfter`).
- **Search** matches each row's tail, media part number (the `mediaSource` string) and
  month — the cycle code, full label and short label — via a per-row `data-search` built
  in `populateMediaTable()`. An aircraft with no cycle is searchable as "No Media".
- **`MEDIA_CYCLE_SIZES`** maps a cycle (MMYY) to its load size — `'0926': '884 GB'` —
  and is the one place to add next month. It does two jobs: it puts the size in a pill
  on that cycle's widget, and **a cycle listed there gets a widget before any aircraft
  carries it**, so a prepared load shows at 0/39 while it is being deployed. Sizes are
  optional; a cycle with no entry simply has no pill.
- ⚠️ **It must never feed `latestMediaCycle()`.** That stays derived from what is
  actually loaded — declaring September otherwise marks the whole August fleet a month
  behind, and `mediaStatus` is relative to the newest cycle *in the fleet*. An
  undelivered cycle renders as `upcoming` (violet), deliberately not `older` (amber),
  is left out of the Cycle view's options (it could only view an empty table), and
  flips to `latest` on its own once the first aircraft takes it.

---

## Maintenance

`maintenanceOpen(a)` reads `a.maintenance && a.maintenance.open` — the one place
"is this aircraft flagged?" is answered, for both the tab and the global card.
Denominator is the **active** fleet (`fleetStatus === 'active'`), so
stored/retired aircraft drop out — including their flags, if any survive from
before they were stored. The card is neutral grey at zero (`.alert-clear`) and
turns light red when anything is open.

The stored shape is deliberately small — only what the flag needs:

| field | values |
|---|---|
| `open` | boolean; **the** flag. Anything true here counts on the global card |
| `reason` | free text, ≤ 500 |
| `flaggedAt` | `YYYY-MM-DDTHH:MM:SSZ`, stamped on Save |

Clearing an aircraft writes `maintenance: null` rather than `open: false`, so a
clear aircraft carries no stale reason or timestamp. Re-saving a row that is
already open leaves `flaggedAt` alone — the clock does not restart on an old
issue. Never put `maintenance` and `maintenance/<field>` in the same PATCH:
Firebase rejects a multi-path update where one path contains another.

**Adding SSID status (or anything else) means editing `database.rules.json`
first** — `$other` is `false` under `maintenance`, so an undeclared field is
rejected outright. Then render it in `renderMaintDetail()`, the right-hand panel.
The drawer that used to hold this is gone; SSID could equally become an LRU on the
Hardware tab instead — that decision is still open.

`flaggedBy` was deliberately left out: `/aircraft` is world-readable, so storing
the editor's email would publish the team's addresses. Add it only if that is
acceptable.

Reserved: 🛠️ emoji is the Maintenance tab's.

---

## System status bar (the footer)

The old three-line footer is gone. In its place `.sysbar` is a compact capsule
strip — brand, version, aircraft count, sync age, visit count, environment —
mirroring the header's gradient and accent stripe so the page is bookended.
Clicking any capsule opens `#sysInfoOverlay`, a technical panel in three
sections (Build / Data / Usage).

- **Release identity has one home:** `APP_VERSION`, `APP_BUILD`, `APP_ENV`,
  `APP_DEPLOYED`. Bump those and the bar, the panel and the page title text all
  follow. Never write a version anywhere else.
- **Every figure is read from the existing helpers** — `projectScope()`,
  `middlewareScope()`, `mediaScope()`, `latestSwVersion()`, `latestMediaCycle()`.
  The panel's Software/Media Tracked are the same numbers as the global widgets;
  they are not a second copy.
- **`setSyncStatus()` kept its signature** — all ~20 call sites are untouched —
  but now drives the bar instead of a `<p>`. Healthy collapses to the breathing
  brand dot; warn and error open a capsule showing the message in full, because
  a failed save must never end up hidden in a tooltip. `syncLevelOf()` maps the
  old colour argument to the level.
- **`markDataSync()`** is called only where Firebase data actually lands (the
  initial fetch and the stream `put`/`patch`), not on local re-renders — that is
  what "Synced 2m ago" measures. It spins the arrows, throttled to one turn per
  1.2s so a burst of stream events is not a blur.
- **The visit counter counts once per browser session**, guarded by
  `sessionStorage` plus an in-memory `visitCounted` flag, so a reload or a second
  `initVisitCounter()` call cannot double count. Private mode reads the totals
  and counts nothing.
- Animation is decoration only; everything is disabled under
  `prefers-reduced-motion`.

The HBC+ exclusion note that the old footer carried was moved to the Overview's
`.footnote` block, and then removed altogether at the user's request in v2.7.0.
It was also stated in the Project Objectives list — itself removed in v2.127 when the
Overview became Timeline-only — but the HBC+ pair is still distinguished everywhere it
matters (the `Linefit` global-widget card, the Fleet `system` field). (The Software tab's
HBC+ table, which also carried it, was removed on 2026-09-01 for a future dedicated HBC+ page.)

---

## Header title fitting

`fitHeaderTitles()` measures the space the titles block actually gets — the header
minus the logo, the clock and four paddings — and scales the title and subtitle so
each stays on **one line**. A font size per breakpoint could not do this: the space
depends on more than the viewport, and "CONNECTIVITY FLEET STATUS" broke after the
second word on a phone.

Three things make it work and are easy to undo by accident:

- **Letter-spacing on `.header h1` is in `em`, not px.** Text width then scales
  exactly linearly with font size, so one pass lands on the answer. In px the fit
  would need to iterate.
- **`.header-titles` is `overflow: hidden` with `flex: 1 1 0`.** `overflow` is what
  lets `scrollWidth` report the text's full width while the box stays the width flex
  gave it. **Basis `0`, not `auto`** — with `auto` the block's base size is its whole
  nowrap text width, which makes the header wrap a line the moment it overflows.
- **It re-fits only when the available WIDTH changes.** Changing a font size changes
  the header's height, which fires the header's own `ResizeObserver`; without that
  guard the two drive each other.

**The titles are a direct child of `.header`, not of `.header-brand`.** That is what
lets them take a row of their own below **372px**, where the logo, the clock and 25
characters cannot share a row without the title dropping under 13px and clipping.
Stacking buys back ~100px of width — at 320px the title goes from a clipped 13px to
17.7px. `flex-wrap` is set **only** inside that media query, never by default.

Sizes are clamped: title 13–28px, subtitle 9–16px and never more than 0.68 of the
title, so it cannot grow to compete with it.

## Full bleed on a phone

The dashboard is a rounded white card floating on the green gradient — `body`
padding 20, `.container` radius 12 and a drop shadow, `.content` padding 30. That is
the intended look on a laptop. On a phone it cost **100px of a 375px screen (27%)**,
leaving 275px of usable width.

**Below 768px the frame is dropped entirely**: body padding 0, container radius and
shadow off, `.header` and `.sysbar` square, `.content` padding 30 → 12. Usable width
goes **275px → 351px (+28%)**, and 20px comes back at the top.

- **`.container` gets `min-height: 100vh` there.** The gradient behind it is no longer
  part of the design, so the white has to reach the bottom of a short page itself.
- **Scoped to phones deliberately.** Above 768px the frame costs the same 100px, but
  that is a small share of the width and the card-on-gradient *is* the design. A phone
  in landscape is ~812px and keeps it.
- The 768px cut matches the media query the mobile layout already uses; there is one
  block, not two.

## Horizontal strips — reachable without a touch screen

Seven things in this app scroll sideways: `.tabs`, `.cal-strip`, `.tl-kind-pills`,
`.table-scroll-wrapper`, `.media-widget-strip`, `.fb-filters`, `.quick-filters`.

⚠️ **Until v2.71.0 they were unreachable with a mouse.** They are swipeable on a
touch screen, which is why it went unnoticed for so long — but a wheel scrolls
vertically, and **five of the seven set `scrollbar-width: none`** so a phone shows a
clean row. On a laptop that left no scrollbar to drag and no gesture to make, so
whatever a strip hid simply could not be got at: the right-hand columns of the Modem
table, and the **Schedule and Sign in tabs** once eleven tabs no longer fit
(reproduced at 700px — both were off-screen with no way to reach them).

Two halves, and the first is the one that matters:

| | |
|---|---|
| `initHorizontalWheelScroll()` | turns a vertical wheel into horizontal scroll while the pointer is over a strip. Works with any mouse, changes no layout |
| the `@media (any-pointer: fine)` block | gives the scrollbar back on anything with a mouse, for discoverability |

⚠️ **A new sideways-scrolling strip must be added to BOTH** — `HSCROLL_SELECTOR` in
the script and the selector lists in that media query — or it is unreachable with a
mouse all over again. This is the same shape of trap as a new node needing four edits.

⚠️ **The wheel must be handed back at the ends.** If the handler swallowed every
event, a pointer resting over a table would trap the page and it would feel frozen.
It calls `preventDefault()` **only** while the strip can still move that way; at
either end the event passes through and the page scrolls. Verified on all eight
overflowing strips across five tabs.

⚠️ **A horizontal-intent wheel is left completely alone** (`|deltaX| >= |deltaY|`) —
a trackpad swipe and a tilt wheel already do the right thing, and intercepting them
would fight the browser.

⚠️ **`deltaMode` is not always pixels.** A wheel reporting LINES (`1`) or PAGES (`2`)
would crawl one pixel per notch; both are scaled.

⚠️ **The gate is `any-pointer: fine`, NOT `(hover: hover) and (pointer: fine)`.**
The latter asks about the *primary* pointer, so a touchscreen laptop — where the
mouse is exactly the problem being fixed — reports coarse and would have been left
with no scrollbar. `any-pointer` asks whether a fine pointer exists at all.

**The frozen table head follows for free.** The handler sets `scrollLeft`, which is
what a scrollbar drag does, and `window.addEventListener('scroll', scheduleFrozenHeads,
true)` is capture-phase precisely so a wrapper scrolling sideways is heard. No new path.

⚠️ **The in-app browser pane reports a COARSE pointer and no hover**, so the
scrollbar half of this cannot be verified there — `matchMedia('(any-pointer: fine)')`
is false in it. The wheel half is verifiable and was verified; the scrollbars need a
real mouse.

---

## Sticky header

The header is `position: sticky; top: 0` so the clock and fleet identity stay on
screen while the page scrolls behind. Two things make that work and are easy to
undo by accident:

- **`.container` must not have `overflow: hidden`.** An ancestor with it silently
  kills `position: sticky` on its children — the header simply never pins, with no
  error. The rounded corners it used to clip are now carried by `.header`
  (`12px 12px 0 0`) and `.sysbar` (`0 0 12px 12px`) themselves.
- **`z-index: 500`**, deliberately below the modal overlays (1000, and 1100 for the
  system information panel) so an overlay still covers the header.

**The nav is its OWN frosted sticky bar again (v2.128 — reversed v2.127).** `.navbar`
is `position: sticky; top: var(--header-h)`, pinned directly under the header, translucent
with a `backdrop-filter` blur. `publishStickyHeights()` publishes its measured height as
`--tabs-h` (NOT 0 — that was the v2.127 arrangement when the nav lived inside `.header`), so
`--sticky-top = --header-h + --tabs-h` places the filter bars under BOTH. The `is-stuck`
shadow is toggled on `.navbar` (the bar actually over the content) as well as `.header`.
`initStickyHeader()` publishes `--header-h` from the header's measured height and keeps it
current with a `ResizeObserver` — the header is a different height per breakpoint and
different again when the title wraps, so a hardcoded offset is wrong on most screens; the
navbar's `top` follows `--header-h`, and its own height is published as `--tabs-h`.

`.tabs` lives inside the frosted `.navbar` (dark ink on the translucent bar; the active tab
is a pill — `.tab-button.active` background, not an underline). It carries no opaque white
base. It stays horizontally scrollable, and is centred (`justify-content: center`) at ≥900px.

`initStickyHeader()` otherwise only toggles `.is-stuck` for the shadow, and only
when the state changes — the pinning itself is pure CSS.

### Pinned layers

There are two stacks, sharing the first two layers:

| page | stack |
|---|---|
| tables | header (brand) → **`.navbar`** (nav) → **filter bar** → table head |
| Overview | header (brand) → **`.navbar`** (nav) → **`.tl-controls`** → **`.cal-strip`** |

On the Overview the kind filter, the sort and the calendar all stay put and the
timeline runs behind them, so the date navigation is reachable from anywhere in the
list. `--tlctrl-h` is published for the offset the strip pins at, the same way
`--filterbar-h` is.

- **The strip needs its own opaque background** (`#fff`) — it had none, and rows
  showed through it as they passed behind.
- **The separation is a `box-shadow`, not a border.** A border would sit on the
  layout at rest as well, adding a line the design never had.
- **A horizontal scroll container can still be sticky itself.** `.cal-strip` scrolls
  sideways; that only governs where its own *descendants* would anchor, not whether
  the strip sticks.
- ⚠️ It costs **38% of a phone viewport** with the header and tabs (305px of 812px,
  leaving ~507px of list). That is the deliberate trade — the calendar is the
  navigation, so it earns the room.

The table stack is **header (brand + nav) → filter bar → table head**, each pinned under
the one above. Every offset below the first is a SUM, so `publishStickyHeights()` measures
and publishes `--header-h` and `--filterbar-h`; `--tabs-h` is now held at `0px` (the nav is
inside the header) and `--sticky-top` adds `--header-h + --tabs-h`. **It runs on every tab
switch as well as on resize**: at load the Overview tab is active and every `.filterbar` is
`display:none`, so a measurement then finds nothing to measure.

⚠️ **The table head cannot simply be `position: sticky`.** `.table-scroll-wrapper`
carries `overflow-x: auto` for wide tables, and CSS turns the *other* axis `auto` with
it — so the wrapper, not the viewport, becomes the scrollport a sticky `thead` anchors
to, and the head just scrolls away with the page. `syncTableFreeze()` measures each
table against its wrapper and sets `.is-overflowing`; a table that **fits** gets
`overflow: visible` and a frozen head, one that does not keeps its horizontal scroll
and an ordinary head. `.table-freeze` marks the **eight** page-level tables
(Software, HBC+, Media, Serials, both Schedule stations, 4G SIM, Fleet) — the Installed
Equipment and Hardware fitment tables sit inside detail panels and are left alone.

⚠️ **The wrapper's rounded corners are clipped by `clip-path: inset(0 round 10px)`,
NOT by `overflow` (v2.98.3).** A `border-radius` only crops when the box clips, and a
fitting table is `overflow: visible` (above) so the square-cornered head painted over
the rounding — every table that fit read as sharp while only the ones wide enough to
overflow (→ `overflow: auto`, which clips) rounded. `clip-path` crops paint to the
rounded box *without* being a scroll container, so it rounds the corners and leaves the
viewport-anchored sticky head untouched. Do not "fix" the rounding by changing the
fitting table's `overflow` — that re-breaks the frozen head.

⚠️ **A rowspan-2 head cell is a child of the FIRST head row**, so any `thead
tr:last-child th` styling silently skips it even though it reaches the same foot. The
sticky foot hairline had to add `thead th[rowspan="2"]` to cover Fleet's #/Comments and
Satcom's Aircraft/Status, or their bottom edge showed a bright gap (v2.98.5). Same trap
for a grouped-head divider: it needs the border on BOTH the group cell and the first
sub-cell of the block, or it renders only half the head's height (v2.98.4–2.98.5).

⚠️ **A capped, internally-scrolling pane was tried first and rejected.** Giving the
wrapper a `max-height` does make the head stick — but the page can still scroll past
the pinned filter bar, dragging the pane and its head up behind the header, and making
the pane sticky as well only moved the problem to the end of the page, where it is
released by its containing block and the head disappears under the filter bar. That is
the exact failure the freeze was meant to fix. Page-level stickiness keeps one scroll
for the document, and the head releases naturally when the table ends and the next
section begins.

**A sticky `th` drops out of border collapsing**, so rows show through a hairline at
its foot. The rule draws that line with a `::after` strip instead.

**A table too wide to fit gets a floating copy of its head instead.** There is no CSS
that pins a head inside a horizontal scroll container, so `syncFrozenHeads()` holds a
copy of the live `<thead>` at the pin line, clipped to the wrapper and slid sideways by
`-wrapper.scrollLeft` so the columns stay over their data. That is what gives a phone a
frozen head on a 1055px table in a 351px window.

- **The copy is made from the live `<thead>`**, so its sort arrows and `onclick`
  attributes are the real ones — clicking the copy sorts the table it belongs to, and
  the arrow updates.
- **Each `th` is given the live head's measured width and the copy is
  `table-layout: fixed`**, or it would size to its own content and drift.
- ⚠️ **A GROUPED head cannot be sized cell by cell.** `table-layout: fixed` takes its
  column widths from the **first row**, and a master head's `colspan` cell is divided
  **equally** across the columns it spans — which put the Modem copy up to **65px** out
  of step with its data. A **`<colgroup>`** of real widths, measured from a **body
  row** (the only row with exactly one cell per column), overrides that inference. It
  is guarded on `head.rows.length > 1`, so the eight single-row tables keep the per-`th`
  path they already work with. Verified at 0px drift on both.
- ⚠️ **`syncFrozenHeads` copies a table's className, NOT its id.** Style a table by
  `#id` and the floating copy gets none of it — it renders at the default font and
  padding, wraps differently, and is then clipped by a host sized to the live head. The
  Modem table's sub-headers lost their second line to exactly this. **Style a
  frozen-head table by CLASS.**
- ⚠️ **HIDDEN columns must be SKIPPED when building that colgroup, not measured as
  zero.** `display: none` removes a cell from the table structure outright — a table
  with four hidden columns has four fewer **columns**, not four zero-width ones — so a
  `<col>` per hidden cell puts the colgroup out of step with the copy and **every
  column after the hidden run collapses to zero**, leaving the floating head
  overlapping the live one. This stayed invisible until the Modem eye toggles gave
  something the ability to hide a column.
- ⚠️ **Do not force `white-space: nowrap` on it.** With the widths copied, the copy has
  to wrap exactly as the original does; forcing one line pushed "INSTALLATION DATE"
  straight through the next column.
- It is rebuilt only when the head's markup or widths change — a scroll must reposition
  it, never rebuild it — and the work is batched into a frame.

---

## The `#` column counts visible rows

`renumberVisibleRows(tableId)` rewrites the first cell of every **visible** row as
1..N. The number is a position in the list, not an identifier tied to an aircraft —
filtering the Software table to four aircraft numbers them 1-4 rather than leaving the
11, 24, 25, 33 they happened to occupy unfiltered, and sorting renumbers top to bottom
for the same reason.

Four tables have a `#` column: `aircraftTable`, `hbcTable`, `mediaTable`, `fleetTable`.
**Anything that changes which rows are visible, or their order, has to call it** — the
three `apply*Filters()` and `sortTable()` do. A row whose first cell has `colspan` is
skipped, so an empty-state row is never numbered.

## Conventions

- **The house style (v2.236.0, "Design system v3").** Every new UI uses it; never a new dark head or solid pill.
  - Font `-apple-system, BlinkMacSystemFont, 'Segoe UI', …` — buttons and inputs inherit it.
  - Tables: pale `#f7f9fb` head, 10.5px/800 grey capitals, 2px `#e6ecf1` head rule, `#eef2f5` row rules,
    `#f8fbfd` hover. Group heads = tinted band in the group hue + `inset 0 -2px 0` underline. No tint on the
    common-state row. Style by **class** (frozen-head copies drop the id).
  - Pills: soft tint + `box-shadow: inset 0 0 0 1px` ring (no size change). Hue = meaning (widget vocabulary).
    **Only AOG and an open maintenance issue are solid.** Round = status; rounded-rect chip = value.
  - ⚠️ Never put `line-height` on the base `.status-badge` — Fleet and the registers size theirs by padding,
    and a base line-height grew them 15→19px. Sibling pills in a row must measure equal (checked v2.236).
  - Filter controls are all 30px with one `#d7dee5` border.
  - ⚠️ SF Pro is ~4% wider than Tahoma. Re-measure any fit-to-1280 table with it at `width:1px` (natural width).


- **Regex escaping in `database.rules.json` is a trap that fails silently.** The
  file is JSON, so a backslash is written `\\` and *decodes* to one backslash. To
  match a literal dot the rule needs `\\.` in the file — `\\\\.` decodes to `\\.`,
  which the engine reads as *escaped backslash then any character*, and it then
  matches nothing you intended. This shipped and blocked every `swVersion` write on
  the Software tab; nothing in the deploy reported a problem, because the rules were
  syntactically valid. **After editing any rule containing a backslash, print the
  decoded string and check it**, then prove it against the live engine with a
  temporary `.write: true` test node before trusting it.

- **A date column's `data-sort` must go through `dateSortKey()`.** `sortTable`
  tries `parseFloat` before falling back to a string compare, and
  `parseFloat('2026-05-19')` is `2026` — so a raw ISO key made every date within a
  year compare equal, and date columns silently sorted by year only. `dateSortKey`
  strips the separators to give a real number (`20260519`). All four date columns
  use it.
- **Dates are always `DD-Mon-YYYY`** stored (e.g. `17-Aug-2026`) and **`dd-mm-yyyy`
  while being typed**. Never month-first — `03-04-2026` read the American way is a
  different day, silently, and that format appears nowhere in this project.

  ⚠️ **`<input type="date">` must not be used, anywhere.** Its display format follows
  the BROWSER's locale, so every date box was rendering `mm/dd/yyyy` on a US-locale
  machine no matter what the page stored — there is no attribute or CSS that overrides
  it. All 13 date fields are **text inputs** with a `dd-mm-yyyy` placeholder.

  Three functions carry this, and nothing else should parse a date:

  | | |
  |---|---|
  | `fmtDate(v)` | anything → stored `DD-Mon-YYYY`, or **null** when it is not a real date. Accepts the stored form, ISO, and day-first `dd-mm-yyyy` (also `/` and `.`). Round-trips through a real `Date`, so `31-02` and `29-02` in a common year are rejected rather than rolling into the next month |
  | `toDMY(v)` | stored → the `dd-mm-yyyy` an input shows |
  | `readDateField(el)` | what every handler uses: `''` for empty, the stored form when valid, and **`false`** when the box holds a non-date |

  ⚠️ **On `false`, a handler must return without staging.** A typo must never clear a
  date that was already good — that is why the check happens *before* the pending
  record is touched, not after.

  `parseScheduleUTC()` and `toISODate()` remain for sort keys and date maths and are
  unchanged.
- ⚠️ **An aircraft type never contains a space** (user, 2026-08-25), stored or
  displayed. The XLR pair were stored `A321-253NY XLR` and shown `A321 XLR`; both lost
  the space — stored `A321-253NYXLR`, shown **`A321XLR`**. The full Airbus designation
  is kept, because every other type carries its own (`-214`, `-211`, `-251NX`, `-343`).

  **Three places hardcode a type string and must move together**: the fallback roster,
  `TYPE_PILL_COLORS` and `TYPE_SHORT_LABEL`. Nothing else does — every type dropdown
  and filter builds its options from the roster's own distinct values, so they follow
  the data on their own.

  ⚠️ **`typeFamily()` is the thing to check when a type is renamed**, because CWAP
  quantity hangs off it. It matches on the **A32x prefix**, not a subtype list, so a
  rename within a family cannot disturb it — but a rename that changed the prefix
  would silently drop the aircraft to `qty` (1), which is why the family rule exists.
- All times UTC/Zulu.
- No external scripts. Keep it that way.

---

## "quick resume nsg dashboard" — the session start

CHECKPOINT's bookend. The keyword is **"quick resume nsg dashboard"** — the reusable
form is *"quick resume &lt;project&gt;"*, so the same habit works for other projects.
It means: *bring yourself up to speed and tell me where things stand, loading only
just enough to begin.* Two steps, no asking:

0. ⚠️ **`cd` here first — a session does not open in this repo.** New chats open in
   `/Users/rizwanmujawar/Downloads/Claude Projects/Saudia Reports`, the **NSG IFEC
   Fleet Portal** — a different app, with its own `index.html` and `scripts/` to
   mislead you. Nothing below is reachable until you move:
   ```bash
   cd /Users/rizwanmujawar/Downloads/saudia-fleet-dashboard
   ```
   ⚠️ **This is why resume failed on 2026-08-30**, on a checkpoint that was otherwise
   perfect. A close-out being complete does not make it *reachable*; the `cd` is what
   makes it so, which is why it is step zero in all three places the protocol lives —
   here, `CLAUDE.md`, and the assistant's memory.
1. **Run the one start command:**
   ```bash
   ./scripts/quick-resume.sh
   ```
   Its whole output (~450 tokens) IS the start: where you are, version + git state,
   the load-bearing guardrails, and the on-demand menu. Read-only. **Do not read
   `CLAUDE.md`, this handoff, or the runbook to begin** — that is the whole point.
2. **Report one line** — version and commit, tree clean/dirty and in sync — then ask
   what to work on, pulling only the section the work touches.

⚠️ **"quick resume" replaces the old one-word RESUME**, which read `CLAUDE.md` whole
and then ran the full `resume.sh`. The full network check — the 12 deployment checks,
live-vs-local hash, live figures read fresh, latest snapshot — is still `resume.sh`,
now run on demand and before a deploy, not to answer "where do I start".

⚠️ **DO NOT READ THIS DOCUMENT AT SESSION START.** It is a reference manual —
~38,000 tokens, a quarter of a context window gone before any work begins, which
is what this instruction exists to stop. RESUME used to read it whole and that was
the single biggest waste in the project. Pull the one section the work needs:

```bash
./scripts/doc.sh --list           # every section, with its token cost
./scripts/doc.sh "media module"   # ~1.7k tokens instead of ~38k
```

⚠️ **The same applies at CHECKPOINT.** Update the sections you touched, reading
each with `doc.sh` first. Opening the whole file to edit one paragraph costs the
same quarter-window.

⚠️ **The figures in this document are a shape, not a value.** The user edits live,
which is exactly why `resume.sh` re-reads them; never quote the doc as fact.

⚠️ **If the script flags anything, say so before changing anything.** It exits
non-zero when the tree is dirty, the branch is out of sync, a check fails, the live
hash differs, or there is no verifiable snapshot.

**Where the trigger is recorded.** A fresh session only knows what it auto-loads, so
the "quick resume" protocol is written down in three places deliberately:

| | covers |
|---|---|
| `CLAUDE.md` in this repo | any session started **in** the repo — and it is committed, so it survives a clone. It is the fuller briefing; `quick-resume.sh` is what a session actually runs to begin |
| the user's project memory (`resume-code-word`) | sessions started from the user's usual working directory |
| this section | the human-readable source both of those point at |

⚠️ **Keep the three in step.** They are one protocol written three times because
each is loaded in a different situation; a change to the steps has to land in all
three, the same way a new node is four edits.

### Why the briefing is CLAUDE.md and not a fourth document

The obvious move was a new `BRIEFING.md`. It was rejected: `CLAUDE.md` is already
auto-loaded when a session starts in the repo, so a separate briefing would have
been a **second home for the same content** — the exact duplication this project
removes everywhere else. One file, loaded automatically in the repo and read
explicitly from anywhere else.

**Session-start cost, measured over two rounds:**

| | 2026-08-28 before | 2026-08-28 after | 2026-09-03 "quick resume" |
|---|---|---|---|
| what a start reads | handoff + runbook, whole | `CLAUDE.md` whole + `resume.sh` | `quick-resume.sh` output only |
| tokens | **~52,000** | **~3,300** | **~450** |

The first cut (~52k → ~3.3k) came from three things: the change log left for
`CHANGELOG.md` (~10k, and `git log` already had it), the runbook became on-demand
(~3.4k, a break-glass procedure), and the handoff stopped being read at all in
favour of `doc.sh` (~38k). The second cut (~3.3k → ~450) stopped reading `CLAUDE.md`
whole at start too: `quick-resume.sh` carries the load-bearing guardrails inline and
everything else — the reasons, the full network state check — is pulled on demand.

⚠️ **Perspective: the ~450 tokens is a rounding error against the session baseline.**
The tens of thousands of tokens a fresh chat spends "before work" are the Claude Code
harness itself — system prompt, the skills/plugins catalogue, MCP server
instructions, tool schemas — and no change to this protocol can shrink them. The one
way *resume* can still blow up is a session reading `PROJECT_HANDOFF.md` whole (~38k);
that mistake is what every ⚠️ above exists to prevent.

## "CHECKPOINT" — the one-word session close

When the user says **CHECKPOINT** (alone or in a sentence), it means: *wrap this session
up so it can be resumed cleanly in a fresh chat.* Do all four, in order, without asking:

0. ⚠️ **`cd` here first** — see the same step under *"RESUME"*. A session opens in the
   NSG IFEC Fleet Portal directory, not this one.
   ```bash
   cd /Users/rizwanmujawar/Downloads/saudia-fleet-dashboard
   ```

1. **Back up the data.**
   ```bash
   FLEET_BACKUP_DIR="$HOME/Documents/fleet-backups/$(date -u +%F)-session-close" ./scripts/backup.sh
   ```
   Check the output lists **every** node — a node missing from `backup.sh` is a silent
   hole in the snapshot.

2. **Bring the documentation current — section by section, not file by file.**
   ```bash
   ./scripts/doc.sh "data model"     # read just what you are about to edit
   ```
   Update *Where things stand* (in `CLAUDE.md` if the shape of the project changed),
   the data model, the affected tab sections, `CHANGELOG.md`, and — most valuable —
   any ⚠️ lesson that cost real debugging time. Write what would have saved that time.

   ⚠️ **Do not open the whole handoff to edit one paragraph.** It is ~38,000 tokens;
   that is the cost this whole arrangement exists to avoid, and it is just as real at
   close-out as at start.

   ⚠️ **A change to the RESUME or CHECKPOINT steps lands in THREE places** —
   `CLAUDE.md`, the user's project memory (`resume-code-word`), and this section.

3. **Verify and deploy.** `./scripts/resume.sh` must come back **All clear** — that
   covers the 12 checks, a clean tree, everything pushed, and the live `index.html`
   hash matching local. Never report a deploy from build status alone.

4. **Say that the next session starts with "quick resume nsg dashboard"**, and name anything
   left unfinished. Nothing else needs to be carried across by hand — the protocol,
   the working agreements and the state check all live in the repo now.

⚠️ **CHECKPOINT is a close-out, not a stopping point.** Finish whatever is in flight
first, or say plainly what is unfinished so the next session picks it up.

## Resuming in a new chat

**The user types one word: `RESUME`.** The protocol is under *"RESUME"* above and is
auto-loaded from `CLAUDE.md` and the user's project memory, so nothing has to be
pasted and nothing goes stale between sessions.

⚠️ **The old paste-block is retired.** It carried the version, commit and live
figures inline, which meant every one of them was wrong the moment the user edited
anything — and it had to be regenerated at each CHECKPOINT to stay even roughly
true. `resume.sh` reads all of it live instead. The block below is kept only as a
**fallback for a session with no repo access**, where the protocol cannot load:

```
Resuming the Saudia Connectivity Fleet Status dashboard. Read these two files first,
in this order — they are the full context:
/Users/rizwanmujawar/Downloads/saudia-fleet-dashboard/PROJECT_HANDOFF.md
then /Users/rizwanmujawar/Downloads/saudia-fleet-dashboard/DISASTER-RECOVERY.md
Start with "Where things stand".

Then confirm the current state before changing anything:
cd /Users/rizwanmujawar/Downloads/saudia-fleet-dashboard && ./scripts/resume.sh

Working agreements:
- Deploy without asking me — rules first, then the page, and prove it by hash, never
  by build status.
- Ask me before removing anything major (a tab, page, feature or data node). Additive
  and cosmetic changes just ship.
- Never use US month-first dates anywhere.
- When I say CHECKPOINT, do the four-step close-out in the handoff.

Open items are under "Open items" in the handoff — don't guess at those.
```

## Backups & disaster recovery

Full runbook: **`DISASTER-RECOVERY.md`**. In short:

- `scripts/backup.sh` snapshots every readable node with a checksummed manifest
  and a copy of the rules. **Anonymous reads only, so it needs no credentials** —
  nothing to expire, nothing to leak.
- **Snapshots never go in this repo.** It is public, and git history is harder to
  walk back than a live database. `backups/` is gitignored; point
  `FLEET_BACKUP_DIR` at somewhere private. Automation options are in the runbook.
- **Anonymous backup stops working once reads require auth** (see *Making this
  private*). That migration has to include a service account for the backup.
- `scripts/restore.sh` is **dry-run by default**, verifies every checksum before
  proceeding, takes a safety copy of current state into its own folder, and needs
  the project id typed to confirm. Rules are never restored implicitly.
- ⚠️ **A NEW NODE MUST BE ADDED TO `scripts/backup.sh`, `restore.sh` AND
  `verify-deployment.sh`.** Each carries its own hardcoded node list. `/mediaLoads` was
  created and backed up for a day without being in any of them — a restore would have
  silently dropped the entire media history. Adding a node is four edits: the rules,
  and those three lists.
- **`/editors` is not in the backups** — it is not anonymously readable, by design.
  Keep the uid list outside the repo or a restore leaves nobody able to edit.

Nine scripts, all dry-run-first where they can write:

| script | does |
|---|---|
| `resume.sh` | **the RESUME state check** — release, git, the 12 checks, live hash, live figures, latest snapshot. Read-only |
| `check.sh` | **the pre-deploy checklist** — syntax, rules JSON, duplicate ids, handler existence, the mechanical project rules, and a diff against HEAD. Read-only |
| `doc.sh` | pull ONE documentation section instead of reading a ~38k-token manual |
| `fn.sh` | pull ONE function or constant instead of reading a ~178k-token page |
| `backup.sh` | snapshot public nodes — no credentials needed |
| `backup-secrets.sh` | `/editors` + account list (no password material), private dirs only |
| `restore.sh` | put a snapshot back, checksum-verified |
| `migrate-project.sh` | move to a new Firebase project |
| `verify-deployment.sh` | health + enforcement check for any project |

⚠️ **`resume.sh` deliberately carries NO node list** — it delegates node coverage to
`verify-deployment.sh`. Hardcoding one would have made a new node *five* edits
instead of four, which is exactly the trap `/mediaLoads` already fell into once.

All honour `FLEET_DB_URL` / `FLEET_PROJECT`, so they work against a new project
without edits. **The chosen future direction is a new, private Firebase project** —
the runbook for it is prepared and rehearsed in `DISASTER-RECOVERY.md`. The app itself is host-coupled by exactly two
constants, `FIREBASE_DB_URL` and `FIREBASE_API_KEY`.

---

## Google Sheet feed — daily read-only copy for Raj

**In use now (23-Nov-2026): the LOCAL Excel export.** The user could not complete the Apps
Script setup, so for now the feed is a file on the Mac:

```bash
./scripts/export-feed.sh        # → ~/Documents/Saudia Fleet Feed/Saudia-Fleet-Data-DD-Mon-YYYY.xlsx
```

It reads every node fresh through `backup.sh` (locked nodes as admin), runs the SAME
`buildTabs()`/`diffTables()` from `feed/Code.gs`, and writes one .xlsx (About, Changes,
then the 18 data sheets; frozen bold header + filter). `.last-tabs.json` in that folder is
the previous export — the Changes sheet lists what changed since it; delete it to start
over. No npm packages: `scripts/export-feed.js` writes SpreadsheetML and zips it with
`/usr/bin/zip -D` (⚠️ directory entries in the zip upset Excel — keep `-D`). File name uses
the Mac's local date, never UTC. The workbook holds serials/MACs/ICCIDs — share privately.

The Apps Script route below is built but not installed.

Raj (manager) asked on 23-Nov-2026 for a private, read-only feed with the dashboard's
content so he can monitor changes. Built as a **Google Apps Script bound to a private
Google Sheet** in the user's personal Gmail Drive (decision 23-Nov-2026; move to a company
Workspace/Shared Drive later if one appears). Code lives in `feed/` (`Code.gs`,
`appsscript.json`) — the repo copy is the source; the Sheet's script editor holds a pasted
copy, so re-paste after editing.

- **Schedule:** once a day at 06:00 Asia/Riyadh (user rejected 15-minute refreshes). Each
  run rewrites every tab in full.
- **Auth:** no password or key. The script runs as the Sheet owner (same Google account
  that owns the Firebase project) and reads with `ScriptApp.getOAuthToken()` as
  `?access_token=` (scopes `firebase.database` + `userinfo.email`). That is an owner/admin
  read, so it sees the locked registers; the script only ever GETs. ⚠️ If the Sheet moves to
  an account without a role on the Firebase project, every read returns 401 — that account
  would need a `/viewers` sign-in instead.
- **Tabs:** About, Changes, Fleet, Software, Media, Media loads, Media cycles, Media cycle
  disks, MODMAN, Modem, SIM, Hardware (one row per fitment), Equipment types, Assets,
  Maintenance issues, Operational history, Activities, Reports, Flights, Edit log (7 days,
  from `/audit`). Column A of each tab is a stable key.
- **Changes tab:** before overwriting, each tab is diffed with yesterday's by column A →
  Added / Removed / Changed (field, before → after); kept 90 days. A failed or empty read
  throws before anything is written, so a bad night never shows as mass "Removed".
- **Optional email digest:** set Script Property `DIGEST_TO` to an address.
- **A new node or field** must be added to `FEED_NODES` / `buildTabs()` too, or the Sheet
  silently lacks it (add it to the new-node checklist alongside backup/restore/verify).
- **Test locally:** `buildTabs()` and `diffTables()` are pure — `require('feed/Code.gs')`
  (copied to a `.js`) in Node against a backup folder.
- **Sharing:** Raj as **Viewer**, General access **Restricted**. Viewers can't open the
  bound script.

## Edit buttons — one implementation, one way in

`applyEditButton(btnId, editing, idleLabel, activeLabel)` renders **every** page's Edit
button. Three states, and the difference between the second and third is the whole
point:

| state | button | |
|---|---|---|
| signed out | `🔒 Edit` | grey, still clickable — the click is what explains where to sign in |
| signed in, viewing | `🔓 Edit` | green, and clicking enters Edit Mode |
| signed in, editing | `💾 Save` (`✓ Done` where the page saves as it goes) | amber |

**Signing in never opens Edit Mode.** It only unlocks the buttons; a page stays
read-only until its own Edit is pressed. Six pages use this — Software, Media,
Activity, Hardware, Serials, Fleet.

**Authentication lives in the status bar, neither part on a page (moved there from the
tab bar in v2.127):**

| | |
|---|---|
| `#sysAuthChip` | the **control** — `Sign in` / `Sign out` via `footerAuthClick()`, label set by `updateFooterAuthChip()`; the sole caller of `promptSignIn()` and the only way to sign out. `requireSignIn()` pulses this chip when a locked Edit button is pressed. |
| `#sysUserChip` | the **readout** — `updateSysUserChip()` shows the signed-in address on every tab |

**No page has an authentication control or an identity label.** The per-page
`Sign out` button and all seven `signed-in-as` spans were removed in v2.16.0; a page
knows only whether its Edit button is unlocked. A locked page button calls
`requireSignIn()`, which messages the status bar and pulses the status-bar Sign-in chip
rather than opening a second door.

`signOut()` clears **every** page's Edit Mode, so a tab left mid-edit cannot come back
showing inputs nobody can save.

The markup carries `edit-locked` and `🔒` as the default, so the buttons render grey
immediately instead of flashing the old wording before auth is applied. Geometry is
inherited from `.qf-btn` — the same pill as the `↺ Reset` button beside it — and only
the colour changes between states.

⚠️ A new page with its own Edit button must call `applyEditButton()` and guard its
toggle with `if (!canEdit()) { requireSignIn(); return; }`. Do not reintroduce a
per-page `promptSignIn()`.

## Live streams — `put` and `patch` are different events

Firebase REST streaming sends two event types and they do **not** mean the same thing:

| event | meaning |
|---|---|
| `put` | **replace** whatever is at `path` with `data` |
| `patch` | **merge** the entries of `data` into `path` — and **each key is itself a path** |

Both used to be routed through one handler that replaced the whole node whenever the
path was `/`. **A Save is exactly a root patch**: `commitEditChanges()` and four other
save paths send a multi-path `PATCH /aircraft.json` with keys like
`"ASI/completionDate"`, so Firebase echoed back `path: "/"` with those keys — and the
handler replaced all 42 aircraft with the two fields that had just changed, stored
under literal slash-bearing keys. `rebuildAircraftData()` then found no aircraft and
every figure on the page read **zero** until someone reloaded by hand.

`applyStreamEvent(store, type, path, data)` is the one implementation, used by
`/aircraft`: a `patch` applies each key as its own path, a `put` replaces at the path,
and `null` deletes rather than storing null.

**`aircraftStoreLooksBroken()` is the backstop.** If a stream event ever leaves the
store empty while the roster has aircraft, or holding a key containing `/`, the node
is re-read instead of rendering zeros. A genuinely empty collection just comes back
empty and costs one request.

⚠️ Five save paths depend on this — Software, Media, Activity, Fleet, Hardware roaming.
Any new handler must take the event **type**, not just the path.

## Connection budget — do not add a seventh stream

A browser allows about **six concurrent connections per origin** over HTTP/1.1, and
every `EventSource` holds one open for as long as the page lives. Reads at load
happen before the streams establish, so page load looks fine — it is the *writes
afterwards* that queue and hang, with no error, because they were never sent.

The page currently holds **two** streams (`/aircraft`, `/fleet`) and polls the rest —
the `/schedule` stream was retired with the Schedule tab on 2026-09-02, freeing a slot.
Keep it lean. If a node needs live sync, retire a stream or fold it into
`pollLowTrafficNodes()`.

## Local dev workflow

```bash
cd "/Users/rizwanmujawar/Downloads/saudia-fleet-dashboard"
python3 -m http.server 8765
```

Use the Browser tool's `preview_start` (not direct `navigate` — `localhost`
gets blocked by policy that way). `.claude/launch.json` defines that server as
`dashboard`, so `preview_start {name: "dashboard"}` starts and opens it.

There is no build, lint or type tooling. **`./scripts/check.sh` runs every
mechanical check in one command** — run it before every deploy. It covers:

1. The `<script>` block extracted and `node --check`ed.
2. `database.rules.json` parses as JSON.
3. **No duplicate DOM ids** — checked against the MARKUP only. Run against the whole
   file it reports `id="${a.id}"`, which is JS building markup, not a duplicate.
4. **Every inline `onclick`/`onchange`/`oninput`/`onsubmit` handler is defined.**
5. **The project rules that can be checked mechanically** — no `<input type="date">`,
   no string sort directions (`dir` is a multiplier), no external assets,
   `APP_VERSION` present. Each is a rule this document states and nothing enforced.
6. **A diff against `HEAD`** — line count and function count. That is what caught the
   scripted edit that deleted 19 functions and the one that produced a
   17-million-line file.

⚠️ **Fault-inject before trusting a checker.** All six were verified by feeding
`check.sh` a deliberately broken copy of the page — a syntax error, a duplicate id,
an undefined handler, a native date picker and a string sort direction. A check that
has never failed is not a check.

Then, and this is the part no script can do:

7. **Test in the local browser preview and read the console.** The bugs that cost
   this project real time all passed every mechanical check.
8. `git add/commit/push` — GitHub Pages auto-deploys.

Rules deploy separately, and **must land before the page** when a change adds a
field: the page's writes fail with `Permission denied` until they do.

```bash
npx --yes firebase-tools deploy --only database --project saudia-fleet-dashboard
```

The `--yes` matters. `~/.claude/settings.json` `autoMode.soft_deny` carries
`Bash(firebase deploy:*)`, and the exact string above is the form allowlisted in
the project settings; without `--yes` the deploy is gated.

After changing rules, re-check enforcement with plain `curl`: anonymous read of
`/aircraft.json` should be `200`; anonymous write, and reads of `/editors.json`
and root, should all be `401`.

For **data-only** changes use `firebase database:update` (admin, bypasses
rules). Always read current state first and patch only deltas — teammates edit
live.

### Deploy gotchas (learned the hard way)

- **Verify by hash, not by eye:** `curl` the live `index.html` and `diff` it
  against local. `shasum -a 256` on both is the fastest proof.
- **Pages builds can wedge**, usually during a GitHub incident — check
  githubstatus.com before assuming it is your change.
- **`pages/builds/latest` goes stale.** A wedged build sits at `building` with
  `updated == created` and never moves; the repo-level `gh api repos/.../pages`
  told the truth (`status: errored`) when `builds/latest` did not. Check both.
- **To recover a wedged build:** `gh api -X POST .../pages/builds` once the
  incident has passed — it returned `queued` and built in 61s. It only 503s
  *during* an incident. An empty commit is the fallback, but it did nothing during
  the outage, so try the API first and keep the history clean.
- `.nojekyll` is in the repo root — this is one static file and Jekyll only
  added a build step that could fail. Don't remove it.
- **The in-app browser reaches Firebase only sometimes.** When it cannot, pages
  load but tables render empty and the status bar stays on "Connecting" — a
  tooling limitation, not a site fault. Seed `fleetRoster` / `aircraftLive` /
  `activitiesLive` client-side and call `renderAll()` to exercise rendering, and
  stub `window.fetch` to capture write payloads without touching live data.
- **`read_console_messages` keeps a tab's whole history.** An error fixed ten
  minutes ago still shows. Open a fresh tab to confirm a clean load.
- **Scripted edits to `index.html` must be guarded.** Two separate near-misses this
  session, both silent:
  - A block replacement built from two `s.index()` calls came out **negative-length**,
    so the "old" string was empty and `str.replace('')` inserted between every
    character — a **17-million-line file** from one edit. Assert `end > start`, and
    assert the needle is non-empty and unique before every replace.
  - A brace-matching "replace this whole function" helper treated the apostrophe in
    `// Don't yank...` as opening a string, ran past the function end and **deleted 19
    functions**. Any such scanner must skip `//` and `/* */` comments before it looks
    at quotes.
  Both were caught by checking the line count and diffing the function list against
  `git show HEAD:index.html` immediately after writing. Do that every time.

- **Back up before bulk edits.** `cp index.html` to a scratch path before any
  scripted multi-block deletion; a section-comment-based removal once cut 3,256
  lines instead of ~600 and the backup was the only thing that made it a
  non-event.

---

## Open items

### Waiting on the user — ask, don't guess

- **⚠️ Exercise one Operational State save from the page.** The ASV/ASAD AOG records
  were written with the **Firebase CLI, which writes as admin and bypasses
  `.validate`** — so the data is proven correct but the *page-side* write path has
  never been exercised against the new `ops` rules. The regexes were validated directly
  against every value written (including confirming `08-19-2026` is rejected), so this
  is a low-risk loose end, not a suspected fault. Closing it takes one edit-and-save on
  the Fleet tab: green means proven, `Permission denied` means one rules deploy.
  Nothing is at risk either way — a rejected save changes nothing.
- **Whether the `[AOG] Grounded from …` comments on ASV and ASAD should be cleared.**
  They predate the Operational State column and now duplicate it, which is exactly how
  two copies of one fact start to drift. The user said they would edit these later
  (2026-08-30), so they were left alone. `reason` is `Grounded` on both, also a
  placeholder the user intends to replace.
- **Whether the Kontron serial should be the unit's primary serial.** MODMAN writes
  Kontron to `/units.serial` and Eclipse to `altSerial`, so AQB now reads `484569029`
  on the Serials and Hardware tabs where it used to read `44`. A one-line swap if the
  short Eclipse number should be primary. **The IFE server follows the same convention**
  (v2.122): Kontron = `serial`, Eclipse = `altSerial`.
- **AQB's IFE server serial looks mis-slotted.** Its `/units serial` is `69` — an
  Eclipse-style number — with no `altSerial`, where ASO/ASD carry a 9-digit Kontron S/N
  as `serial` and the short Eclipse number as `altSerial`. Flagged to the user
  (2026-09-10), left untouched pending their call (move `69` to `altSerial`, or confirm
  it is genuinely the Kontron number).
- **Whether `/aircraft/{tail}/media` should be cleared.** Superseded by `/mediaLoads`
  and unread, left in place rather than deleted.
- **Whether the cycle-closed Timeline figure should freeze.** It currently rises when a
  late load lands, per the user's call that a late load still counts toward its cycle.

- **The linefit equipment list is still a placeholder** — 7 of its 8 entries. CWAP
  is now confirmed (`lf_cwap`, ×3); the other seven mirror the retrofit set so the
  pane is usable. Whether the linefit pair carry a Waveguide Adapter or Coax Cable
  J12 is also unanswered — those two stay retrofit-only. One-array fix.
- **What should drive the maintenance flag.** Today it is a manual editor toggle.
  Deriving it from SSID and the other checks — the way completion derives from
  version + location — is the better shape, but the criteria have not been agreed.
- **Retrofit start/end dates for the 37 Jeddah aircraft.** The user said these would
  follow. `retrofitStart`/`retrofitEnd` already exist and are already surfaced in the
  Install Site tooltip, so this is a data write only.
- **The serial backlog for the non-SIM LRUs.** The SIM cards are done — 53 of them in
  `/units` with fitments, dates and roaming. The other nine LRUs (IFE Server, MODMAN,
  KANDU, KRFU, RX/TX Antenna, Waveguide Adapter, Coax Cable J12, CWAP) have almost
  nothing: 14 non-SIM units against ~400 positions. **Record Installed Serials** on
  the Hardware tab is the tool for it and is built.

### Ideas raised but not built

- **Dedicated HBC+ page (chosen, not built).** The HBC+ table was pulled off the
  Software tab on 2026-09-01 for a page of its own. `populateHbcTable()` and `hbcFleet()`
  are kept and the `/fleet` linefit data is untouched — a new tab with a `<table
  id="hbcTable">` and a render call is all it needs. Where it lives and whether it stays
  behind sign-in is the user's call.
- **A home for the SES/MG101 editor (raised, not built).** Removing the Software tab's
  SES column took the **only** editor for `mg101Status` with it; the data is intact but
  now uneditable in-app. It fits the standing direction to make Satcom/Modem own the
  modem-generation fields — decide whether it lands on Satcom or the future dedicated
  page. Ask before starting.
- **Satcom ↔ fitment two-way sync (chosen, not built).** Setting aircraft + install/
  removal on Satcom should also write the `/units` fitment the Serials tab uses.
  Moot until the user starts entering install dates.
- **Faulty-and-removed reads REMOVED, not FAULT.** By the "removed wins" rule a dead box
  that came off (e.g. m036, "no power, completely dead") shows REMOVED with the fault in
  the comment. The user was offered the opposite precedence and has not asked for it.
- **Assigning a Spare from the table is one-way.** The Aircraft picker creates a
  fitment; it cannot *move* a fitted card to another aircraft, because that is a
  removal plus a refit and belongs on the Serials tab. If the SIM page is to be the
  full hub, that flow needs designing rather than bolting the second write onto the
  picker.
- **A `Retired` / unsubscribed status** was built in v2.42.0 and removed in v2.43.0.
  The `lifecycle` rule is still declared and inert if it comes back.
- **A picker for dates.** Date fields are typed now — `<input type="date">` had to go
  because it renders in the browser's locale. An in-page picker would restore the
  convenience without the format problem; nobody has asked for one yet.
- **`Fault` has no reason field.** It is a flag; why a card is faulty lives only in
  Comments.

### Closed this session — do not re-raise

✅ **The client write path to `/units` is PROVEN** (2026-08-25). The user added SIM
`899660000000005940` through Add SIM — the stored record carries the `addedAt` and
`roaming` that dialog writes — and edited a fitment's removal date from the SIM table.
Both landed against the live rules engine. The caveat that stood since v2.12.0 is
closed; `roaming`, `condition` and the fitment date/state writes all go through it.

✅ **CWAP quantities** — A320-family ×3, A330 ×5, **both fits**. Encoded as a family
rule, not a subtype list.

✅ **The client write path to `/aircraft/{tail}/modem` is PROVEN** (2026-08-25). The
user entered AQB — both modems, dates, `mgId`, `tid`, `chassisId`, `esn` — through the
UI, and it landed against the live rules engine. The nested `modem/{slot}/{field}`
shape and the leaf-path PATCH both work.

✅ **Activation dates** — all 42 activated aircraft carry `activatedDate`, and the
Timeline derives an Activation milestone from it.

### Known gaps and cleanups

- **SSID status has no home yet.** It was going in the old expandable drawer,
  which no longer exists. It now belongs either in the Maintenance right panel's
  profile grid or as an LRU on the Hardware tab. Rules first, either way.
- **Alias matching is legacy-only but still load-bearing.** Activities logged
  before the part picker carry free text in `details.partReplaced`; a typo in one
  of those silently detaches it from its LRU. New records use `lruId` and are
  exact. Consider a one-off backfill.
- **The two-pane shell is styled by `.maint-*` classes** that the Hardware tab also
  uses. They style a generic list/detail layout and the prefix is historical —
  worth a neutral name if a third page needs the same shell.
- **`AQL` carries a vestigial `pinHash`** from the old PIN system. Nothing reads
  it; rules reject writing it. Safe to clear whenever.
- **`ASBA`/`ASBB` notes read "HBC+ Aircraft"** — redundant against the table title,
  visible in the HBC+ Comments column. Clear whenever.
- **"In Progress" no longer exists on the Software page.** The old stored enum had
  it, nothing used it, and neither version nor location expresses it. It would need
  its own field.
- **No test suite.** A regression is only caught if someone exercises the page. One
  did slip through mid-session (a helper deleted with the block around it) and was
  caught in the browser, not by any check.

---

## Change log

**Moved to [`CHANGELOG.md`](CHANGELOG.md)** — ~664 lines of release history that
nothing at session start needs, and that `git log` already carries in the commit
bodies. Nothing was lost; every entry is there verbatim.

```bash
./scripts/doc.sh "v2.68"      # one release
```

## Status

A working portal under active extension. Expect targeted asks — new modules, data
updates, UI polish — rather than rebuilds. **Do not rebuild from scratch; reuse the
existing table framework, the FILTER_BARS filter bar, widget strips, status badges, the two-pane
shell and the auth-gated edit flow.**

Two working agreements from the user:

- **Deploy without being asked.** Rules first, then the page; verify by hash. The
  full checklist is in *Local dev workflow*.
- **Ask before removing anything major** — a tab, a page, a feature, a data node.
  This is the exception to the above. Additive and cosmetic changes just ship.
