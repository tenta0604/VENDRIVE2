# VENDRIVE2 Chat Handoff

Updated for the current migration boundary on 2026-10-09.

## Authority

- The only authoritative development baseline is the latest synchronized GitHub `main` plus the canonical recovery files.
- Do **not** resume work from old validation branches simply because they still exist.
- Do **not** infer the current revision from this file; fetch latest `main` first.
- Current visible production app version: `2026.10.09-FINAL.50` (GitHub Pages and Vercel; FINAL.48 iPhone visual/drive confirmation pending).
- Engine: `AN14B3B5`.
- DB/schema: `4 / 4`.

## Exact durable resume boundary

FINAL.40 is **complete, merged, deployed, and live-verified**. There is no unfinished FINAL.40 implementation task. Automated verification does not count as the user's iPhone field confirmation.

Historical PR #174 is closed and merged. Its validation branch for FINAL.38 is history only and must not be used as a resume source. PR #172 / #170 / #168 / #166 remain earlier completed history. FINAL.33/PR #164 and earlier releases remain completed history; latest synchronized `main` is authoritative.

After recovery, the normal next project phase is:

`AN15_REAL_EVIDENCE_ACCUMULATION_AND_PROMOTION_GATE`

If the user reports a new real-device navigation defect, treat that as **new field evidence and a new bounded maintenance scope**. Do not reopen or extend FINAL.32 retroactively.

## What FINAL.32 shipped

FINAL.32 closes the highway-selection and live-navigation maintenance sequence that began after the user reported that highway coloring/routing did not behave naturally.

The production behavior now includes:

- MAP highway ON/OFF control synchronized with the truck-routing preference.
- Highway OFF explicitly avoids highways, tollways, and ferries.
- Highway ON requests ORS HGV alternative routes.
- Candidate selection measures **actual motorway/toll distance**, rather than only checking whether a route contains any highway segment.
- Candidate selection prefers the longest reasonable motorway/toll usage while rejecting excessive detours.
- Alternative-route search parameters:
  - `target_count=3`
  - `share_factor=0.95`
  - `weight_factor=2.0`
- Expressway detour guard versus provider primary route:
  - time: at most +35%, capped at +15 minutes;
  - distance: at most +50%, capped at +20 km.
- Route summary exposes approximate motorway/toll distance.
- Ordinary road route line is blue; motorway/toll evidence is red.
- Dedicated ORS `tollways` extra and `waycategory` are both used.
- Already-travelled route geometry disappears progressively from the displayed line as accurate GPS progress advances.
- The original full route remains intact internally for matching/safety; only display geometry is clipped.
- GPS accuracy worse than 50 m cannot advance route progress or trigger rerouting.
- Sustained route deviation requires three consecutive accurate off-route fixes beyond the adaptive 60–100 m threshold.
- Automatic rerouting has a 30-second cooldown.
- Automatic rerouting recalculates the same HGV/highway policy from current GPS.
- Failed automatic rerouting retains the existing route.
- No car-routing fallback and no straight-line fallback are permitted.
- MAP fullscreen PIN interaction from FINAL.27 remains preserved.
- HGV vehicle dimensions/weight remain per-user/per-vehicle, never globally hard-coded.

## FINAL.32 verification evidence

Production evidence already recorded in STATE/LAST_RUN and must not be repeated unless new relevant preconditions change.

Key evidence:

- Safety tag: `backup-pre-FINAL32-NAV-PROGRESS-REROUTE-20261006`.
- Pre-edit tag target: `d059ed2740ead98bd315e7fe7ad41ceb8bc04b17`.
- Final product validation: 22/22 Node tests PASS.
- Real Edge 320 px / 390 px: PASS.
- Final truck-route gate run: `37539563883`.
- Existing browser regression run: `37539563945`.
- Travelled-line clipping: PASS in real Edge.
- Sustained off-route automatic reroute: PASS in real Edge.
- Poor-accuracy navigation guard: PASS.
- Excessive expressway-detour guard: PASS.
- Real ORS validation through the FINAL.32 handler selected `expressway-distance-preferred` on the validation route with approximately:
  - motorway: 16,818 m;
  - tollway: 16,654 m;
  - total route: 27,027.6 m;
  - duration: 1,669.1 s.
- Invalid/no-safe-HGV validation cases fail closed instead of unsafe fallback.
- PR #162 merged with product merge commit `2188bee148f3c6e93b817dd0fe1b5acccb366f2f`.
- Production Vercel deployment: `dpl_AprtKGD6qT8f573vrGTYwhXGtfx1`, READY.
- Main browser regression after merge: `37539937999`, PASS.
- GitHub Pages deployment: `37539936859`, PASS.
- Live production version verified as `2026.10.07-FINAL.32`.

## Earlier routing decisions that still matter

- The product uses `driving-hgv`, not passenger-car routing.
- “2t truck” is a payload class, **not** a routing gross-weight constant.
- Each vehicle profile stores actual height, width, length, and gross vehicle weight; axle load is optional.
- Historical test profile values are validation-only and must never become global product defaults.
- ORS route output is advisory; real signs/restrictions remain authoritative.
- User data, tasks, orders, visits, DB/schema, and Analytics must remain preserved through routing maintenance.
- User-facing Analysis/OCR remains withdrawn; historical Analytics remains preserved.

## New-chat behavior

On a fresh chat:

1. Fetch latest `main`.
2. Read the canonical recovery set in STATE.recovery.readOrder.
3. Confirm live/code versions and phase consistency only as needed; do not rerun already-passed FINAL.33 gates without a changed precondition or contradictory new evidence.
4. Ignore old PR #164 / PR #162 branch state as an execution source.
5. If the user says only `VENDRIVE続き`, resume from `STATE.nextPhase`.
6. If the user instead reports a fresh field issue, open a new bounded maintenance scope with a new immutable pre-edit safety tag before production-code edits.
7. Continue under the hard terminal-state rule from `AGENTS.md`.

## 2026-10-07 AN15 evidence-gate audit

After recovering latest main and entering `AN15_REAL_EVIDENCE_ACCUMULATION_AND_PROMOTION_GATE`, a repository-only reachability audit found a post-FINAL.21 continuity problem:

- `ocr-config.js` still loads AN15A-G and `an15-lifecycle-integration.js`.
- The lifecycle snapshot hook wraps the public `VENDRIVE2Analytics.analysis.sales.listForecasts()` call.
- The shipped `index.html` no longer contains an `analysisPage` element or the `帳票撮影` entry point, so the former user-facing trigger is unreachable.
- Normal recommendation/planning functions call the closure-level `listSalesForecasts()` inside `analytics.js`, bypassing the lifecycle wrapper.
- Confirmed-sales scoring also depends on the withdrawn report-confirmation path.
- The normal JSON backup contains core state and `vendrive2_last_day`, not the AN15 forecast/context localStorage ledgers.

Therefore FINAL.32 remains complete, but AN15 promotion is now **HUMAN_REQUIRED** rather than something that will progress merely by normal use. Do not silently restore OCR/Analysis and do not weaken exact/no-lookahead interval matching just to manufacture samples.

The required product decision is one of:

1. keep AN15 learned numeric promotion paused for now; or
2. authorize a bounded design/implementation for a lower-friction real sales-outcome/evidence capture path.

Any production-code implementation after that decision must start from latest main and create a new immutable annotated safety tag.

## User-facing migration note

A long migration prompt is optional. The repository is prepared so the shortest safe resume instruction is:

`VENDRIVE続き`

If a longer prompt is supplied, it should still instruct the new chat to recover from latest `main` first rather than trusting the pasted prompt over GitHub.

## 2026-10-07 AN15 product decision — promotion paused

The user chose option A: keep AN15 learned numeric promotion paused for now.

This resolves the prior HUMAN_REQUIRED decision without changing production behavior:

- FINAL.32 remains complete and production-verified.
- No new sales-outcome entry flow is authorized at this time.
- Do not restore the withdrawn OCR/Analysis UI by assumption.
- Do not weaken exact interval, no-lookahead, or censored-outcome safeguards to manufacture samples.
- Keep the deterministic production forecast baseline unchanged.
- Preserve AN15 code and historical Analytics for future use.
- Reopen AN15 evidence-capture design only when the user explicitly authorizes it or a genuinely usable authorized real outcome source becomes available.

This is an intentional product pause, not a FINAL.32 defect and not an unfinished implementation task.

## 2026-10-07 FINAL.33 arrival cards and MAP rotation

FINAL.33 is validated on PR #164 and is pending production release.

Locked scope:
- Accurate GPS (<=50m accuracy) within 100m of the active destination ends the in-app route.
- Arrival shows exactly one visit card at a time: the unvisited destination first, then other unvisited machines on today's plan within 100m.
- Left swipe = visit complete through the existing task/order confirmations. Right swipe = today's visit skip.
- The standard Today list uses the same bidirectional swipe behavior.
- The blocking non-MAP landscape portrait guard is withdrawn. Portrait orientation is requested where supported and the manifest prefers portrait.
- Fullscreen MAP alone exposes a 🔄 control that software-rotates the MAP 90 degrees. This is the iPhone/rotation-lock fallback and does not attempt to bypass the OS rotation lock.
- Fullscreen PIN -> machine modal interaction remains required.

Safety tag: `backup-pre-FINAL33-ARRIVAL-CARDS-MAP-ROTATION-20261007` -> `42e9d4565e64a90abec6933d5b8d958e2e461983`.

Validation evidence before final bookkeeping:
- Truck route readiness / real Edge 320/390: run `37609873036`, PASS.
- Browser regression: run `37609873072`, PASS.
- The earlier run `37609644215` failed only because the test fixture stayed in held-response mode before the new arrival gate; resetting the fixture fixed the harness with no product-code change.

Do not call FINAL.33 production-complete until PR #164 is merged and Vercel, main browser regression, GitHub Pages, and live version/asset checks are terminal PASS.

## 2026-10-07 FINAL.33 production release complete

FINAL.33 is released and production-verified.

- PR #164 merged to `main` at `1e0c68b2829349a2d30ba93e0414b6194ceedc0b`.
- Immutable safety tag: `backup-pre-FINAL33-ARRIVAL-CARDS-MAP-ROTATION-20261007` -> `42e9d4565e64a90abec6933d5b8d958e2e461983`.
- Final PR Truck route readiness / real Edge run `37610172801`: PASS.
- Final PR Browser regression run `37610172731`: PASS.
- Main Browser regression run `37610334284`: PASS.
- GitHub Pages deployment run `37610333585`: PASS.
- Vercel production deployment `dpl_B7PYTGPGRCNHE56dG68uPtx8voPq`: READY for the exact merge commit.
- Public `version.json` and public routing asset report `2026.10.07-FINAL.33`.
- Public UI contains the fullscreen `🔄` control and the Today hint `左：訪問完了 / 右：訪問スキップ`.
- Public routing asset contains the accurate-GPS <=100m arrival end/callback behavior.

FINAL.33 behavior:
- Accurate GPS (<=50m accuracy) within 100m of the destination ends navigation.
- Arrival shows one unvisited visit card at a time: destination first, then other today's-plan machines within 100m.
- Left swipe completes through existing task/order confirmations; right swipe skips today's visit.
- Today cards use the same left-complete/right-skip behavior.
- Normal UI no longer blocks landscape with the old portrait guard; normal app/MAP stay portrait-width and portrait is requested where supported.
- Fullscreen MAP alone exposes software `🔄` rotation for rotation-locked devices while preserving PIN/modal interaction.

After this release, return to the intentionally paused `AN15_REAL_EVIDENCE_ACCUMULATION_AND_PROMOTION_GATE`. Do not reopen AN15 evidence capture unless explicitly authorized or a genuinely usable authorized real outcome source becomes available.

## 2026-10-07 FINAL.34 rotated MAP gesture and arrival-card fix

New real-device evidence after FINAL.33 opened a bounded maintenance scope. FINAL.33 remains completed history; this is not a retroactive reopening.

Field evidence:
- software-rotated fullscreen MAP visually rotated 90 degrees, but drag input still followed the portrait coordinate axes;
- arrival visit cards stayed portrait-oriented while the fullscreen MAP was software-rotated.

FINAL.34 validated behavior:
- native Leaflet dragging is disabled only while software-rotated fullscreen MAP is active;
- pointer drag deltas are rotated before calling Leaflet pan, so visible gesture and visible MAP movement use the same axes;
- normal/unrotated MAP dragging is unchanged;
- the arrival visit sheet rotates 90 degrees only in software-rotated fullscreen MAP mode;
- arrival-card swipe detection uses the rotated pointer axis in that mode, preserving visible left = visit complete and visible right = visit skip;
- existing task/order confirmations and fullscreen PIN/modal behavior remain preserved.

Safety tag: `backup-pre-FINAL34-ROTATED-MAP-GESTURE-ARRIVAL-CARD-20261007` -> `aa23bca23109dfb549dd7d84fe14c912e26b6c51`.

PR #166 final product validation before canonical bookkeeping:
- Truck route readiness / real Edge 320/390: `37612564670`, PASS.
- Browser regression: `37612564593`, PASS.
- Earlier failures `37612339313` and `37612497681` were test-harness-only defects (closure-local map reference and regex escaping). Product behavior was not rolled back.

Do not call FINAL.34 production-complete until PR #166 is merged and main regression, Vercel production, GitHub Pages, and live FINAL.34 evidence are terminal PASS.

## 2026-10-07 FINAL.34 production release complete

FINAL.34 is released and production-verified.

- PR #166 merged to `main` at `4914b905a02b74969ce5d7a199fa68424fe5d6cb`.
- Immutable safety tag: `backup-pre-FINAL34-ROTATED-MAP-GESTURE-ARRIVAL-CARD-20261007` -> `aa23bca23109dfb549dd7d84fe14c912e26b6c51`.
- Final PR Truck route readiness / real Edge run `37612820361`: PASS.
- Final PR Browser regression run `37612820358`: PASS.
- Main Browser regression run `37612956449`: PASS.
- GitHub Pages deployment run `37612955809`: PASS.
- Vercel production deployment `dpl_ETa4iD6suyBsosBnaXJRXb2BkxLp`: READY for the exact merge commit.
- Public `version.json` and public routing asset report `2026.10.07-FINAL.34`.

FINAL.34 behavior:
- software-rotated fullscreen MAP drag follows the visible rotated axes rather than the underlying portrait axes;
- normal/unrotated MAP dragging remains native;
- arrival visit sheet rotates only in software-rotated fullscreen MAP;
- rotated arrival-card visible left/right swipes still mean complete/skip and use the correct rotated pointer axis;
- task/order confirmations and fullscreen PIN interaction remain preserved.

After this release, return to the intentionally paused `AN15_REAL_EVIDENCE_ACCUMULATION_AND_PROMOTION_GATE`.

## 2026-10-07 FINAL.35 rotated machine-detail card

New real-device evidence after FINAL.34 opened a bounded maintenance scope. FINAL.34 remains completed history.

Field evidence:
- in software-rotated fullscreen MAP, the arrival visit sheet was correctly landscape but a machine detail opened from a vending-machine PIN still appeared portrait-oriented.

FINAL.35 validated behavior:
- the PIN-opened machine detail sheet rotates 90 degrees only while `mapFullscreen + mapSoftRotated` is active;
- machine detail stays portrait in normal MAP and unrotated fullscreen MAP;
- close and the existing machine-detail controls remain operational;
- FINAL.34 rotated MAP dragging, arrival-card orientation/swipe behavior, task/order confirmations and PIN interaction remain preserved.

Safety tag: `backup-pre-FINAL35-ROTATED-MACHINE-CARD-20261007` -> `f5294949edca2783f45e7abbe3232b8249d70ced`.

PR #168 validation before canonical bookkeeping:
- Truck route readiness / real Edge 320/390: `37614566359`, PASS.
- Browser regression: `37614566431`, PASS.

Do not call FINAL.35 production-complete until PR #168 is merged and main regression, Vercel production, GitHub Pages, and live FINAL.35 evidence are terminal PASS.

## 2026-10-07 FINAL.35 production release complete

FINAL.35 is released and production-verified.

- PR #168 merged to `main` at `0be90de6a25b779819a14ccf09b03718a9c44490`.
- Immutable safety tag: `backup-pre-FINAL35-ROTATED-MACHINE-CARD-20261007` -> `f5294949edca2783f45e7abbe3232b8249d70ced`.
- Final PR Truck route readiness / real Edge run `37614817452`: PASS.
- Final PR Browser regression run `37614817466`: PASS.
- Main Browser regression run `37614981166`: PASS.
- GitHub Pages deployment run `37614979975`: PASS.
- Vercel production deployment `dpl_9Zp3oos5JnPKHxvabRnubrhThjcU`: READY for the exact merge commit.
- Public `version.json` and routing asset report `2026.10.07-FINAL.35`.

FINAL.35 behavior:
- PIN-opened machine detail rotates with the software-rotated fullscreen MAP;
- it remains portrait when MAP software rotation is off;
- existing machine actions, rotated MAP dragging, rotated arrival-card handling, task/order checks and fullscreen PIN interaction remain preserved.

After this release, return to the intentionally paused `AN15_REAL_EVIDENCE_ACCUMULATION_AND_PROMOTION_GATE`.

## 2026-10-07 FINAL.36 route sanity and visibility

New real-device evidence after FINAL.35 opened a bounded routing maintenance scope. FINAL.35 remains completed history.

Field evidence:
- some HGV routes make unnecessary-looking detours even when the symptom is not related to highway selection;
- highway ON can still miss plausible expressway candidates;
- ordinary blue route geometry is visually weak on the base map.

FINAL.36 validated behavior:
- initial route calculation uses cached GPS only at <=5 seconds and <=50m accuracy; otherwise a new maximumAge=0 high-accuracy fix is required and >50m fixes are rejected;
- automatic reroute uses the median of three consecutive accurate off-route fixes;
- an extreme-distance automatic replacement route is rejected and the prior route stays visible;
- the server remains `driving-hgv` with the exact registered restrictions, but uses ORS `recommended` rather than pure `fastest`;
- highway ON requests more diverse alternatives (`share_factor=0.85`, `weight_factor=1.6`), uses tighter detour bounds, and only maximizes expressway distance among near-fast alternatives;
- ordinary route geometry is fluorescent cyan `#00e5ff` over a dark `#0b132b` casing; motorway/toll remains red over the same casing;
- no car/straight-line fallback was added.

Safety tag: `backup-pre-FINAL36-ROUTE-SANITY-VISIBILITY-20261007` -> `beb9325938954a7fa8afec8a559d4b58ee5b44d6`.

Validation evidence before canonical bookkeeping:
- Truck route readiness / Node / API / real Edge 320/390 final test head: `37629834281`, PASS.
- Browser regression on identical app/runtime product code: `37629618914`, PASS.
- Earlier route run `37629619016` failed only because the browser gate still searched for legacy `#2563eb` after the intentional fluorescent-cyan change; only the test selector was changed.

Do not call FINAL.36 production-complete until PR #170 is merged and main regression, Vercel production, GitHub Pages, and live FINAL.36 evidence are terminal PASS.

## 2026-10-07 FINAL.36 production release complete

FINAL.36 is released and production-verified.

- PR #170 merged to `main` at `c68a6a283cac5074916bd40a9ae0fb814d1eb9cb`.
- Immutable safety tag: `backup-pre-FINAL36-ROUTE-SANITY-VISIBILITY-20261007` -> `beb9325938954a7fa8afec8a559d4b58ee5b44d6`.
- Final PR Truck route readiness / API / real Edge run `37630470134`: PASS.
- Final PR Browser regression run `37630470259`: PASS.
- Main Browser regression run `37630690705`: PASS.
- GitHub Pages deployment run `37630688603`: PASS.
- Vercel production deployment `dpl_9q64prYCtNWhUysBRtRs5hGy2gzr`: READY for the exact merge commit.
- Public `version.json` and routing asset report `2026.10.07-FINAL.36`.

FINAL.36 behavior:
- cached route-origin GPS is accepted only at <=5 seconds and <=50m accuracy; otherwise a new high-accuracy fix is required;
- automatic reroute origin is the median of three sustained accurate off-route fixes;
- extreme-distance reroute replacements are rejected while the old route remains visible;
- ORS remains driving-hgv with exact vehicle restrictions and uses recommended weighting;
- highway ON requests more distinct alternatives with tighter detour bounds and near-fast expressway preference;
- ordinary route geometry is fluorescent cyan over a dark casing, while motorway/toll stays red over the same casing;
- no car/straight-line fallback exists.

If future field use still shows an implausible route, collect that exact origin/destination and treat it as a new bounded routing evidence case rather than weakening HGV safety globally.

After this release, return to the intentionally paused `AN15_REAL_EVIDENCE_ACCUMULATION_AND_PROMOTION_GATE`.

## 2026-10-07 FINAL.37 active highway IC search

New real-device evidence after FINAL.36 showed that a practically usable highway route can still be absent because ORS's limited alternative set never returns that motorway path. Ranking cannot select a route that the provider never generated.

FINAL.37 validated behavior:
- highway ON first evaluates normal ORS driving-hgv alternatives;
- only when motorway use is still insufficient does the server query nearby OpenStreetMap `highway=motorway_junction` nodes via Overpass;
- it builds at most two plausible entry/exit IC pairs and requests additional four-point ORS driving-hgv routes: origin -> entry IC -> exit IC -> destination;
- every extra request preserves registered height/width/length/weight/axleload restrictions and ferry avoidance;
- added IC routes remain subject to FINAL.36 time/distance detour bounds and near-fast selection; they are not forced;
- IC discovery or extra-route failure returns the normal baseline HGV route;
- IC discovery is briefly cached per warm server instance and is deferred until normal alternatives prove insufficient;
- baseline and extra ORS route requests all count toward the per-warm 30 route-call/minute guard;
- no car/straight-line fallback exists.

Safety tag: `backup-pre-FINAL37-ACTIVE-HIGHWAY-IC-SEARCH-20261007` -> `77b7b437469e8100f94661fb4f5707acd1320e13`.

PR #172 validation before canonical bookkeeping:
- Truck route readiness / API / real Edge 320/390: `37636311481`, PASS.
- Browser regression: `37636311451`, PASS.
- API tests explicitly prove active IC discovery + four-coordinate HGV routing and safe fallback when IC discovery is unavailable.
- Earlier failures were test isolation only: quota state ordering, then warm IC-cache contamination.

Do not call FINAL.37 production-complete until PR #172 is merged and main regression, Vercel production, GitHub Pages, and live FINAL.37 evidence are terminal PASS.

## 2026-10-07 FINAL.37 production release complete

FINAL.37 is released and production-verified.

- PR #172 merged to `main` at `04ce9033731bb52a49c9d0dc636b46e7826f3a82`.
- Immutable safety tag: `backup-pre-FINAL37-ACTIVE-HIGHWAY-IC-SEARCH-20261007` -> `77b7b437469e8100f94661fb4f5707acd1320e13`.
- Final PR Truck route readiness / API / real Edge run `37636733086`: PASS.
- Final PR Browser regression run `37636733333`: PASS.
- Main Browser regression run `37636924246`: PASS.
- GitHub Pages deployment run `37636923395`: PASS.
- Vercel production deployment `dpl_58RHPeSbzBG3urLD54WrMYsCtCTo`: READY for the exact merge commit.
- Public `version.json` and routing asset report `2026.10.07-FINAL.37`.
- Public route help states that highway ON now searches nearby ICs and compares bounded HGV highway routes.

FINAL.37 behavior:
- normal ORS HGV alternatives remain first-pass;
- if their motorway usage is insufficient, nearby OSM motorway junctions are discovered through a bounded Overpass query;
- up to two plausible entry/exit pairs are evaluated as origin -> entry IC -> exit IC -> destination driving-hgv routes;
- exact vehicle restrictions are preserved for every extra route;
- FINAL.36 detour bounds remain authoritative and extra routes are never forced;
- IC discovery failure safely falls back to the normal HGV route;
- no car/straight-line fallback exists.

The next route-quality evidence should come from retesting the previously failing field route. If it still fails, capture that exact origin/destination rather than weakening HGV safety globally.

After this release, return to the intentionally paused `AN15_REAL_EVIDENCE_ACCUMULATION_AND_PROMOTION_GATE`.

## 2026-10-07 FINAL.38 bounded highway adoption + fullscreen route persistence

New real-device evidence after FINAL.37 showed two issues:
- highway selection still appeared unchanged;
- active route geometry could disappear after entering fullscreen MAP.

Root cause and correction:
- FINAL.37 could generate active via-IC HGV candidates but final selection still re-applied the old near-fast +2 minute band. FINAL.38 lets active IC candidates win when they stay inside the existing global detour envelope, while normal provider alternatives keep near-fast ranking.
- active IC search continues until normal motorway use is materially sufficient, and via-IC candidates must contain meaningful motorway distance.
- fullscreen/software-rotation viewport refresh now invalidates Leaflet size and explicitly redraws the active route at two settle points to cover iOS viewport settling.
- no HGV restriction is weakened and no car/straight-line fallback is added.

Safety tag: `backup-pre-FINAL38-HIGHWAY-ADOPTION-FULLSCREEN-ROUTE-20261007` -> `84effdd4fc616f8c4c8e9b508cd5c673d5e92dfd`.

PR #174 validation before canonical bookkeeping:
- Truck route readiness / API / real Edge 320/390: `37639777479`, PASS.
- Browser regression: `37639777130`, PASS.
- Edge explicitly asserts the active route remains visible before fullscreen, after fullscreen viewport resize, and after software rotation.

Do not call FINAL.38 production-complete until PR #174 is merged and main regression, Vercel production, GitHub Pages, and live FINAL.38 evidence are terminal PASS.

## 2026-10-07 FINAL.38 production release complete

FINAL.38 is released and production-verified.

- PR #174 merged to `main` at `f1987f5f2c73c0c642d36ce72959836233c885e1`.
- Immutable safety tag: `backup-pre-FINAL38-HIGHWAY-ADOPTION-FULLSCREEN-ROUTE-20261007` -> `84effdd4fc616f8c4c8e9b508cd5c673d5e92dfd`.
- Final PR Truck route readiness / API / real Edge run `37640151684`: PASS.
- Final PR Browser regression run `37640151587`: PASS.
- Main Browser regression run `37640387020`: PASS.
- GitHub Pages deployment run `37640385887`: PASS.
- Vercel production deployment `dpl_6j227M7n3db77s3hfFACap9M7XyM`: READY for the exact merge commit.
- Public `version.json` and routing asset report `2026.10.07-FINAL.38`.

FINAL.38 closes the two field regressions reported after FINAL.37:
- a bounded active-IC HGV motorway candidate can now win without being pushed back through the old near-fast +2min band;
- active route geometry is explicitly redrawn after fullscreen and software-rotation Leaflet viewport changes.

The next evidence step is real-device retest of the same highway case and fullscreen route visibility. If the exact highway still does not appear, capture the concrete origin/destination and investigate provider/OSM IC data rather than weakening HGV safety globally.

After this release, return to the intentionally paused `AN15_REAL_EVIDENCE_ACCUMULATION_AND_PROMOTION_GATE`.

## 2026-10-08 FINAL.39 route robustness

New field evidence after FINAL.38 showed:
- active route geometry could still be invisible in fullscreen MAP even though SVG path elements existed;
- route acquisition sometimes timed out;
- longer destinations were less likely to use a practical highway.

Root causes and corrections:
- regression had asserted DOM path persistence, not visible viewport overlap. FINAL.39 exposes `fitActive()` and refits the remaining active route after fullscreen/software-rotation viewport settle.
- client timeout was 15s while server work could exceed that. FINAL.39 uses a 20s client route budget, starts bounded junction discovery in parallel with baseline ORS, caps Overpass at 2.8s, and caps via-IC ORS at 5.5s.
- long-route discovery stopped too early because motorway sufficiency was capped at 18km and combined IC access at 18km. FINAL.39 lets motorway target scale to 45km, junction radius to 25km, per-end access to 25km, and combined prefilter to 35km.
- FINAL.36 final detour safety caps remain unchanged; exact HGV restrictions and no-car fallback remain intact.

Safety tag: `backup-pre-FINAL39-ROUTE-ROBUSTNESS-20261007` -> `170289c08866bf6120df46d5c9545ed22e3a9b35`.

PR #177 validation before canonical bookkeeping:
- Truck route readiness / API / real Edge 320/390: `37643412185`, PASS.
- Browser regression: `37643412287`, PASS.
- Browser now asserts route geometry is actually inside the visible MAP before fullscreen, after fullscreen, and after software rotation.
- API test proves a long route still performs active IC search when normal motorway usage already exceeds the old 18km cap and the useful IC pair exceeds the old combined 18km access prefilter.

Do not call FINAL.39 production-complete until PR #177 is merged and main regression, Vercel production, GitHub Pages, and live FINAL.39 evidence are terminal PASS.

## 2026-10-08 FINAL.39 production release complete

FINAL.39 is released and production-verified.

- PR #177 merged to `main` at `6b843d988fddba509cedcd590c6fe71ba1afd6db`.
- Immutable safety tag: `backup-pre-FINAL39-ROUTE-ROBUSTNESS-20261007` -> `170289c08866bf6120df46d5c9545ed22e3a9b35`.
- Final PR Truck route/API/real Edge run `37643816604`: PASS.
- Final PR Browser regression run `37643816472`: PASS.
- Main Browser regression run `37644030491`: PASS.
- GitHub Pages run `37644029832`: PASS.
- Vercel production `dpl_7Brq9TY4PciGB65jAQoLWi1rNwm4`: READY for the exact merge commit.
- Public `version.json` and routing asset report `2026.10.08-FINAL.39`.

FINAL.39 behavior:
- fullscreen/software rotation refits the remaining active route into the visible MAP after viewport settle;
- client route timeout is 20s and bounded junction discovery starts in parallel with baseline ORS;
- Overpass is capped at 2.8s and via-IC ORS at 5.5s;
- long-distance motorway target can scale to 45km, junction radius to 25km, per-end IC access to 25km, combined prefilter to 35km;
- FINAL.36 final detour caps remain unchanged;
- exact HGV restrictions and no-car/no-straight-line fallback remain preserved.

Next evidence: retest the same long-route/highway, timeout, and iPhone fullscreen cases.

After this release, return to the intentionally paused `AN15_REAL_EVIDENCE_ACCUMULATION_AND_PROMOTION_GATE`.

## 2026-10-08 NEW CHAT HANDOFF CHECKPOINT — resume from here

This checkpoint exists specifically so a fresh ChatGPT conversation can continue VENDRIVE without relying on chat history.

### Authority and exact recovery order
The authoritative source is **latest synchronized `main` plus canonical repository files**, not prior chat messages, old PR branches, or remembered version numbers.

At the start of a new chat:
1. fetch latest `main`;
2. read `AGENTS.md`;
3. read `.ai/STATE.json`;
4. read `.ai/HANDOFF.md`;
5. read `AI_ROADMAP.md`;
6. read `.ai/LAST_RUN.json`;
7. read `.ai/DECISIONS.md`;
8. read `.ai/WORKFLOW.md`;
9. only then decide whether any implementation work is actually open.

Do not resume from historical PRs or branches. FINAL.37 PR #172, FINAL.38 PR #174, and FINAL.39 PR #177 are completed history.

### Current production baseline
- Public app: **2026.10.08-FINAL.39**.
- Analytics engine: **AN14B3B5**.
- DB/schema: **4 / 4**.
- FINAL.39 product merge: `6b843d988fddba509cedcd590c6fe71ba1afd6db`.
- FINAL.39 closeout commit before this continuity checkpoint: `d0d9f6668043793a50f0a1225dd5726e8da137af`.
- PR #177: merged.
- Vercel production: `dpl_7Brq9TY4PciGB65jAQoLWi1rNwm4`, READY for the exact product merge SHA.
- GitHub Pages: run `37644029832`, PASS.
- Main Browser regression: run `37644030491`, PASS.
- Final PR Truck route/API/real Edge: `37643816604`, PASS.
- Final PR Browser regression: `37643816472`, PASS.
- Immutable pre-edit tag: `backup-pre-FINAL39-ROUTE-ROBUSTNESS-20261007` -> `170289c08866bf6120df46d5c9545ed22e3a9b35`.
- Public `version.json` and `truck-routing.js` were live-verified as `2026.10.08-FINAL.39`.

### Why FINAL.39 exists
The user real-device-tested FINAL.38 and reported three concrete field failures:
1. the route line still was not visible after entering fullscreen MAP;
2. route acquisition sometimes timed out;
3. longer-distance destinations appeared **more likely** to avoid usable highways.

These observations superseded the earlier assumption that FINAL.38 had solved the field problem.

### FINAL.39 root causes and implemented corrections
**Fullscreen route**
- Previous regression only proved that route SVG paths still existed in the DOM.
- That did not prove the route was actually inside the visible MAP viewport.
- FINAL.39 exposes route-client `fitActive()`.
- Fullscreen and software-rotation viewport settling now:
  - invalidates Leaflet size,
  - redraws the active route,
  - then refits the **remaining active route** into the visible MAP unless follow-current-position mode is active.
- The browser regression now checks actual geometric overlap between route path bounds and the visible MAP rectangle before fullscreen, after fullscreen, and after software rotation.

**Timeout**
- FINAL.38 client timeout was 15 seconds.
- Server-side bounded work could legitimately take longer: baseline ORS plus junction discovery plus via-IC ORS.
- FINAL.39 client route request budget is **20 seconds**.
- OSM motorway-junction discovery starts in parallel with the baseline ORS request.
- Overpass wall timeout is **2.8 seconds**.
- Via-IC ORS timeout is **5.5 seconds**.
- This removes the known client-before-server timeout mismatch without making requests unbounded.

**Long-distance highway bias**
- FINAL.38 motorway sufficiency stopped active discovery once normal candidates contained up to 18km motorway.
- Entry/exit IC access filtering also had an 18km combined cap.
- These fixed limits disproportionately hurt long routes.
- FINAL.39 changes candidate discovery bounds:
  - motorway sufficiency target: 55% of primary distance, capped at **45km**;
  - junction search radius: up to **25km**;
  - per-end IC access: up to **25km**;
  - combined entry+exit access prefilter: up to **35km**.
- These are only discovery/candidate-generation bounds.

### Safety constraints that were NOT weakened
Keep all of these unless the user explicitly authorizes a new design and it is proven safe:
- routing profile stays `driving-hgv`;
- preserve registered height / width / length / gross weight / optional axleload;
- ferries avoided;
- highway OFF avoids highways/tollways;
- no car fallback;
- no straight-line fallback;
- at most two active via-IC route candidates;
- all ORS route calls share the warm-instance 30 route-call/minute guard;
- FINAL.36 final detour envelope remains authoritative:
  - max duration = primary + min(20%, 8 minutes);
  - max distance = primary + min(30%, 10km);
- do not globally loosen HGV safety merely to force highway use.

### What automated verification currently proves
FINAL.39 automated tests prove:
- long routes can still trigger active IC discovery even when normal motorway usage already exceeds the old 18km cap;
- useful IC pairs beyond the old combined 18km access filter can be evaluated;
- active via-IC routes still carry exact HGV restrictions;
- final global detour caps remain;
- route acquisition/client logic passes Node/API tests;
- real Edge 320/390 regressions pass;
- route geometry is inside the visible MAP viewport after fullscreen and software rotation in the automated browser fixture.

Automated PASS does **not** replace real iPhone field confirmation.

### Exact next user-facing evidence required
The user has **not yet re-tested FINAL.39 on the real iPhone after production release**.

The next step is therefore NOT more speculative code changes. Ask the user to re-test the same field cases and report:
1. on the same long-distance destination, does highway ON now use the expected highway more often / correctly?
2. does route acquisition still time out?
3. after route is visible in normal MAP, does entering fullscreen immediately show the route?
4. if fullscreen is software-rotated with the 🔄 button, does the route remain visible?

If all four are good, no routing maintenance is open.

If any one still fails, treat it as **new real-device evidence** and open a new bounded maintenance phase. Before production edits:
- fetch latest main again;
- create a new immutable annotated `backup-pre-...` safety tag at the exact current main;
- reproduce/instrument the exact failing condition;
- do not rerun unrelated FINAL.39 gates unless a prerequisite changed;
- do not blindly widen route constraints.

### If highway still fails after FINAL.39
Do not keep adjusting generic thresholds first.
Prefer evidence from the **exact failing origin/destination** and inspect:
- whether active highway search actually attempted;
- junction count / evaluated pair count / accepted pair count;
- selection value;
- motorway meters in normal and active candidates;
- whether a via-IC route was rejected by the unchanged final time/distance safety envelope;
- whether OSM motorway_junction data around origin/destination is incomplete;
- whether ORS rejects or reshapes the via-IC HGV route because of vehicle restrictions.

If necessary, add bounded diagnostic telemetry that exposes non-sensitive routing decision metadata. Never fabricate or infer a safe HGV route that the provider did not return.

### Fullscreen failure if it persists on iPhone
If real iPhone still shows no route in fullscreen despite FINAL.39 browser overlap PASS, treat this as an iOS/Safari rendering/viewport-specific issue rather than assuming route data is absent.
Investigate, in this order:
1. actual route layer/path computed bounds after fullscreen settle;
2. Leaflet map container size and map pane transform;
3. software-rotation CSS transform and transform-origin;
4. clipping/overflow of SVG/overlay panes;
5. whether refit occurs while viewport dimensions are transient;
6. whether a later iOS visual-viewport resize moves the map after the 260ms settle pass.

A future fix may need listening to `visualViewport.resize` / `orientationchange` or a longer event-driven settle, but do **not** implement that by assumption without reproducing the field behavior.

### AN15 status
Normal project phase is still `AN15_REAL_EVIDENCE_ACCUMULATION_AND_PROMOTION_GATE`, but it is **intentionally paused by product decision**.
Do not reopen AN15 just because a new chat starts.
Do not restore the withdrawn OCR/Analysis UI.
Do not add a manual sales-outcome capture workflow unless the user explicitly reopens that scope.
Do not weaken exact interval / no-lookahead evidence rules.

### User continuation behavior
If the user says `進めて`, `続けて`, `やって`, or equivalent after reporting a concrete FINAL.39 field failure:
- treat it as permission to continue all safe reversible work in that turn;
- investigate first, then implement if evidence supports it;
- continue through finite relevant verification, merge, deploy, live verification, and canonical bookkeeping;
- stop only at COMPLETE / HUMAN_REQUIRED / TECHNICAL_BLOCKER / IRREVERSIBLE_APPROVAL_REQUIRED.

### Short resume sentence
A fresh chat can start with: **「VENDRIVE続き。GitHubの最新mainとcanonical filesを正として、FINAL.40本番完了後のiPhone実機確認から再開して。」**


## 2026-10-08 FINAL.40 iPhone fullscreen + JCT corridor validation

New real-device evidence after FINAL.39 opened a bounded maintenance scope:
- long-distance route acquisition succeeds in normal MAP but can time out when started from fullscreen MAP on iPhone;
- highway ON can still use materially less motorway than expected on longer trips where a farther/JCT-connected corridor is plausible.

FINAL.40 validated changes on PR #180:
- starting a route while MAP is already active/fullscreen no longer re-clicks the MAP tab and trigger a redundant full `renderMap()`;
- fullscreen viewport settle keeps Leaflet size invalidation but skips active-route redraw/refit while a route request is busy;
- the 20s client route timer is cleared as soon as the response body is received, before local route parsing/drawing/fitting;
- the existing maximum-two via-IC budget now evaluates one balanced pair and, when available, one geographically distinct bounded corridor so ORS `driving-hgv` can traverse farther motorway/JCT networks;
- long-route motorway discovery target may scale to 80km, while the FINAL.36 final time/distance detour caps remain unchanged;
- exact vehicle restrictions, max-two extra routes, warm 30 route-call/min guard, and no car/straight-line fallback remain unchanged.

Safety tag: `backup-pre-FINAL40-IOS-FULLSCREEN-HIGHWAY-JCT-20261007` -> `9541bd9d1d8242ec880f87315ae4fcf05052b006`.

Validation:
- PR #180 Truck route readiness / API / real Edge: `37699925874`, PASS.
- PR #180 Browser regression: `37699925873`, PASS.

Do not call FINAL.40 production-complete until PR #180 is merged and main regression, GitHub Pages, Vercel production, and live FINAL.40 evidence are terminal PASS. After release, the next evidence is the exact iPhone fullscreen timeout case and the same long-distance highway/JCT case. AN15 remains intentionally paused.


## 2026-10-08 FINAL.40 production release complete

FINAL.40 is released and production-verified.

Release evidence:
- immutable safety tag: `backup-pre-FINAL40-IOS-FULLSCREEN-HIGHWAY-JCT-20261007` -> `9541bd9d1d8242ec880f87315ae4fcf05052b006`;
- product PR #180 merged at `7f58726df3ed7a69820013f94f78e80d914f32f6`;
- PR #180 Truck route readiness / API / real Edge run `37699925874`: PASS;
- PR #180 Browser regression run `37699925873`: PASS;
- follow-up PR #179 merged at `1aefd847ffc38945d305e80c560fe1e9f8b2a714`; relative to the product merge, its effective delta is test-only (`tests/run-truck-route-gates.mjs`);
- final Truck route readiness run on that follow-up: `37709837666`, PASS;
- main Browser regression on the identical FINAL.40 product tree: `37700422796`, PASS;
- current-main GitHub Pages deployment: `37709999513`, PASS;
- Vercel production deployment `dpl_H6MTgzUTv4z72HQSERcJcgBdRY8H`: READY for Git SHA `1aefd847ffc38945d305e80c560fe1e9f8b2a714`;
- public `version.json`: `2026.10.08-FINAL.40`;
- public `truck-routing.js`: `assetVersion = 2026.10.08-FINAL.40`.

The safety contract remains unchanged:
- routing profile is `driving-hgv`;
- registered height / width / length / gross weight / optional axle load remain authoritative;
- no passenger-car fallback;
- no straight-line fallback;
- highway OFF avoids highways/tollways/ferries;
- highway ON still uses at most two extra via-IC ORS candidates;
- the warm-instance route-call guard remains;
- FINAL.36 final detour envelope remains authoritative: duration primary + min(20%, 8 minutes), distance primary + min(30%, 10km).

### Exact resume point after FINAL.40

The implementation/release task is complete. The next step is **real iPhone confirmation**, not more speculative threshold changes.

Retest the same field cases:
1. Start the same long route while already in fullscreen MAP. Confirm whether route acquisition still times out.
2. On the same long-distance destination with highway ON, confirm whether the selected route uses the expected longer motorway/JCT-connected path.
3. Confirm the route line is visible in fullscreen.
4. Confirm the route remains visible after the software `🔄` rotation.

If any item still fails:
- treat the exact result as new real-device evidence;
- inspect the exact origin/destination and the returned routing metadata before changing thresholds;
- for highway failure inspect `highwaySearch.attempted`, junction/evaluated/accepted/finalEligible counts, `selection`, motorway meters, via timeout count, and whether the final detour envelope rejected a candidate;
- for fullscreen failure prioritize iPhone/Safari viewport/render timing, Leaflet pane/SVG state, and orientation/visual-viewport behavior;
- do not weaken HGV restrictions or restore any unsafe fallback.

AN15 remains intentionally paused. Do not restore OCR/Analysis or reopen learned numeric promotion unless explicitly authorized.


## 2026-10-08 FINAL.41 directional reroute + turn-aware zoom validation

User field feedback opened a new bounded navigation-improvement scope after FINAL.40.

FINAL.41 validated behavior:
- initial route search remains direction-agnostic;
- manual recalculation remains direction-agnostic;
- only sustained off-route automatic rerouting may include a reliable travel heading;
- reliable heading uses accurate raw GPS heading while moving, otherwise an accurate movement vector, otherwise no bearing constraint;
- the relay maps that heading to an ORS start-bearing sector with `optimized=false` while keeping `driving-hgv` and exact registered vehicle restrictions;
- MAP current-position follow detects a significant upcoming route bend from route geometry and moves at most one zoom level per GPS update toward zoom 16/17/18/19 as the turn approaches, then relaxes afterward;
- highway/JCT selection, FINAL.36 detour caps, upstream-call guards, and no-car/no-straight-line policies are unchanged.

Safety tag: `backup-pre-FINAL41-DIRECTIONAL-REROUTE-TURN-ZOOM-20261008` -> `695eaa74716446f3e1f147be226d46521b7747a8`.

Validation:
- PR #183 Truck route readiness / API / real Edge 320/390: `37720662646`, PASS.
- PR #183 Browser regression: `37720662617`, PASS.

Do not call FINAL.41 production-complete until PR #183 is merged and Pages/Vercel/live FINAL.41 evidence is terminal PASS. AN15 remains intentionally paused.


## 2026-10-08 FINAL.41 production release complete

FINAL.41 is released and production-verified.

Release evidence:
- immutable safety tag: `backup-pre-FINAL41-DIRECTIONAL-REROUTE-TURN-ZOOM-20261008` -> `695eaa74716446f3e1f147be226d46521b7747a8`;
- PR #183 merged at `b8427d859afe0c9cc05d26f55859022c41c11037`;
- PR Truck route readiness / API / real Edge run `37720662646`: PASS;
- PR Browser regression run `37720662617`: PASS;
- main Browser regression run `37720926478`: PASS;
- GitHub Pages run `37720925836`: PASS;
- Vercel production deployment `dpl_7sUicoU7Pbk1TtejLZWBKGwefmNa`: READY for exact merge SHA `b8427d859afe0c9cc05d26f55859022c41c11037`;
- public `version.json`: `2026.10.08-FINAL.41`;
- public `truck-routing.js`: `assetVersion = 2026.10.08-FINAL.41`.

FINAL.41 behavior:
- initial search and manual recalculation ignore travel direction, as requested;
- only sustained off-route automatic rerouting may add a reliable start bearing;
- unreliable direction evidence falls back to normal HGV rerouting without a bearing constraint;
- ORS remains `driving-hgv` with exact registered vehicle restrictions;
- MAP current-position follow gradually zooms toward significant upcoming route bends one level per GPS update and relaxes afterward;
- FINAL.40 highway/JCT logic and FINAL.36 final detour envelope remain unchanged.

### Exact next evidence

Automated PASS is not real-device confirmation. On the iPhone:
1. intentionally leave the active route while moving and verify the automatic reroute starts naturally in the current travel direction instead of sending the vehicle backward;
2. with MAP current-position follow ON, approach a clear turn and verify gradual zoom-in;
3. after the turn, verify zoom relaxes naturally;
4. report any exact failure as new field evidence before changing thresholds again.

AN15 remains intentionally paused. OCR/Analysis stays withdrawn.


## 2026-10-08 FINAL.42 production release complete

FINAL.42 is released and production-verified.

Release evidence:
- immutable safety tag: `backup-pre-FINAL42-ARRIVAL-WORK-DETAILS-20261008` -> `1a84a1c5830d39b715990753fc327a059eaa7f1f`;
- PR #186 merged at `55f304892fcb626a73a755c4a8e0129272da91c7`;
- PR Truck route readiness run `37723986337`: PASS;
- PR Browser regression run `37723986287`: PASS;
- main Browser regression run `37724083359`: PASS;
- GitHub Pages run `37724082816`: PASS;
- Vercel production deployment `dpl_8RTReXLPWn2fLGWLCAQhNNM25xCR`: READY for exact merge SHA `55f304892fcb626a73a755c4a8e0129272da91c7`;
- public `version.json`: `2026.10.08-FINAL.42`;
- public `truck-routing.js`: `assetVersion = 2026.10.08-FINAL.42`.

FINAL.42 behavior:
- arrival cards show pending order type / subtype / full detail / remaining deadline state;
- arrival cards show every active incomplete task assigned to that machine;
- arrival task rendering is separate from Today-list task decoration;
- unchecked tasks remain incomplete when the visit is completed;
- routing/HGV/highway/JCT/directional-reroute/turn-zoom behavior is unchanged.

### Exact next evidence

Automated PASS is not real-device confirmation. On the iPhone, when an arriving machine has an order and multiple tasks:
1. confirm the full order details are visible on the arrival card;
2. confirm every active incomplete task is visible before swiping;
3. leave one task unchecked during completion and confirm it remains incomplete;
4. continue the already-pending FINAL.41 and FINAL.40 field checks when convenient.

AN15 remains intentionally paused. OCR/Analysis stays withdrawn.


## 2026-10-08 FINAL.43 production release complete

FINAL.43 is released and production-verified.

Release evidence:
- immutable safety tag: `backup-pre-FINAL43-OFFICE-INTERNAL-HGV-ROUTE-20261008` -> `af8f34f363b25ea1885df22adc35dc6b01ac3ec0`;
- PR #189 merged at `e648323947019745e507015f61ddb0b464163f43`;
- PR Truck route readiness run `37730660379`: PASS;
- PR Browser regression run `37730661344`: PASS;
- main Browser regression run `37730783341`: PASS;
- GitHub Pages run `37730782368`: PASS;
- Vercel production deployment `dpl_9HEPeoR4Cd8QLSb5GuA1FuHn7HWM`: READY for exact merge SHA `e648323947019745e507015f61ddb0b464163f43`;
- public Pages and Vercel `version.json`: `2026.10.08-FINAL.43`.

FINAL.43 behavior:
- office list rows/buttons start the internal VENDRIVE `driving-hgv` route;
- office MAP pins start the same internal route instead of immediately opening Google Maps;
- office destinations are tracked separately from vending-machine visit destinations;
- office arrival ends routing without opening machine visit/task/order arrival actions;
- the active-route external-navigation button remains available;
- existing HGV restrictions, highway/JCT logic, direction-aware reroute, turn-aware zoom, provider-call guards, and FINAL.36 detour caps are unchanged.

Field evidence carried forward:
- FINAL.42 arrival-card task display: user confirmed OK;
- FINAL.42 order-detail display: not explicitly confirmed yet;
- FINAL.41 direction-aware reroute and turn-aware zoom: pending;
- FINAL.40 fullscreen/highway behavior: pending.

### Exact next evidence

On the iPhone:
1. tap an office from the office list and confirm the internal route opens;
2. tap the office MAP pin and confirm the same internal route opens;
3. arrive near the office and confirm routing ends without a vending-machine arrival card;
4. continue the still-pending FINAL.40/41 checks when convenient.

AN15 remains intentionally paused. OCR/Analysis stays withdrawn.


## 2026-10-08 FINAL.44 production release complete

FINAL.44 is released and production-verified.

Release evidence:
- immutable safety tag: `backup-pre-FINAL44-TASK-THRESHOLD-GAUGE-20261008` -> `712f89119ce14ed62cb028cbaafdb46e2c730f64`;
- PR #192 merged at `afcbf0b639959fa6c3d80bf202021f060d487593`;
- PR Truck route readiness run `37733253158`: PASS;
- PR Browser regression run `37733253132`: PASS;
- main Browser regression run `37733379642`: PASS;
- GitHub Pages run `37733378870`: PASS;
- Vercel production deployment `dpl_6aoh9uco7ahAzzr53MtxV6Y9Egqw`: READY for exact merge SHA `afcbf0b639959fa6c3d80bf202021f060d487593`;
- public Pages and Vercel `version.json`: `2026.10.08-FINAL.44`.

FINAL.44 behavior:
- task-card gauge fill is relative to the configured auto-completion threshold;
- a 70% threshold means 35% actual progress fills 50% of the gauge and 50% actual progress fills about 71.4%;
- task detail uses the same threshold-relative gauge;
- the text still shows the true actual completion percentage;
- task auto-completion logic is unchanged.

Field evidence carried forward:
- FINAL.42 arrival-card task display: user confirmed OK;
- FINAL.42 order-detail display: pending;
- FINAL.43 office internal route: pending;
- FINAL.41 direction-aware reroute + turn-aware zoom: pending;
- FINAL.40 fullscreen/highway: pending.

### Exact next evidence

On the iPhone, use a task with a completion threshold below 100% and confirm:
1. the task-tab card gauge fills relative to that threshold;
2. the task-detail gauge uses the same scale;
3. the displayed numeric completion percentage remains the actual percentage.

AN15 remains intentionally paused. OCR/Analysis stays withdrawn.


## 2026-10-08 real-device highway-selection mismatch after FINAL.44

User field result:
- recent FINAL.41/42/43/44 changes are basically OK in real use;
- remaining concrete issue: with highway ON, VENDRIVE still sometimes stays off the expressway on a route where Google Maps uses the expressway.

Current routing evidence:
- `/api/route` already returns `selection`, `usage.motorwayMeters`, and `highwaySearch` diagnostics including attempted/junctions/evaluated/accepted/finalEligible/viaTimeouts/motorwayTargetMeters/bestExistingMotorwayMeters;
- those diagnostics are not currently surfaced in the VENDRIVE UI.

Do not fix this by blindly widening FINAL.36 detour caps or weakening HGV constraints. The next bounded step is to capture the existing diagnostics for one failing real-device route, classify whether the cause is provider candidate generation, IC discovery, via timeout, or final eligibility rejection, and only then change routing behavior if needed.

Preserve:
- `driving-hgv`;
- exact registered height/width/length/weight/optional axle load;
- maximum two active via-IC probes;
- warm 30 route calls/min guard;
- no passenger-car fallback;
- no straight-line navigation fallback;
- FINAL.36 final safety envelope unless a deliberate product decision supersedes it.

Exact resume point: expose/capture highway-search diagnostics for the failing route, reproduce once, classify the cause, then open a new safety-tagged routing maintenance scope only if code changes are justified.


## 2026-10-08 FINAL.45 highway diagnosis deployed — affected-route evidence pending

FINAL.45 is released and production-verified. It does **not** claim the expressway-selection problem is fixed.

- Safety tag: `backup-pre-FINAL45-HIGHWAY-DIAGNOSTICS-20261008` -> `f6c5052d0def10a5f64ab842395bcbab04f5a7ec`.
- Product PR #196 merged at `da376f589387144774c7d7e8dc6eb6f024a919b9`.
- Final PR Truck route API / real Edge run `37751032915` PASS; Browser regression `37751032983` PASS. An initial Edge gate had a harness issue reading collapsed `details` text via `innerText`; it was corrected and retested.
- Main Browser regression `37751257933` PASS; GitHub Pages `37751256803` PASS.
- Vercel production `dpl_Dhk2ZmXDw748B9UfdcxvREmKuf8M` READY for the exact product merge SHA.
- Public Pages and Vercel `version.json` = `2026.10.08-FINAL.45`; public routing asset contains the matching version and diagnostic formatter.

The current route panel has a collapsible `高速診断（原因調査用）` and `診断内容をコピー`. It reports sanitized `selection`, selected/available highway distances, Overpass IC status/count, candidate pair attempts and outcomes (provider rejection, missing feature, insufficient motorway, timeout, other errors), and final adoption counts. Copied text intentionally contains no raw coordinates, destination identity, truck dimensions, or API keys. Results reset on new or failed routing. No additional ORS calls.

**Exact next action (HUMAN_REQUIRED):** user repeats just one real route with highway ON where Google Maps uses expressway but VENDRIVE does not; opens the route panel's `高速診断（原因調査用）`; taps `診断内容をコピー`; pastes the diagnostic text into chat. A screenshot of expanded diagnostics is an alternative. Do not ask for full location until needed after reading the sanitized report.

**Next engineering step after user evidence:** classify IC data absence, no viable IC pairs, ORS HGV rejection/timeouts, or rejected final candidates before a separately safety-tagged, bounded code fix. Do not blindly widen FINAL.36 detour caps, relax exact driving-hgv restrictions, exceed two active via probes, remove warm 30-call/min guard, or add car/straight-line fallback.

User says recent other changes are basically OK; only highway selection remains unresolved. AN15 is still intentionally paused and OCR/Analysis remains withdrawn.


## 2026-10-08 FINAL.46 timeout fix merged; Vercel quota blocker

User clarified that the route times out before any route is displayed. FINAL.45 highway diagnostics cannot be copied without a successful route. This is the authoritative latest checkpoint.

FINAL.46 changes upstream fetch+JSON body deadline handling and caps optional motorway via-IC probes to the remaining 14.5-second server budget. A validated base HGV route is preserved when optional probes overrun. The HGV dimensions, max two IC probes, warm 30 calls/min, no car fallback and FINAL.36 detour bounds were NOT changed.

Safety tag: backup-pre-FINAL46-HGV-TIMEOUT-BOUNDS-20261008 -> be83e6c8aee36caa114dc8926425bff81555d305.

Product PR #199 merged at c2307edf38c1e1256c3eaa125e86d8e9fd461edc. PR route test 37754575289 PASS; PR browser 37754575245 PASS; main browser 37754745261 PASS; Pages 37754744610 PASS.

Critical blocker: Vercel rejected an explicit production deployment with HTTP 402, api-deployments-free-per-day (>100 deployments/day), retryAfter=86400. Public GitHub Pages is FINAL.46, but Vercel route API remains FINAL.45. Do not claim FINAL.46 production complete or real-device verified.

Next after quota reset: recover exact latest main and make ONE deployment to the existing Vercel project; require READY, matching git SHA, Vercel public version.json FINAL.46. If a payment/plan change is proposed, require explicit user approval. Avoid repeat deploy calls while blocked.

Only after backend matches ask the user to re-test the exact route; if it still fails, request exact displayed error and approximate distance (or endpoints with consent). AN15 remains paused and OCR/Analysis withdrawn.


## 2026-10-09 FINAL.46 backend deployed — iPhone retest pending

This is the newest authoritative checkpoint and supersedes the earlier FINAL.46 quota-blocker section.

Vercel accepted deployment dpl_4hqEhQPKHQJUHgY3io8XCKj4Bpum from exact main SHA 8155695040e877614081a927aa39d7cfe534da35, target production; deployment finished READY. No payment or plan change.

Live Pages and Vercel /version.json both report 2026.10.08-FINAL.46, so the upstream fetch/JSON-body timeout bound and the optional highway via-IC time budget are now deployed, not just merged.

Prior tests remained green: FINAL.46 route readiness workflow 37754575289, PR browser 37754575245, main browser 37754745261, Pages 37754744610 and documentation closeout Pages 37755343380.

**Next HUMAN_REQUIRED step:** User retries once the same previously timed-out highway-ON route safely while parked. If route appears, use the existing privacy-safe 高速診断 for any motorway selection mismatch; if still timed out, record displayed error and trip distance (endpoints only with consent). Do not assert field issue fixed merely because deployment is READY.

HGV vehicle constraints, max-two IC attempts, warm 30 route calls/min, FINAL.36 safety detour caps and AN15 pause are preserved.


## 2026-10-09 FINAL.46 detailed pause checkpoint — no work automatically authorized

**Owner intent (latest):** The owner asked for a detailed, durable handoff of what has been done and where work stopped, plus a reusable new-chat prompt. This is deliberately a **pause and documentation-only checkpoint**, **not** permission to start a new phase, run experiments, change routing, or ask the owner to work immediately. Wait for a new explicit instruction after reporting/recognizing the current state.

### Source of truth and exact current boundary

- Canonical repository: `tenta0604/VENDRIVE2`, production `main`, Windows project directory `E:\\VENDRIVE2`. Legacy `tenta0604/VENDRIVE` is not in scope.
- This documentation checkpoint began from verified main `cadfc1ca5e5f65998dc5e5a54371ef7cdc9f7d20` (PR #201 documentation closeout). On any future turn **fresh-check latest main**; this SHA is historical evidence, not a pinned future HEAD.
- Canonical recovery order: `AGENTS.md` → `.ai/STATE.json` → `.ai/HANDOFF.md` → `AI_ROADMAP.md` → `.ai/LAST_RUN.json` → `.ai/DECISIONS.md` → `.ai/WORKFLOW.md`.
- Latest visible app release: **`2026.10.08-FINAL.46`**, deployed both to GitHub Pages `https://tenta0604.github.io/VENDRIVE2/` and to the Vercel routing API `https://vendrive2-ocr-relay.vercel.app/`. Both public `version.json` endpoints were fresh-checked on 2026-10-09 and returned FINAL.46.
- Vercel production deployment `dpl_EKLbpJ4rgm7mDenWcxZ4KidAqcqU` was **READY at exact source SHA `cadfc1ca5e5f65998dc5e5a54371ef7cdc9f7d20`**; earlier first successful quota-recovery deployment `dpl_4hqEhQPKHQJUHgY3io8XCKj4Bpum` was READY at `8155695040e877614081a927aa39d7cfe534da35`. The 2026-10-08 daily-deployment cap (HTTP 402) is resolved, with **no owner billing or plan upgrade**.
- Product release code PR #199 merged `c2307edf38c1e1256c3eaa125e86d8e9fd461edc`; documentation PR #200 merged `8155695040e877614081a927aa39d7cfe534da35`, and final backend-release documentation PR #201 merged `cadfc1ca5e5f65998dc5e5a54371ef7cdc9f7d20`. FINAL.46 route tests `37754575289`, PR Browser `37754575245`, main Browser `37754745261`, and Pages `37754744610` / `37755343380` passed. No fresh real-device test has occurred after FINAL.46.

### Delivered changes, in release sequence

| Release | Delivered / observed | Real-device evidence |
|---|---|---|
| FINAL.40 | Fullscreen MAP routing robustness; highway/JCT corridor and route geometry display improvements | Owner says recent changes are **basically OK**, but highway preference issue was later reported. Do not claim the highway issue is solved |
| FINAL.41 | Direction-aware automatic off-route rerouting; follow-zoom approaching turns | General **basically OK** from owner, not detailed item-by-item certification |
| FINAL.42 | Arrival card shows full pending order type/subtype/details/deadline and **every** incomplete task for arriving machine | Task display **explicitly confirmed OK**; other details included in later general basically-OK report, not separately confirmed |
| FINAL.43 | Tapping office list/map pin opens internal VENDRIVE HGV routing; office arrival avoids vending-machine visit actions | General **basically OK**, no exhaustive field proof |
| FINAL.44 | Task-card and task-detail progress gauges scale to each task's configured auto-completion threshold; actual numeric percent stays real | General **basically OK**, no exhaustive field proof |
| FINAL.45 | Collapsible, copyable, location-free `高速診断（原因調査用）` covering selected motorway length, IC count/pairs, provider failures and rejection eligibility | Production delivered, but failing route **never returned a route**, so no useful real-device diagnosis report was obtained |
| FINAL.46 | Safety-preserving timeout robustness: ORS/Overpass response-header **and JSON-body** timeouts; 14.5s server budget for *optional* via-IC probes; return an already validated HGV baseline instead of waiting for optional probes past deadline | Fully deployed to both hosts; the exact route that timed out **has not yet been retested on iPhone** |

The owner initially described the remaining problem as "Google Maps uses an expressway but VENDRIVE does not." The subsequent **more specific and higher-priority field report** was: "いやそもそもタイムアウトして経路表示できない". Therefore the causal ordering is **(a) make the real HGV route appear without timeout, then (b) evaluate motorway preference**. Do not skip (a), declare it fixed based on CI, or assume Google Maps' passenger-car route is safe for a 2t truck.

### Exact unresolved matters — preserve honest status

1. **Primary unresolved user evidence:** Same iPhone highway-ON route previously failed with a timeout **before displaying any route**. FINAL.46 was deployed afterward, but no user same-route reproduction has confirmed it fixed. A passing test/deployment is not a device-level success.
2. **Secondary route-quality issue:** Once a route can be shown, highway-ON may still under-select expressways compared with Google Maps. The exact failure class (ORS baseline candidates, Overpass IC availability, entry/exit pair discovery, HGV via-route rejection/timeouts, final bounded acceptance) remains unknown. The location-free FINAL.45 diagnostic can be used **only after a successful route response**.
3. **Other functionality:** Owner's "基本全部OK" should be retained as **broad feedback**, not inflated into precise signoff for every earlier FINAL.40–44 subcheck.
4. **AN15:** deliberately PAUSED. No OCR/Analysis UI restoration or learned numeric promotion without explicit separate request.
5. **No outstanding FINAL.46 coding, CI or deployment blocker** at the pause checkpoint. No new product phase is selected.

### Routing and repository safety invariants

- Use only `driving-hgv` with the exact registered vehicle height, width, length, mass and axle load if specified. Never silently route as a passenger car, use an unrestricted route, or substitute straight-line navigation.
- Highways OFF avoids highways/tolls/ferries; highways ON prefers viable HGV motorway routes without unbounded detours.
- Maximum **two additional via-IC ORS candidate probes**; warm upstream route-call guard **30 calls/minute**.
- FINAL.36 **both** final detour limits: duration `<= primary + min(20%, 8 minutes)` **AND** distance `<= primary + min(30%, 10 km)`. No silent relaxation.
- No destructive Git operations, tag movement or speculative refactors. Before any later production-code edit, recover the latest main and make a **new immutable annotated safety tag** at that exact SHA; use bounded PR, CI, merge, Pages/Vercel deployment, same-SHA live verification and canonical closeout.
- The current task is only documentation. Do **not** version-bump, change production JS/API, alter database/schema, use billing, or start new phase here.

### When the owner *later* explicitly resumes troubleshooting

- First recover latest main and seven canonical docs. State that FINAL.46 frontend/backend are deployed; **do not immediately write a new fix**.
- Ask for **one safe, parked/passenger** iPhone retry of the *same* previously timed-out highway-ON route (unless the owner already provides that new result).
- If it **shows a route** but avoids the desired expressway, have the owner open `高速診断（原因調査用）` on MAP route panel and tap `診断内容をコピー`. The copied report excludes raw coordinates and vehicle dimensions. Classify the actual IC/ORS/final-selection problem before scoped code changes.
- If it **still times out**, capture the exact displayed message and approximate trip length, and only ask for origin/destination with consent if necessary. Separate GPS, client 20-second abort, baseline ORS fetch/JSON timeout, and optional via-IC budget. Do not blindly raise global client timeout or loosen HGV restrictions.
- If owner simply requests a **status or handoff** in a new chat, **report status and wait**. No automatic implementation, speculative tests or provider deploy attempts.

### Stop condition for this chat

Checkpoint documentation merged and internally validated; FINAL.46 live verified; **no new task started**. The next action is selected exclusively by a future explicit owner message. The intended output of the new-chat handoff is a concise status acknowledgment, not execution.


## 2026-10-09 FINAL.47 field UX PR validation — release pending

Owner explicitly confirmed the previous FINAL.46 route-acquisition timeout was OK in real use, and then authorized the previously requested field UX improvements. This closes the previously pending timeout observation on the strength of owner feedback; it does not certify the independent highway-preference concern.

Safety tag `backup-pre-FINAL47-FIELD-UX-20261009` is annotated, immutable and points to main `e1ce4b4091a799629d563669c659d4d6eb6757a5`; tag workflow `37907477873` PASS. Product draft PR [#204](https://github.com/tenta0604/VENDRIVE2/pull/204) contains FINAL.47 app version `2026.10.09-FINAL.47`. PR route/API/Edge gate `37909127571` PASS; PR Browser regression `37909127498` PASS.

Changes: nearby arrival candidates now use the destination-machine coordinate as the 100m reference (not the arrival GPS fix); it continues to restrict sequential actions to the unvisited machines on today's plan. All opened dialogs in software-rotated fullscreen MAP use rotated, more compact sheets (scroll only when content cannot fit). A completed task history entry can be tapped for an individual machine completion/pending breakdown. New task completions snapshot machine IDs/names/status/timestamps; older records derive from retained task data when available and report unavailable evidence honestly. Fullscreen MAP alone displays bounded next-turn/highway-section cues derived from provider numeric step indices and classified motorway transitions; no voice and no guessed expressway entrance names. Smooth fractional turn zoom replaces one full-level jump per GPS update. ORS `instructions:true` adds maneuver metadata to existing HGV requests, without additional route calls, and only small sanitized numeric data is returned to the client.

Safety: `driving-hgv`, exact registered restrictions, no passenger-car/straight-line fallback, max two via-IC candidates, warm 30/min upstream-call guard, FINAL.36 dual detour caps, and AN15 pause remain unchanged. DB/schema 4/4, engine AN14B3B5 unchanged.

**Not yet production-verified at this PR checkpoint.** Do not claim FINAL.47 is live until merged main Browser/Pages/Vercel READY and public version checks finish. Actual iPhone device confirmation of FINAL.47 UI remains future field evidence. The next operation is safe final release validation, merge and public verification, not another feature phase.


## 2026-10-09 FINAL.47 production release complete — stop and wait

FINAL.47 product PR #204 merged at `5e67667a3d85c83f11aea43605226f84ce6a5b44`. Pre-edit immutable annotated safety tag `backup-pre-FINAL47-FIELD-UX-20261009` -> `e1ce4b4091a799629d563669c659d4d6eb6757a5` (workflow 37907477873 PASS).

- Final PR Truck route readiness / HGV API / real Edge 320/390 run `37909127571`: PASS.
- Final PR Browser regression run `37909127498`: PASS.
- Main Browser regression run `37909629725`: PASS.
- GitHub Pages deployment run `37909629247`: PASS.
- Vercel production `dpl_Hjzu9pLUYeERc1Z7NFyDuHdLxMgD`: READY for the exact product merge SHA.
- Both public `/version.json` endpoints returned `2026.10.09-FINAL.47` when verified on 2026-10-09. No billing/tier change.

Delivered: destination-anchored 100m neighbor discovery for today's unvisited planned machine visits; landscape/compact modal treatment while MAP is software rotated; per-machine completed/pending task history detail; fullscreen-only upcoming turn/highway-section text based only on ORS numeric maneuvers and verified motorway category changes; fractional zoom easing. No voice or invented IC guidance. Existing HGV restrictions, two additional via-IC maximum, warm 30/min ORS guard, FINAL.36 dual detour caps, user data/DB/schema, AN15 pause, and no-car/no-straight-line fallback preserved.

Owner reported the previously pending FINAL.46 timeout OK **before this release**; this is separate from field certification of FINAL.47. Whether all new dialogs are comfortable on the user's iPhone, all nearby planned machines show correctly, and each cue matches the real approach remains **future owner field evidence**. Highway preference precision is a separate secondary outstanding issue.

**STOP:** No new feature phase or troubleshooting is authorized by this checkpoint. On a later explicit user instruction, fetch fresh main and seven canonical files; do not assume this historical merge SHA is still latest main. AN15 remains intentionally paused.


## 2026-10-09 FINAL.48 navigation HUD field correction — PR validated, production pending

Owner requested: keep vertical/portrait navigation cue at its existing top-center location; shift the cue in all landscape fullscreen variants (native and software-rotated MAP) to the upper-left, with a large direction arrow beside text and distance. Owner separately asked whether turn-proximity automatic zoom IN/OUT is still alive. Code inspection confirms existing `navigationZoomTarget` continues to target 19 within 50m, 18 within 120m, 17 within 260m, and 16 afterward when no significant upcoming bend; `applyTruckNavigationView` eases both directions by at most 0.45 zoom level per follow update, only while follow ON. No zoom implementation change was made. Tests now explicitly confirm post-turn zoom-out as well as approach zoom-in.

Pre-edit main `23f59b5a2c4e28934eaef9c0a2519d492d675a13`. Immutable annotated safety tag `backup-pre-FINAL48-NAV-CUE-20261009-20261009` points exactly to that SHA, workflow `37913311257` PASS. Draft PR [#207](https://github.com/tenta0604/VENDRIVE2/pull/207) implements a large arrow for each supported numeric ORS maneuver and verified motorway transition, portrait centered HUD, native-landscape upper-left HUD and soft-rotated MAP-local upper-left HUD with a margin below the map tag. No new provider calls, unsafe directions, voice, model, HGV vehicle-profile, data or schema changes. Version `2026.10.09-FINAL.48` app/asset.

Product/test head `fd6d0fda80944518e6826f9242db5ee43af6bdd3`: PR Truck route Node/API/real Edge (320/390 incl zoom-out) run `37913947231` PASS, Browser regression run `37913947189` PASS. **At this checkpoint not merged or publicly verified.** Before claiming FINAL.48 shipped, require merged main browser/Pages/Vercel READY plus both public version.json values FINAL.48; document terminal evidence. AN15 remains intentionally paused, no new phase.


## 2026-10-09 FINAL.48 production verification COMPLETE — owner STOP

The preceding FINAL.48 PR-pending section is historical. Product PR [#207](https://github.com/tenta0604/VENDRIVE2/pull/207) merged at `6a84a0139f74cee5c2118ad4c3eaaad996d4256b`. Final PR Truck route Node/API/real Edge (320/390, approach zoom-in and past-corner zoom-out) `37914210715` PASS; final PR Browser regression `37914210633` PASS. Main Browser regression `37914366529` PASS; GitHub Pages deployment `37914365913` PASS. Vercel production deployment `dpl_oapZwu7kCr8JQBBPVQaaHqvWisd1` READY on the exact product merge SHA. Both public Pages and Vercel `version.json` endpoints returned `2026.10.09-FINAL.48`, verified on 2026-10-09.

Features shipped: portrait fullscreen guidance remains top-center; native-landscape and MAP software-rotated landscape guidance at upper-left with large semantic arrow, ORS-based Japanese text and distance. Existing follow-enabled, turn-distance-based fractional automatic zoom-in and zoom-out was preserved and tested. HGV restrictions, provider call limits, FINAL.36 detour limits, no passenger-car fallback, user data, DB/schema 4/4, engine AN14B3B5, and AN15 intentional pause remain unchanged.

**STOP / next owner action:** FINAL.48 is complete. The owner may later test visual comfort and guidance on their iPhone; that live-device signoff has not been performed by automation. No further code changes, unrelated phases, or AN15 progression without explicit user instruction. Fresh-check latest main rather than assuming the above historic merge remains HEAD.


## 2026-10-09 FINAL.49 compact fullscreen nav HUD — PR validated, production pending

Owner provided an iPhone image of the software-rotated fullscreen map: FINAL.48 black direction HUD extended far down the screenshot and covered an excessive central portion of the map. Explicit user direction: pin HUD entirely into the landscape upper-left, keep it much shorter, allow the MAP・本日 tag to be obscured/hidden, do not change portrait placement.

FINAL.49 PR [#210](https://github.com/tenta0604/VENDRIVE2/pull/210): native and soft-rotated landscape HUD width `min(224px, calc(100% - 16px))` rather than `min(44%,410px)`; top/left use `max(8px, env(safe-area-inset-*))`; slightly reduced landscape padding; hide MAP・本日 only during fullscreen landscape. Retain large direction arrow, instruction/distance, the pre-existing portrait top-center and portrait MAP tag. CSS/layout only; HGV, GPS, ORS calls/quotas, user data, engine/DB/schema, follow zoom-in/out and AN15 remain unchanged. APP_VERSION and routing cache/version metadata set `2026.10.09-FINAL.49`.

Pre-edit immutable annotated tag `backup-pre-FINAL49-COMPACT-CUE-20261009` -> `5c2b3b26f625bc5b0912cf8b3704176a8182bd75`; workflow `37917016663` PASS. Product/test commit `ba2a317fc31c838db138e8b2105397ddadb8daa0`. PR Truck route/Node/API/real Edge at 320/390 `37917405398` PASS; PR Browser regression `37917405381` PASS. An earlier test-only flaky zoom-out gate was stabilized by fixing the test starting zoom, keeping the actual GPS callback. **At this checkpoint PR not merged and no production/live FINAL.49 verified.** Next: final PR gates, merge, main Browser and Pages PASS, Vercel READY on exact SHA, both public endpoints FINAL.49, then docs closeout and owner STOP. Real iPhone field acceptance remains separate.


## 2026-10-09 FINAL.49 public release complete — owner STOP

The preceding FINAL.49 PR-pending section is superseded. Owner iPhone screenshot showed FINAL.48 software-rotated landscape cue too large and intruding into map center; FINAL.49 reduces its width to max 224px, moves to safe 8px top-left, hides MAP・本日 only in fullscreen landscape and preserves 56px arrow, Japanese next-turn text/distance and portrait position. Code for GPS follow/zoom and HGV requests was not modified; only zoom regression test race was corrected. PR [#210](https://github.com/tenta0604/VENDRIVE2/pull/210) merged main at `bc83dda66c4f0676872006aa356dd0fba5e25ce5`. Final PR Truck/Node/real Edge `37917628703` PASS and Browser `37917628558` PASS. Main Browser `37917777126` PASS; GitHub Pages `37917776644` PASS; Vercel production `dpl_37PEBYHwQKMzf5YkrsdjdQNS4WvZ` READY on exact main `bc83dda66c4f0676872006aa356dd0fba5e25ce5`. Both public Pages and Vercel version.json endpoints = `2026.10.09-FINAL.49` on 2026-10-09.

**STOP:** User may now confirm visual comfort on iPhone; no real-device acceptance has been inferred from CI. Leave AN15 intentionally paused, high-speed motorway selection accuracy a separate field issue, and route safety/quotas unchanged. Do not reopen PR #210 or start new development without fresh owner direction; always fetch latest main first.


## 2026-10-09 FINAL.50 HGV routing root cause — PR validated, PRODUCTION PENDING

Owner confirmed FINAL.49 compact visual UI OK but reports recurring far-distance timeout and wrong/early expressway exits and missing entries. Root code on FINAL.49 unconditionally requested 3 ORS alternative routes (public API alternatives cap 100km), even on very long trips; also `avoid_features:['ferries']` causes ORS dynamic-weighting distance restrictions. ORS base provider was limited to 9s, then two 6.5s via-IC probes could be wasted; motorway IC search stopped at 55% coverage, capped at 80km, queried at most 80 OSM nodes, and near-fast selection favored surface routes under narrow criteria. Official references: https://openrouteservice.org/restrictions/ and https://giscience.github.io/openrouteservice/v9.10.0/api-reference/endpoints/directions/extra-info/waytype .

FINAL.50 safely reduces alternative route use to <55km as-the-crow-flies and no reroute bearing, bounded one HGV retry on alternative failure, 12s plain HGV budget, skips hopeless optional IC probes under 3s or after baseline retry, and addresses long `avoid_features` dynamic-weight cap by requiring full ORS `waytype` evidence and rejecting any ferry (type 9) or missing coverage. Medium `2004` provider distance errors may retry once with that same strict ferry gate. HGV restrictions, 30/min warm guard, at most two optional IC probes, global 8min/10km candidate detour cap, FINAL.36 reroute bounds, original GPS/zoom, vehicle profile, DB/schema 4/4 and AN15 pause are retained. Raises insufficient-motorway threshold to 85%, broadens bounded near-fast prioritization, improves 200-result Overpass query and private-safe diagnosis.

Pre-edit main `59662534ff65b49cab69ada64c99557e24736054`, immutable annotated safety tag `backup-pre-FINAL50-HGV-ROUTING-ROOT-CAUSE-20261009` -> that main, action `37918957114` PASS. Draft [PR #213](https://github.com/tenta0604/VENDRIVE2/pull/213) product/test head `233c775e6dc9383b40fbc00021d6c7a161a638ee`; route Node/API, dedicated real Edge 320/390 gate `37920551366` PASS; browser regression `37920551383` PASS. This is test evidence with mocked ORS responses, **not proof that user's exact route or public live API is fixed**. Protected Vercel previews do not allow unauthenticated live route tests, and user's failing pair is not yet provided. No public FINAL.50 verified at this point; merge + main Gates/Pages + exact SHA Vercel READY + both public version.json FINAL.50 required. Follow up by asking owner for approximate problem start/end or copying the privacy-safe 高速診断 after use; do not assert highway geometry is optimal. AN15 intentionally paused.


## 2026-10-09 FINAL.50 deployed and public-verified — owner field evidence next

Previous FINAL.50 PR-pending section superseded. [PR #213](https://github.com/tenta0604/VENDRIVE2/pull/213) merged at `1eb762dc1ed4cc5f573f07a6894b77bd02296deb`. Final PR Node/API + real Edge 320/390 `37920822527` PASS; final PR Browser `37920822721` PASS; postmerge Browser `37920983030` PASS, GitHub Pages `37920982456` PASS, Vercel `dpl_4pQfJK7u7oGeLufkLikZ45k7Egwe` READY for exact product merge. Both public Pages and Vercel version endpoints `2026.10.09-FINAL.50`. Code addresses documented ORS 100km alternatives limit, 9s timeout, dynamic avoid-feature distance restrictions with strict provider-waytype ferry inspection, and under-searching via 55% motorway threshold, limited Overpass results and narrow near-fast motorway selection. Global no-excess-detour, HGV restrictions, free quota, two IC probes, original follow zoom, DB/schema4 and AN15 pause preserved.

**Crucial field boundary:** no origin/destination example or user iPhone route-quality measurement was provided, and Vercel branch preview is login-protected; automated Node/Edge tests use mock ORS data, not evidence that the user's exact motorway entrances/exits are correct. When owner returns, ask for an approximate failed route start/end and optional copied 高速診断 from MAP (redacts address/coords/dimensions/keys), and reproduce/evaluate that actual route with authorized access. If blocked by ORS map data/free provider routing model, explain transparently rather than changing to driving-car or claiming a cure. STOP further autonomous development; AN15 remains intentionally paused.


## 2026-10-11 — MIGRATION CHECKPOINT: copied MAP highway diagnostic awaiting paste (FIRST NEXT-CHAT ACTION)

**Owner's explicit latest instruction:** “診断内容はコピーしたけど、新しいチャットに移らないとだから現在地を細かく引き継げるように更新して、新しいチャット用プロンプトを出して。次は俺が診断内容のコピーを渡すところからだよ。” This changes the next input priority: **the text is already copied by the owner but has not been pasted in this/any visible chat or GitHub**. Do NOT assert it was reviewed or ask the user to recreate/copy it again. Start the next chat by accepting the copied text. This docs-only migration update is not product authorization and must not start another coding or release attempt.

**Actual release status:** GitHub `main` held FINAL.50 public release plus a docs-only closeout as of this handoff. PR [#213](https://github.com/tenta0604/VENDRIVE2/pull/213) has ALREADY been merged/closed at historic product merge `1eb762dc1ed4cc5f573f07a6894b77bd02296deb`; do not reopen the draft/legacy branches. Final PR Truck/Node/API/real Edge `37920822527` PASS, PR Browser `37920822721` PASS; main Browser `37920983030` PASS and GitHub Pages `37920982456` PASS. Production Vercel deployment `dpl_4pQfJK7u7oGeLufkLikZ45k7Egwe` was READY at that code merge; both public version.json endpoints returned `2026.10.09-FINAL.50`. Current latest main must be fetched again in next chat, not assumed to equal the historic merge.

**Code/root-cause progress already shipped in FINAL.50:** `api/route.mjs` and `truck-routing.js` address ORS public 100km alternative-route cap (3 alternatives only for direct <55km without reroute heading), bounded plain-HGV fallback for rejected/timed-out alternatives, expensive `avoid_features:['ferries']` distance cap on long highway-ON trips via strict full-coverage ORS `waytype` ferry-absence verification, 12s long-route baseline within 14.5s server/20s browser ceiling, optional via-IC time guard (<3s skip or baseline retry), more complete IC junction sampling (200 versus 80), motorway underuse threshold 85%, bounded near-fast prioritization, and privacy-safe copyable diagnostic counters. Preserve `driving-hgv` registered 2t dimensions/mass, no passenger-car/straight-line substitute, warm 30 upstream route calls/min guard, max 2 optional via-IC probes, global 8-minute/10-km route detour caps, original reroute safeguards, data/schema 4/4, no added paid services and deliberate AN15 pause. Mocks/CI/public version checks do **not** prove a real route's IC choices or solve this owner's specific highway complaint.

**Owner-reported defect under investigation:** before FINAL.50, long-distance route timing out, highway entry opportunities missed and premature motorway exits despite highway ON; FINAL.49 compact landscape cue visually owner-approved. User's new copied diagnostic is the missing ground truth. The diagnosis is expected to include a `VENDRIVE 高速診断 FINAL.50` header (verify actual version, do not assume), selection, motorway km, ORS alternatives/retry strategy, IC discovery/pair counts, failures, time-budget state and explanatory line. It deliberately redacts coordinates/address/vehicle dimensions/API keys. The diagnostics are NOT here: zero actual diagnostic numbers known. 

**Mandatory next-chat action sequence:** (1) fetch current GitHub `main` and seven canonical files `AGENTS.md`, `.ai/STATE.json`, `.ai/HANDOFF.md`, `AI_ROADMAP.md`, `.ai/LAST_RUN.json`, `.ai/DECISIONS.md`, `.ai/WORKFLOW.md`; (2) tell owner to paste the **already-copied** diagnostic and wait for text; (3) read its report version and all lines exactly, reconcile with `api/route.mjs` and `truck-routing.js`; (4) explicitly discriminate timeouts/rejections/route safety and what the source proves vs does not; (5) if diagnostics cannot uniquely locate why wrong ICs are picked, ask *after analysis* for approximate route endpoints and expected entry/exit IC names only, never exact private home/work location; (6) identify one bounded safe fix or explain an ORS/OSM provider-data limitation, and only then undertake a new product safety-tag/PR/test cycle if justified/authorized.

**STOP boundary:** no speculative code changes/merges or new phase merely because a new chat starts, no AN15 restart. This documentation handoff itself reaches COMPLETE when canonical GitHub `main` is consistent. The **next human action** is pasting the saved diagnostic, not a fresh route reproduction.

## 2026-10-11 FINAL.51 HGV medium highway IC retry — release pending

Owner provided the already copied FINAL.50 diagnosis for DCM尾西店 → 飛島コンテナ area. Observed `highway-unavailable`, motorway 0.0km, basic alternatives present and `alternative-timeout` fallback, one ORS candidate, IC not attempted, target motorway 35.7km. Source `api/route.mjs` gated IC on `!baselineRetried` even if retry was quick. This is a **confirmed suppression cause**, NOT proof that the real route supports a specific safe motorway access.

FINAL.51 PR #217 restricts costly alternatives to direct <25km, prioritizes simple HGV for medium trips, and permits IC probe after recovered `alternative-timeout`/`alternative-rejected` only under existing safety, quota, and time bounds. Dynamic-distance/ferry retry remains IC-suppressed. Diagnostic messages distinguish time-budget skips. Mocked ~42km route and short fallback tests passed; no real ORS/owner route replay. Exact HGV 2t dimensions, 30/min quota, max two optional IC probes, 14.5/20s budgets, ferry protection, FINAL.36 detour caps, DB/schema 4, AN15 pause preserved.

Safety annotated tag `backup-pre-FINAL51-IC-RETRY-GATE-20261011` -> exact old main `6fd1250c3388a06caad5b0d3f4ba1fef013ea81f` (38104135671 PASS). Product code/test HEAD `ea92f3a9850edd1b5419343a7f0f75ee911b1f45`, PR Truck/Node/API/real Edge `38104318588` PASS; PR Browser `38104318680` PASS. Current PR #217 is NOT YET MERGED at this checkpoint. Next: final doc-amended checks, merge, verify main Browser + Pages + Vercel READY and both public FINAL.51 version.json. Then owner safely retests same corridor and provides NEW FINAL.51 diagnosis. No old report recopy.

## 2026-10-11 FINAL.51 production release closeout — PR #217 complete

The preceding FINAL.51 PR-pending paragraph is superseded. PR #217 merged at `5cc7c0b258af705c6996d6018e669a722b45a100`, final PR Truck/Node/API/real Edge `38104482648` PASS, PR Browser `38104482589` PASS, main Browser `38104563171` PASS, Pages `38104563073` PASS. Vercel production `dpl_Adv5Pnp5Q5b1K5bbBp1jF5eV6vrV` READY exactly at merged main; freshly fetched public GitHub Pages and Vercel `version.json` both `2026.10.11-FINAL.51` on 2026-10-11. Safety annotated tag `backup-pre-FINAL51-IC-RETRY-GATE-20261011` retained unchanged. All 2t HGV, ferry, max-two IC probes, 30/min and global time/detour bounds preserved; AN15 paused.

**Next boundary HUMAN_REQUIRED:** user, when safely parked or a passenger, repeats approximate DCM尾西店→飛島コンテナ route with highway ON, copies a **NEW** `VENDRIVE 高速診断 2026.10.11-FINAL.51` and pastes it here. Prior FINAL.50 copy was already received and explained. Do not claim correct highway/IC usage until this field result has been reviewed; no additional speculative code changes.

## 2026-10-11 FINAL.52 IC provider recovery — PR #220 release pending

Owner's real FINAL.51 copied diagnosis for DCM尾西店→飛島コンテナ: highway ON, `active-highway-unavailable`, selected motorway 0.0km, baseline HGV no retry, IC additional search **attempted** but `provider-error`, 0 returned junctions, 0 pairs, 0 via-IC requests. This proves FINAL.51 removed the earlier retry IC-skip; exact Overpass HTTP status/network cause is not recorded and must NOT be guessed.

FINAL.52 PR #220 implements one bounded fallback from `overpass-api.de` to independently operated public free `overpass.private.coffee` if first lookup errors, queries junctions by performant bbox and locally enforces original radial inclusion, 6s Overpass query-side/3.1s fetch timeout per provider with at most two sequential lookup requests. Successful results only cached. Location-free diagnostic adds `IC取得先`, `IC取得試行数`, `IC初回失敗`, `IC最終失敗`; enum values do not expose locations/credentials. Existing 2t `driving-hgv` registered restrictions, warm 30/min HGV upstream cap, at most two via-IC probes, 14.5s server/20s client, ferry/detour constraints, paused AN15 and DB/schema 4 stay unchanged.

Immutable annotated safety tag `backup-pre-FINAL52-OVERPASS-RESILIENCE-20261011` points to pre-edit main `c68695223f3473c0674c0e7655aa042f4243b2ea` (issue #219). PR #220 code/test HEAD `dfa480672ab193d95b0f7f158fcaf83871a74e8a`: Truck/Node/API/real Edge action `38105181217` PASS; browser action `38105181191` PASS. Two new provider-failure tests run in isolated Node process, so the deliberate warm-30/min test remains valid. **PR HEAD has not been merged/publicly released at this checkpoint.** Next finish final PR docs CI, merge and verify main Browser/Pages/Vercel/ both public `2026.10.11-FINAL.52` endpoints, then owner safely reruns the same corridor and shares a **NEW FINAL.52 highway diagnosis**. Do not ask owner to repost FINAL.51 report. Simulated cases are not real Overpass response evidence.

## 2026-10-11 FINAL.52 production release verified — next owner highway diagnosis required

The preceding PR-pending note is superseded. PR #220 merged `f6290b52858f5c41c33076ae0d6b78430d730358`; final PR HGV/Node/API/real Edge `38105299934` PASS and Browser `38105299950` PASS; main Browser `38105375746` PASS, Pages `38105375057` PASS, Vercel production `dpl_6ZUy9Cu4U55nueU3AsG7GwaoZFKC` READY on exact product merge. Fresh public frontend and backend version.json returned **2026.10.11-FINAL.52** on 2026-10-11. No schema/DB/engine, vehicle safety, free quota or AN15 changes. After this release, any historical PR branch should not be resumed for more product work.

**Next state HUMAN_REQUIRED:** safely parked/as passenger, owner re-requests DCM尾西店→飛島コンテナ highway ON and pastes NEW `VENDRIVE 高速診断 2026.10.11-FINAL.52`. Compare new IC provider/source/attempt and first/last failure, junction count, pair evaluations, via failures/acceptance, final motorway km. Old FINAL.51 `provider-error` report is received and analyzed, do not ask for it again. Real IC route correctness, usable motorway and free public Overpass uptime remain unverified until actual field data returns. No new speculative code work.

## 2026-10-11 FINAL.53 policy-compliant Overpass IC requests — PR #223 pending release

Owner supplied NEW location-free FINAL.52 highway diagnosis on DCM尾西店→飛島コンテナ vicinity: highway ON but 0.0km, IC query attempted; usual Overpass HTTP 406, backup HTTP 429, 0 junctions/pairs/via candidates. Strongly consistent with public Overpass 2026 policy against generic User-Agent and overload. HTTP codes are proven; no real route/IC guarantee.

FINAL.53 PR #223: send identifying `VENDRIVE2/1.0 (+https://tenta0604.github.io/VENDRIVE2/)` User-Agent on server-side Overpass requests; stop backup and pause queries for explicit 406 access refusal (10min warm-instance cooldown) and 429 throttling (at least 30s warm-instance cooldown). Keep bounded independent backup for temporary failures and success-only 15min IC cache, plus coalesce identical in-flight queries per warm instance. Privacy-safe copied diagnostic now names access block or rate-limit reason. These cool downs do NOT constitute a distributed Vercel rate limiter. No HGV restrictions, ORS 30/min warm quota, two extra IC probes, ferry/detour/time bounds, engine/DB/schema 4, AN15 pause or billing change.

Exact safety tag `backup-pre-FINAL53-OVERPASS-CLIENT-COMPLIANCE-20261011` annotated -> old main `82e5c83a6a2774e747a64a54b6959da0c537cd0c` (issue #222). Product code/test head `d6f288e295b680e0e5d06949268aa113b3d32026`: Truck/Node/API/real Edge workflow `38107598478` PASS, Browser workflow `38107598454` PASS, mocked UA/406/429/in-flight tests PASS. PR #223 is not merged/publicly live at this checkpoint. Next final doc-aligned PR CI, merge, main Pages and Vercel exact SHA READY, both public FINAL.53 versions. THEN HUMAN_REQUIRED safe owner NEW FINAL.53 copied diagnosis; old FINAL.52 report already received. Do not claim real motorway/IC success from tests.

## 2026-10-11 FINAL.53 main/production closeout — HUMAN_REQUIRED field evidence

Earlier PR #223 release-pending checkpoint is superseded. The product merge is `c3589d30ff2c6ae5dcd33cd65778ecc5f5348bdd`. Final product PR Truck Node/API/real Edge action `38107720855` PASS; final PR Browser `38107720853` PASS; main Browser `38107793467` PASS, GitHub Pages `38107792826` PASS, Vercel production `dpl_GuK54BrgqsYCqHUP8gAgfhdW9WtJ` READY exact merged main. Public frontend and backend version.json BOTH reported `2026.10.11-FINAL.53` on 2026-10-11. Annotated safety tag remains immutable. Core 2t HGV, quotas, ferry and detour/time restrictions, DB/schema/engine, paused AN15 retained.

NEXT HUMAN_REQUIRED: owner, while safely parked or passenger, recomputes DCM尾西店 to 飛島コンテナ vicinity with highway ON and copies **NEW FINAL.53 高速診断**. Compare `IC取得状態/先/試行数/初回失敗/最終失敗/取得件数`, pairs, via-HGV acceptance and final motorway distance. FINAL.52 old real HTTP406-primary / HTTP429-backup report was already received and root cause addressed. No repeated old data request. The release/test proves respectful access handling, not that public Overpass will accept this host or that a safe motorway IC route actually exists. Do not start speculative new code without evidence.

## 2026-10-11 NEW FINAL.53 field evidence — primary timeout / backup HTTP500; no code changes

The owner has already supplied a NEW FINAL.53 highway-ON diagnosis on DCM尾西店→飛島コンテナ vicinity: `active-highway-unavailable`, motorway `0.0km`, HGV baseline candidate 1/no retry, active IC search, primary `timeout`, secondary `http-500`, 2 lookup attempts, 0 junctions/pairs/via probes, target motorway 35.6km. The precise failure occurs before any IC candidate verification; it is NOT proof that a safe HGV expressway route is physically unavailable. Prior 406/429 field report is a separate earlier FINAL.52 result.

Repeated reliance on live public Overpass in the critical path is the recurring product weakness after FINAL.50-53. Proposal **Issue #225** describes a new OFFLINE versioned static IC catalog using genuine Geofabrik Chubu OSM data with both on-ramp and exit direction/legality checks, ODbL/attribution, source timestamp and auditable update path. Keep runtime ORS `driving-hgv` 2t restrictions and existing max-two probes, ORS free guard, ferry/detour/time limits, AN15 pause. **This is an architecture proposal, NOT authorized or implemented.** No production files or public version changed. Do not ask the user to resend this FINAL.53 report or retest unchanged code; next boundary is explicit owner decision on Issue #225.

## 2026-10-11 FINAL.54 offline Chubu entry/exit catalog — PR #233 release pending

Owner approved Issue #225 after FINAL.53 real primary Overpass timeout / backup HTTP500 and 0 ICs. Immutable annotated tag backup-pre-FINAL54-STATIC-CHUBU-IC-CATALOG-20261011 points to exact pre-edit main bba42c482ebbdb8378ac49c7701900cc6d159eb1 (Issue #227). Guarded reproducible Geofabrik Chubu 2026-10-09 OSM PBF SHA256 3c654074f641466a5ee7be802be3e270f7521682fad67b29835a94b06442e150 extracted with GitHub Actions 38137403761: real motorway/motorway_link directionally confirmed 299 on-ramp/298 off-ramp nodes within geographic [34.83,136.42,35.56,137.28], small 51,887B static ESM bundle and metadata with date and ODbL credit; tested entry/exit not interchangeable, hgv denied ways excluded.

Product PR #233 code/test head f035c0c104b1ba7fcec25de646d339a26780a04e: Node/HGV API/real Edge 38137741378 PASS and Browser 38137741373 PASS. Covered trips read local catalog with **0** route-time public Overpass calls, out-of-coverage legacy compliant fallback; role-specific pair selection; no stale/invalid fake IC, and existing ORS driving-hgv with registered height/width/length/weight validates route safety and ferry/detour/time/30permin+2 via-probe constraints. Synthetic fixtures do not prove real DCM尾西店→飛島コンテナ motorway selection. No engine/DB/schema, paid service or AN15 changes.

**Release pending** after canonical docs snapshot: exact final PR checks -> merge -> main Browser + Pages -> Vercel production exact merge READY -> fresh both public FINAL.54 version checks. Only AFTER release request NEW location-free FINAL.54 owner highway diagnosis, NOT old FINAL.53. Pinned source expires after 120 days without manual refresh; honor Geofabrik OSM ODbL and action bandwidth/minutes quota.

## 2026-10-11 FINAL.54 fully released — owner REAL highway route evidence pending

Preceding FINAL.54 PR-pending description is superseded. PR #233 product merged `6bd92036f9cc8439a1d7c359173dde17481387b8`, final PR Node/HGV API/real Edge `38137934135` PASS, PR Browser `38137934150` PASS, main Browser `38138035028` PASS, Pages `38138034770` PASS, Vercel production `dpl_EHKs8HDyjsuogURvphmFuNMj7S4h` READY exact merged product SHA. Both public frontend and backend version.json fetched live as `2026.10.11-FINAL.54`. Prior main safety tag remains immutable, pinned offline Geofabrik Chubu source PBF SHA256 3c654074f641466a5ee7be802be3e270f7521682fad67b29835a94b06442e150, dated 2026-10-09, catalog 299 entries/298 exits, 51,887B.

**HUMAN_REQUIRED next:** owner safely parked/passenger repeats DCM尾西店→飛島コンテナ vicinity highway ON and pastes NEW `VENDRIVE 高速診断 2026.10.11-FINAL.54`. Check IC provider is local saved OSM, attempts zero, pairs evaluated, HGV via selected or rejected, final motorway km. Old FINAL.53 Overpass timeout+HTTP500 copied text already received, never ask to repeat. Synthetic HGV result does not certify road usability. Respect original registered 2t HGV restrictions, free warm ORS limit, max two via probes, 14.5/20s, ferry/detour policy, DB/schema4, paused AN15. Manual ODbL snapshot refresh needed before 120 days; no speculation beyond owner evidence.

## 2026-10-11 owner NEW FINAL.54 motorway diagnosis — IC solved, final selection limits now block

The owner supplied privacy-safe `VENDRIVE 高速診断 2026.10.11-FINAL.54`: highway ON; selection `active-highway-unavailable`, selected motorway `0.0km`, initial HGV nonalternative route, comparisons 3; local-catalog / saved OSM source dated 2026-10-09, Overpass attempts 0, IC count 244, tested IC pairs 2, HGV via candidates accepted 2 (no rejects, motorway insufficient or timeouts), final eligible 0, motorway target35.6km. Source failure from FINAL.53 is RESOLVED. This report already exists; never ask owner to re-send.

Verified `api/route.mjs` final selection: `usage.priorityMeters>100`, duration <= baseline + min(480s,20% baseline), distance <= baseline + min(10000m,30% baseline). Accepted via HGV candidates must have motorway >=max(1500m,15% baseline), necessarily satisfying the priority gate. Therefore both were excluded by duration and/or distance limit. **Which one and the excess are unknown**; do not assert either specifically. Avoid relaxing safety/convenience policy or coercing highway choice. Proposal Issue #235: bounded privacy-safe counts and rounded overages to reveal time/distance/both without coordinates or secrets. FINAL.54 remains production, no code change authorized/performed. Next owner decision on instrumenting FINAL.55; after release a new versioned diagnostic, not the already supplied FINAL.54.

## 2026-10-12 JST FINAL.55 privacy-safe HGV IC rejection instrumentation — PR #238 code, CI pending

Owner explicitly instructed 進めて after real FINAL.54 owner diagnosis: local OSM 244 IC/0 external; 2 ORS HGV via candidates with meaningful motorway; 0 eligible for final choice. Current time allowance baseline + min(480s,20%); distance allowance baseline + min(10000m,30%), unchanged. FINAL.55 source PR #238 code commit e2ee0cf7512044354adb5357d421b16742b15293. Introduces aggregate rejected via HGV count `time-only`, `distance-only`, `both`, `eligible`, and max two anonymous candidate labels with positive overruns ceiled to whole minutes/km, plus rounded policy allowances. Nothing leaks route coordinates, ids, actual durations/distances, vehicle dimensions, API keys or addresses. Original route selection still EXACT same condition; no ORS/Overpass calls added. New mocked local-catalog tests for time/distance/both and client copied report privacy/old backend compatibility.

Pre-edit immutable annotated tag `backup-pre-FINAL55-IC-ELIGIBILITY-DIAGNOSTICS-20261011` -> `b63615489ff6df8bf3d3e3a9ce845a87d8aa1f47` (workflow `38156923713` PASS). **CI NOT YET OBSERVED** at this checkpoint. Require real PR Node/HGV API/real Edge & Browser PASS; then merge/main Browser+Pages/Vercel live FINAL.55 verification. No false claim real safe motorway route selected until NEW owner field result after release. Historical FINAL.54 report already received; no need to repeat. AN15 paused.

## 2026-10-12 JST FINAL.55 published and verified — new real highway report required

Previous PR-pending code checkpoint is superseded. FINAL.55 product PR #238 merged at `f16ee87e6b4dbd1dc0fd416162ef5cff5adef095`. Final PR Truck Node/API/real Edge run `38157458757` PASS, Browser `38157458791` PASS, postmerge main Browser `38157565052` PASS, GitHub Pages `38157558531` PASS. Vercel production `dpl_GTqKaCX8ozsSGhbztfWK4rnQpRNk` READY exact main. Fresh public Pages and Vercel version.json both `2026.10.11-FINAL.55`. Safely unchanged actual route logic: original eligible limit baseline+min(480s,20%) and +min(10000m,30%); actual registered 2t ORS driving-hgv with safe ferry/quotas/2 extra probes; AN15 paused, DB/schema4 unchanged, no new paid traffic.

The newly copied highway report displays: `IC採用上限` as time/distance extras, `IC候補の採用判定` time-only/distance-only/both/eligible counts, and `IC候補の超過量` for two anonymous candidates with whole-minute/km **upward rounded** positive excess. No location or vehicle, personal coordinates, IC ID/name or keys. The older FINAL.54 owner report already proved local OSM IC 244, HGV via candidates 2, final eligibility 0. Do NOT request FINAL.54 again. **HUMAN_REQUIRED** safely parked/passenger repeats DCM尾西店→飛島コンテナ vicinity highway ON and sends NEW `VENDRIVE 高速診断 2026.10.11-FINAL.55`. Only this can show which real policy threshold was exceeded and whether another bounded change is worth proposing. No unsupported highway-forcing/relaxed policy before evidence.

## 2026-10-12 JST FINAL.56 privacy-safe end-to-end route timeout telemetry — PR #241 pending release

User cannot run an immediate field test and reports frequent route timeouts. This opens ONLY a narrow diagnostics phase, not route changes. On exact main 78212913465a4fde241cec2b183002920620f7a0, immutable annotated safety tag `backup-pre-FINAL56-ROUTE-TIMEOUT-OBSERVABILITY-20261012-20261012` was created via closed successful owner Issue #240. PR #241 implements copyable client failure information (GPS/request/body/validation stage, bounded elapsed time, HTTP status if present) and sanitized backend response/log stage timing (HGV baseline and optional IC). No private values, coordinates, endpoints, vehicle sizes, API secrets or raw errors go into reports. Existing highway diagnosis on success now includes safe route-stage times. Existing ORS 30/min and optional via-IC two-call limit, ferry verification, registered 2t HGV, global route selection caps and 14.5s server/20s client limits remain intact; AN15 is paused. This is a diagnosis feature, not proof of root cause or a timeout fix.

**PENDING at this checkpoint:** PR Node/API/real Edge and browser final gates -> merge -> Pages/Vercel final production and public version checks -> canonical release closeout. Do NOT report FINAL.56 live yet. Previous owner FINAL.54 report is already analyzed; new field telemetry is only required after verified FINAL.56 publication, at a safe stop or as passenger.

## 2026-10-12 JST FINAL.56 release verification complete — wait for human field evidence

Previous FINAL.56 PR/CI-pending record is now historical. Narrow diagnostic-only PR #241 merged into main `c219ec657cc8fd98672682ad51ecc8f14f78658a`. Final PR Truck/Node/API/real Microsoft Edge gate `38213221433` PASS and Browser regression `38213221479` PASS. Production Vercel `dpl_FrMDiuEYrxM6MTrX2e7ynajkqvJU` READY exact product SHA, fresh independent public frontend and backend `version.json` both `2026.10.12-FINAL.56`. No additional service calls or new billed provider; existing 2t HGV, ferry, 30/min ORS warm limit, max two via-IC, 14.5s server/20s client, detour caps, DB/schema4 and paused AN15 retained. Client failure now exposes copyable sanitized stage timings and server successful/failure HGV timing. Server failure log contains only enum phase and rounded elapsed time, never coordinates/vehicle measurements/API keys. **This is instrumentation, NOT a confirmed timeout fix.** Next action is HUMAN_REQUIRED only when owner can safely retry. If timeout continues, take a NEW FINAL.56 privacy-safe failure report. Old FINAL.54 report was already analyzed and must not be re-requested.

## 2026-11-12 JST FINAL.57 — monthly display remains unchanged, four-week cadence (PR #244)

Owner explicitly confirmed actual “月1” machines operate every four weeks, NOT every calendar month or 30 days. The visible and stored option is **exactly** `1ヶ月に1回`; internal `index.html` `CYCLES['1ヶ月に1回']` changes **30 → 28** days. Shared `isScheduleDueOnDate` and `nextVisitDate` automatically update Today, next-workday Tomorrow, machine detail next visit and temporary monthly overrides; other cycle values, weekday filtering, manual force/skip, visit history, saved records and schema are untouched. No migration. APP_VERSION `2026.11.12-FINAL.57`; the `truck-routing.js` query and assetVersion are synchronized as required by real Edge gate; truck route behavior unchanged. New `tests/four-week-cycle-gate.html` proves 28-day due vs 27-day not due, next visit, Tomorrow, temp cycle, manual override, persisted UI labels. Immutable pre-edit safety tag via Issue #243 at main `fb4e0a0d939f6e572148b6b4f492398274a1f401`. PR #244 Browser `43164050934` PASS and Truck/Node/API/real Edge `43164050974` PASS. **Merge, Vercel/Pages and public-version verification pending at this checkpoint**. Preserve existing FINAL.56 route timeout diagnostics and AN15 pause; DO NOT claim product release until verified.

## 2026-11-12 FINAL.57 four-week monthly release confirmed

The preceding PR-pending section is historical. Owner requested that displayed and stored `1ヶ月に1回` remain verbatim while actual visit interval becomes **28 days (4 weeks)** instead of the former 30 days. PR #244 merged `ef048757437ede27300740f38fcccba5c5d0bd0b`. Final Browser run `43164397997` PASS (new four-week UI/Today/Tomorrow/temporary/manual/last-date regression), Truck Node/API/real Edge `43164397939` PASS. Vercel `dpl_BGnmBAVcwoVQUvVWfQLJkeaeDDWw` READY exact product merge, fresh public GitHub Pages and Vercel `/version.json` both `2026.11.12-FINAL.57`. Existing machine records and last visits were NOT migrated; all machines already set to `1ヶ月に1回` automatically use the new 28-day interval, respecting saved weekdays, manual plans and existing first-visit behavior. UI/backup/read bridge keep the old label. Routing asset version/cache-buster aligned with app; no routing logic, analytics, ORS traffic, DB or schema changes. AN15 remains paused. This small maintenance scope is COMPLETE; no owner action required. Separate FINAL.56 timeout issue is not silently resolved.

## 2026-11-12 JST FINAL.58 — independent nonrecurring delivery workflow published & verified

Owner approved building a **納品** feature separate from the existing 自販機 registration, after clarifying that delivery is on-demand only and not periodic, that requests can have different products and case/bottle/box quantities, and that product-specific 売値 is a **free-text note** such as `150円／本` rather than a calculable case price. Do NOT add totals, subtotals, invoices, recurring schedules or automatic financial amounts. Users register a delivery site once (name, unique management number, address/memo, optional map pin) and create dated requests only when contacted. Each request stores editable items with name, quantity, unit and free-form sell-price note, plus note and pending status; it surfaces in Today if due/overdue, Tomorrow for next workday, and on map via distinct 📦 pins. Pin selection uses the existing MAP center/crosshair confirmation. Delivery destinations reuse **existing restricted registered 2t HGV** engine; arrival never fires vending-machine work. Finish-day warns about still-pending delivery. Completion freezes record and prices in separately stored full history; on future requests, `前回の納品をコピー` explicitly copies the **last completed** products/quantities/prices into a new editable request; does not silently preload or mutate historical records. Site deletion blocked if any historical/open requests. Existing local storage `vendrive2_v7_data` and its backup/IndexedDB snapshot now contain `deliverySites`/`deliveryRequests`; old files without those arrays read with empty arrays, no destructive migration, no cross-device sync promise.

**Product evidence:** immutable annotated pre-edit safety tag created via Issue #246 at main `9743369b35cc5dd11869cd5333315bb2f411bf66`. PR [#247](https://github.com/tenta0604/VENDRIVE2/pull/247) merged `fb7672f3647fef7d625856cb488a9b2b88d6f954`, exact-head full Browser regression + new delivery E2E `43182652023` PASS, Truck/Node/API/real Edge incl. delivery center-pin, marker and 2t route `43182651954` PASS. Vercel `dpl_FKphC7fGkZb3GysfPj6iiLMRCtBo` production READY matching product merge; both public GitHub Pages and Vercel version endpoints `2026.11.12-FINAL.58`, public `delivery.js` reachable. DB/schema4, engine AN14B3B5, 30/min ORS and 2-extra IC caps, HGV/ferry/detour policies, previously locked `1ヶ月に1回` = 28-day cadence unchanged. AN15 paused. FINAL.56 route-timeout root cause still unknown and unrelated. **This release is COMPLETE.** User need not re-register machines or manually import a migration. New actual-device UX feedback can be a later scope.

## 2026-11-13 JST FINAL.59 — Today counts include delivery requests (production verified)

Owner instruction: 「納品分も本日の件数に含めて」. Keep FINAL.58 separate delivery registry untouched. VENDRIVE Today top hero now uses **件**, not **台**, and counts (a) existing Today eligible vending-machine visits one per machine, (b) each pending delivery request scheduled today or earlier, and (c) each delivery completed **today** by local `completedAt` date. Every request is one count regardless of product variety, quantity or cases. Delivery completion today changes pending -> done with unchanged total and persists in Today delivery section visibly as completed; delivery requests pending after today and requests completed on earlier days do not count in Today. KPIs renamed 未完了 / 完了 and drilldown both include deliveries; オーダー KPI stays vending-specific. All shared Today calculations and delivery Today section use the same `todayDeliveryProgress` helper to avoid mismatches. No DB migration, account sync, visit-history edits or changes to the 28-day 1ヶ月に1回 rule. All HGV registered-truck safety, ORS quotas, AN15 pause and price-as-memo behavior unchanged.

**Verified:** pre-edit immutable safety tag via Issue #249 at `2622104e34260197213fcd7d32abbc6f78a156b6`. Product PR [#250](https://github.com/tenta0604/VENDRIVE2/pull/250) merged `503fbb373e3738999308bae4fab9596987302785`. Browser regression `43345443648` PASS including new pending/completed/future/overdue/KPI/reload assertions; Node/API/real Edge `43345443656` PASS. Vercel `dpl_6ueBSBQ8rD3oHg2ygfW6WSgUDSRc` production READY exact merged SHA; GitHub Pages and Vercel public `/version.json` both `2026.11.13-FINAL.59`. **Scope COMPLETE**, no further action necessary.

## 2026-11-13 JST FINAL.60 — owner supersedes in-app HGV routing with external navigation only

Explicit owner request: 「経路の機能消そう！外部ナビだけでいいや！」. **This supersedes the earlier in-app HGV routing design/promotion**, not the existing map and visit management. UI route planner and all associated active controls are removed: `truck-routing.js` is no longer loaded by `index.html`; client never calls `/api/route`; no in-app colored route line, recalculation, highway preference, internal HGV vehicle editor, route diagnostics, or turn-by-turn cue. Maps, GPS, location follow, map pins, delivery/map center-crosshair picker, machine modal, office list, time schedule, backup, and delivery records remain. From machine details, office list/pin and delivery site details, **外部ナビ** opens Google Maps to the registered location (coords preferred; address if no coordinates). The MAP shows a warning that third-party navigation **does not inherit 2t dimensions, weight or road-restriction preferences**, so local road signs remain authoritative. Preserve legacy routeVehicle user data in local backups without destructive migration. The archived standalone `truck-routing.js` file and backend `/api/route` handler remain in repository/server for data-safe retirement; they are no longer linked/invoked from VENDRIVE UI and do not generate route requests. Do not claim the server endpoint was deleted or external navigation is truck-compliant.

**Verified:** immutable safety tag Issue #253 at `009447270741ba3596ca4831722df4ae56038841`; PR [#254](https://github.com/tenta0604/VENDRIVE2/pull/254) merged `ac23b7a6d9e09ce6aa312735716577d2aee49fae`. Browser regression `43357633388` PASS and new external-navigation/MAP real Edge `43357633483` PASS at 320/390px testing direct Google Maps URLs, preserved pins, no route script/no `/api/route`, and no page errors. Vercel production `dpl_CJAfXg4gmLdr682cqrobY1vvhzra` READY exact product merge. GitHub Pages and Vercel public versions both `2026.11.13-FINAL.60`. Existing FINAL.59 Today combined counts, FINAL.58 independent delivery, FINAL.57 monthly `1ヶ月に1回` => 28 days, engine metadata AN14B3B5, DB/schema4 and AN15 pause unchanged. **COMPLETE**. Prior FINAL.56 in-app route timeout investigation archived; no longer pursue without new owner request.

## 2026-11-13 JST FINAL.61 — one-tap external navigation from Today cards (live verified)

Owner request: 「本日の一覧カードから素早く外部ナビに飛ぶ方法も追加しといて。」 Scope: in the **本日** tab, each vending-machine card now includes a visible **外部ナビ** button next to its visit-status badge, while the normal card surface still opens machine details and the left/right swipe actions still complete/skip the visit. The nav button stops event bubbling and is excluded from pointerdown swipe tracking; an existing task on the card remains in the content column. Each Today delivery request card (pending or completed today) similarly includes an **外部ナビ** button while existing 編集/完了 and status remain, with no added buttons to unrelated delivery management, Tomorrow, or history cards. These shortcuts launch the existing Google Maps external destination flow (saved pin coordinates preferred, stored address fallback); if neither is saved, show toast and remain on VENDRIVE. Clicking a nav shortcut never changes visited, delivered, orders or Today totals.

**Safety:** Today now includes a small note that external navigation does **not** inherit 2t truck vehicle height/width/weight restrictions. Internal HGV planner remains retired from FINAL.60 (no loaded routing script, route API or vehicle UI). All machine/delivery local data, backup schema, 1ヶ月に1回=28-day schedule, analytics DB/schema4, engine AN14B3B5, FINAL.59 work counter and AN15 pause unchanged.

**Evidence:** immutable pre-edit annotated tag Issue #257 at `45b2ca3a7d73cb8a5e123c39a61a6cb50b0735c6`. [PR #258](https://github.com/tenta0604/VENDRIVE2/pull/258) merged `96c3d89d967011e616926877223fad8cccced09a`. Final exact-head Browser regression `43360425724` PASS; Real Microsoft Edge external/MAP test `43360425745` PASS (320/390px, direct Today machine+delivery Google Maps handoff, no accidental details/swipe/completion, no internal routing traffic, legacy map and delivery). Vercel production `dpl_EZRQkdenMuZWQUGwVkeYegm4b5w6` READY matching product merge; public GitHub Pages and Vercel `/version.json` `2026.11.13-FINAL.61`. COMPLETE.

## 2026-11-13 JST FINAL.62 — retire 臨時訪問周期 and 臨時期間設定 without user data deletion

Owner requested 「あと臨時周期も消せる？」. The old seasonal **臨時期間設定** section in machines, per-machine and new-machine **臨時訪問周期を追加** button/list, all temporary period/cycle editor modals, bind callbacks and automatic scheduling overrides are removed. **Only the existing regular machine cycle and weekdays are authoritative** in Today, Tomorrow, next visit date, weekday map, schedule badge. Keep `1ヶ月に1回` UI/stored label internally **28 days**; no changes to 2/3-day legacy records or 週N回. **Manual one-time 臨時訪問** button/forced today scheduling and **separate 24-hour オーダー** are unrelated and remain available. Delivery and external-only navigation remain.

**Legacy data safety:** `state.temporaryVisitPeriods` and each `machine.temporaryVisitCycles` remain stored and exported/restored as archival metadata, with no active schedule effect. Saving a machine updates ONLY regular cycle and other edited fields; never clears archived override arrays. App does not auto-convert old seasonal schedules into a regular schedule or purge saved entries; owner would need to authorize explicit purge separately. Ignore stale auto-generated Tomorrow plans for weekday MAP, preserve manually committed plans. No migration or DB/schema change, no internal routing reactivation, no user data deletion.

Pre-edit immutable annotated safety tag Issue #260 at `48aef7e5fde3dba4cbc2737c157c9c051449596e`. Product [PR #261](https://github.com/tenta0604/VENDRIVE2/pull/261) merged `1b46fc5fa3fff6be13bee19449269971a9a7fe7a`; exact-head Browser regression incl four-week/archive contradiction + machine normal-save `43366680462` PASS; real Edge incl daily normal vs inactive archived monthly, external nav and delivery `43366680516` PASS. Vercel production READY `dpl_5zGCtPp5XWF4LGXHygwKoH9PxUpn` exact product merge; both public GitHub Pages and backend `/version.json` `2026.11.13-FINAL.62`. FINAL.62 COMPLETE, AN15 paused, engine AN14B3B5 and DB/schema4 unchanged.

## 2026-11-13 JST FINAL.63 — deliveries unified inside Today list; left swipe completes

Owner request: 「納品のやつ本日タブに別枠みたいな感じで表示されてるけど他のと同じでいいよ。スワイプで完了できるようきしたらいいし。」 Previously FINAL.58 delivery.js injected its own **本日の納品** section; this is removed. Pending due/overdue delivery requests and deliveries completed on current date now appear as ordinary `.swipeRow > .swipeCard` elements IN THE SAME `#todayList` as vending stops, with visually matched `todayCardActions`, 📦 label, management code, scheduled date, item names/quantities/sale-price notes and **外部ナビ**. Tap anywhere on delivery card body to open delivery-site detail (not a vending-machine detail). Swipe **LEFT** on pending delivery to immediately finish and store historical snapshot; no extra confirmation in this gesture path, comparable to machine quick swipe. Swipe **RIGHT** on delivery does **NOT** skip, cancel or delete. Vending cards retain their left-complete and right-skip semantics with any task-confirmation flow. Completed Today deliveries remain greyed/completed in the same list and count once toward Today totals; completed earlier dates do not appear. Pending future deliveries remain outside Today and in regular delivery management/Tomorrow preview. Existing delivery management tab preserves 編集, explicit confirmation 完了, last-completed copy, permanent independent price-note history. No user data migration, deletions or backend update.

**Technical:** Main `renderToday()` refreshes `window.VENDRIVE2Delivery.renderToday()` when available; delivery module initialises it on first load and draws pending+completed Today request wrappers after vending rows. The existing `makeSwipeComplete` pointer gesture supports an optional delivery-complete callback and no right-skip for deliveries; direct completion runs synchronously after swipe threshold so callback is reliable without an extra timer. Today shortcuts exclude pointerdown so external navigation never completes a request. App/manifest aligned at `2026.11.13-FINAL.63` to avoid spurious version-check automatic reloads during use/tests. The original VENDRIVE HGV route remains retired; external Maps does not apply vehicle size restrictions. FINAL.62 temporary seasonal overrides retired with legacy archive kept, FINAL.57 monthly 28-day rule, schema4/AN14B3B5 and AN15 pause preserved.

**Evidence:** pre-edit immutable annotated safety tag Issue #263 at `3c72ef62c20a8d50252cd3ef3fe84566babca937`. Product [PR #264](https://github.com/tenta0604/VENDRIVE2/pull/264) merged `8ea2ce01165001357a136d18cd2d66d43c3621b7`. Exact-head full Browser regression `43371125976` PASS including delivery lifecycle, combined list, left/right swipe, totals, previous copy, reload and legacy suites. Real Microsoft Edge external/MAP+swipe `43371126154` PASS. Vercel production READY `dpl_5VeTfEMQPjhJysJF1Ws6KYSonnUK` exact product merge; both public GitHub Pages and Vercel `/version.json` `2026.11.13-FINAL.63`. COMPLETE.

## 2026-11-13 — FINAL.64 pending delivery ordering maintenance (owner report; production VERIFIED)

Owner reported that despite completing all vending machines in the 本日 tab, unfinished delivery cards remained at the very bottom. Cause: FINAL.63 unified Today renderer sorted machine cards but `delivery.js` blindly appended delivery cards after *all* vending rows. **Resolved:** insert pending due/overdue deliveries before the first completed vending row inside the same `#todayList`. If no completed vending row exists, retain the existing delivery append behavior; completed deliveries remain with done work. Preserve nearest/unvisited machine ordering, no separate delivery section, delivery left-swipe completes immediately and right-swipe does nothing, machine left-complete/right-skip, external navigation, totals, date scoping, sale price notes and immutable history. The new browser regression completes the last vending machine with a pending delivery, asserts delivery becomes first, remains first after a second render, then left-swipes delivery and checks all Done counts.

Immutable annotated safety tag `backup-pre-FINAL64-TODAY-DELIVERY-ORDER-20261113-20261113` points to pre-edit main `3e265a072b96778a00f637519f9a747d4ce314ac` (Issue #266 PASS). Product [PR #267](https://github.com/tenta0604/VENDRIVE2/pull/267) merged `a69ca95b1e57039893f518d7f5a8258ce496f1ac`. Exact-head Browser regression `43382359592` PASS, real Edge/MAP/external navigation `43382359623` PASS. Vercel production READY deployment `dpl_CPRe69uh6JfWUwvYbc1X2oBmDiQt` matches product merge. Public GitHub Pages and Vercel `/version.json` both `2026.11.13-FINAL.64` verified. No data or DB/schema migration; engine AN14B3B5, 1ヶ月に1回=28d, retired internal route, archived seasonal override and AN15 pause unchanged. COMPLETE.

## 2026-11-13 — FINAL.65 weather fetch resilience (owner issue; production VERIFIED)

Owner reported 「天気の取得が遅いし、取得できてません」 on current VENDRIVE. Root causes found in client code: `fetchWeatherBundle()` made two Open-Meteo calls (JMA and generic Best Match) and waited for BOTH through `Promise.allSettled`; neither call had a timeout. A single hung request could delay otherwise valid weather forever. Failed results were cached for 30 minutes, Today/Tomorrow could make duplicate requests and stale in-flight keys could retain the loading state. Public Open-Meteo generic and JMA fixture responses were individually HTTP 200 on 2026-11-13; the exact failing user-device network event was not observed, so do not claim an API-wide outage.

**Resolution:** one generic Open-Meteo Best Match query for current temperature, daily high/low/condition and precipitation probability; bounded 7s network request timeout via AbortController + Promise guard; shared per-geopoint in-flight network promise between Today/Tomorrow; 30min successful cache and 15s negative-cache cooldown; explicit ↻ 再取得 button on network/HTTP failure. No location fallback is invented: if machine/office pins and geolocation are absent, display 天気地点なし. Preserve the original visit/office/current-point priority, card layout and Japanese weather labels. No data migrations or changes to scheduling, route, machine, delivery or analytics behavior.

Safety: immutable annotated pre-edit tag `backup-pre-FINAL65-WEATHER-RESILIENCE-20261113-20261113` at `b55b6edec7ab95932f7324c09b5203534e18452a` (Issue #269 PASS). Product [PR #270](https://github.com/tenta0604/VENDRIVE2/pull/270) merged `301227afbe7444fa1cfa1dbdc4f3e5febb87784e`. Exact-head Browser regression `43387290975` PASS, including the new one-call/cache/HTTP503 retry/7s timeout & recovery/no-point tests; real Microsoft Edge `43387290909` PASS for external navigation, MAP and legacy behaviors. Vercel production `dpl_2b7FyuCS7QK4iJSLQcNNCyG1LVKh` READY at exact product commit. Public GitHub Pages and Vercel `/version.json` both `2026.11.13-FINAL.65`. Engine AN14B3B5, DB/schema4, FINAL.64 pending deliveries, monthly 28d, retired in-app routing and AN15 pause unchanged. COMPLETE.

## 2026-11-15 — FINAL.66 redundant explanatory UI copy cleanup + compact navigation warning (production VERIFIED)

Owner approved removing explanation-like static copy visible in five screenshots (Today, Task, Map, Order, Delivery) and specifically asked to iconize the long external-navigation note. Removed the Task subtitle and hero help paragraph, Map subtitle, Order long notice, Delivery subtitle and detailed nonrecurring-delivery notice. **Do not remove operational instructions, page controls, OpenStreetMap attribution or actual vehicle-safety information.** Two prominent truck navigation paragraphs in Today and Map replaced with identical compact **⚠️ 車両制限非対応** native `<details>` controls, collapsed by default and expandable on tap/keyboard. Full constraint text remains: 2t truck height/width/weight restrictions are not carried into external Google Maps navigation; driver must check road signs. No app state writes, no schema/route/schedule/weather/analytics change; FINAL.65 weather and FINAL.64 delivery priority preserved. App version `2026.11.15-FINAL.66`, engine AN14B3B5 and DB/schema4 unchanged, AN15 intentionally paused.

Pre-edit immutable annotated tag `backup-pre-FINAL66-UI-COPY-CLEANUP-20261115-20261115` at `e3660fcc7f71871eb00c176773824e10ba13f281` verified (Issue #272 PASS). Product [PR #273](https://github.com/tenta0604/VENDRIVE2/pull/273) merged `cd8424fb52fe7625213c1289e2be9386d2271094`. Exact-head Browser regression `43668389796` PASS (existing 7 browser suites, weather suite, new 320/390/430px copy/disclosure/control tests). Exact-head real Microsoft Edge `43668389777` PASS (external navigation, map, delivery, vehicle-warning expansion). CI runner change in same PR pins both browser test jobs to `ubuntu-24.04` because `ubuntu-latest` moved to Ubuntu26.04 unsupported by Playwright1.55; original install failure was harness-only, corrected without product logic change. Vercel `dpl_Aauy9VYjuvqXj4dyFTzRkdnkftmc` READY matching exact product merge; both public Pages and Vercel `/version.json` `2026.11.15-FINAL.66` confirmed. COMPLETE. Await owner feedback before further style changes.

## 2026-11-15 — FINAL.67 visual-system consistency first pass (production VERIFIED)

After approving the removal of extraneous text in FINAL.66, owner said 「次の段階に行こう」. Per the agreed design sequence, this is a **global visual consistency first pass** only, NOT a wholesale redesign or another functionality phase. Preserve the established black/white/purple palette, six tabs, Today machine/delivery order, swipe controls, truck safety disclosure, OSM credit, and all persisted user data. The late isolated `#final67-visual-foundation` stylesheet normalizes common card corner 15px, button/field/search corner 11px, section rhythm 18px, white search/form background and subtle border consistency, page heading/action alignment and accessible focus styles. It fixes the previously undefined `--accent` used by Map search button by resolving to existing dark ink color so the white text is legible. No new dependency, React rewrite, copy reversal or data schema change. App/manifest `2026.11.15-FINAL.67`; engine AN14B3B5, DB/schema4, retired in-app routing and paused AN15 unchanged.

Immutable pre-edit annotated safety tag `backup-pre-FINAL67-VISUAL-CONSISTENCY-20261115-20261115` at `946442a29a947ca26a56ca6198541f41f05b6d43` (Issue #275 PASS). Product [PR #276](https://github.com/tenta0604/VENDRIVE2/pull/276) merged `f56147c69ae47fda4329b093db87b51669039882`. Exact-head browser regression `43671569040` PASS including new 320/390/430px design-token, six-tab, form contrast/focus/overflow assertions plus legacy/weather/FINAL.66 copy suites; real Edge `43671569114` PASS for navigation, MAP, delivery and regressions. The first exact-head suite failed solely due to the older UI-copy test hardcoding FINAL.66; its version assertion was corrected to match the live `version.json` dynamically, and both required checks passed on the new exact head. Vercel `dpl_64pwH4Vtx5wmwq6ZX1Te1192a8Yq` READY matching the exact product merge. Public GitHub Pages and Vercel `/version.json` both `2026.11.15-FINAL.67` verified. COMPLETE; await owner visual evaluation. Next proposed incremental phase, only with authorization: 本日タブ card-level readability.

## 2026-11-15 — FINAL.68 recurring weather loading/failure hardening (production VERIFIED)

Owner reported weather repeatedly slow or unavailable after FINAL.65 / FINAL.67. Investigation confirms three reproducible client issues, not an upstream outage assertion: (1) when current GPS is the only weather point, `weatherPointCacheKey()` rounded to 0.001 degrees; normal GPS jitter could change active weather point while a fetch was pending, resetting the visible loading state and issuing new requests; (2) last successful weather existed only in volatile memory and vanished on reload, so transient errors erased useful forecast; (3) an invalid HTTP200 payload thrown inside the success callback of `.then(success,error)` was not caught by its second argument, creating an unhandled rejection and timeout wait. Open-Meteo same-shape fixture request returned HTTP200 on 2026-11-15; the exact user-device network event remains unobserved. No claim of provider outage.

**Implemented:** stabilize weather-only current-GPS anchor until >=2km actual movement, leaving live map GPS unchanged. Persist at most 6 same-day, <=6h last-good forecasts keyed by previously saved route/office points in namespaced localStorage; current device GPS coordinates are not persisted. Existing 30m fresh cache remains; show previous weather immediately with clear acquisition time while a new fetch runs after 30m. If refresh fails, retain prior successful data visibly with failure reason and manual retry; negative cooldown 15s and bounded fetch timeout 7s remain. Catch all Promise and validation failures immediately, including malformed 200 responses. Distinguish no-pin/no-GPS vs request failure and render full status text even in narrow weather card. No weather provider change, third-party services, schema migration, app-data deletion, navigation or algorithm changes.

Safety: immutable annotated tag `backup-pre-FINAL68-WEATHER-RECURRENCE-20261115-20261115` at pre-edit `314891134ebbe43f8a56c1942d6b218670fbbc26` verified (Issue #278). Product [PR #279](https://github.com/tenta0604/VENDRIVE2/pull/279) merged `8a2592fc9f5add97cdcef80af17f92c14ce75111`. Exact-head browser `43673461895` PASS including 7 legacy suites, GPS jitter, last-good reload+503+recovery, incomplete-200 prompt rejection, timeout/retry, UI copy and visual gates. Real Edge external-navigation/MAP `43673461974` PASS. Vercel `dpl_o9bujc1dikt7NYTjCNoxePqHGrpe` READY at product merge; public GitHub Pages and Vercel version `2026.11.15-FINAL.68` verified. Engine AN14B3B5, DB/schema4, FINAL.67 visual consistency, FINAL.66 copy/safety, FINAL.64 delivery, monthly28d, retired in-app HGV and paused AN15 unchanged. COMPLETE; follow-up only if the owner's device still fails.

## 2026-11-15 — FINAL.69 Today machine/delivery card readability polish (production VERIFIED)

Owner confirmed FINAL.68 weather works and authorized the next agreed UI step: **本日タブのカードの見やすさ向上**. This is one narrow visual phase only, not a functionality phase. Added isolated `#final69-today-card-readability` CSS in `index.html` for the Today list: two-row section heading preserves "左：完了 / 右：自販機のみスキップ" and day text, balanced card spacing and minimum 88px height, machine/delivery title at 13px with wrapping for long Japanese names, supporting metadata at 10px, stable badge/external-navigation action column and 40px navigation touch height, and completed cards opacity .74 (rather than .43) so names remain legible. **No markup, JS events, swipe-complete/right-skip behavior, machine/delivery sort, API or data format change.** All previously approved copy removal, compact 2t safety disclosure, weather reliability and other tabs retained. App/manifest `2026.11.15-FINAL.69`, engine AN14B3B5, DB/schema4 and AN15 pause unchanged.

Safety: pre-edit immutable annotated tag `backup-pre-FINAL69-TODAY-CARD-READABILITY-20261115-20261115` at `78bf5c267b944128df97587807719b429eba24cd` verified (Issue #281 PASS). Product [PR #282](https://github.com/tenta0604/VENDRIVE2/pull/282) merged `d3406dc1739d6b1c71d510ca25491d042f44c1aa`. Exact-head Browser regression `43676631223` PASS: new 320/390/430px long vending/delivery name, no overlap/overflow, 40px nav, pending delivery above done vending, completed-card legibility and no data mutation, plus weather/FINAL.66/67 and seven legacy suites. Real Microsoft Edge/MAP/external navigation `43676631227` PASS. Vercel production `dpl_qukCDyUqMmet8vSYj1qxkKFwSfYo` READY matching exact product merge. Public GitHub Pages and Vercel `/version.json` both `2026.11.15-FINAL.69` verified. No migration. COMPLETE; await owner observation before any next visual phase.

## 2026-11-16 — FINAL.70 completed Today card fade stronger (production VERIFIED)

Owner explicitly rejected FINAL.69 completed-card lightness: 「完了済みはもっと薄くないと区別がつきにくい」. Scope was restricted to contrasting **completed versus unfinished** within Today (both vending and delivery). Change `#todayList .swipeCard.done { opacity: .74 }` → `opacity: .48`; pending cards remain fully opaque at 1.0. All FINAL.69 title/metadata/card sizing, 40px nav, layout and swipe instructions preserved. No content/data/navigation/weather/delivery order/schedule change, and no schema, engine or AN15 phase change. App/manifest `2026.11.16-FINAL.70`.

Pre-edit immutable annotated tag `backup-pre-FINAL70-DONE-CARD-FADE-20261116-20261116` points to `904ba88fe0c12fa2f6592d0c99490f95ac049e71` (Issue #284 PASS). Product [PR #285](https://github.com/tenta0604/VENDRIVE2/pull/285) merged `d6b6e4a453f30091321fa7892919d50d6e2b4b8b`. Exact-head Browser regression `43811472168` PASS including 320/390/430px pending opacity1 vs done opacity.48 checks, existing all-tab/weather/visual/delivery gates. Real Microsoft Edge/external MAP/navigation `43811472156` PASS. Vercel `dpl_AwQNd5amMSZzwMCmo64pj9YeNac5` READY at exact product merge; GitHub Pages and Vercel public `/version.json` both `2026.11.16-FINAL.70` confirmed. No data migration; done fade is intentional owner feedback correction to FINAL.69, not a new design direction. Await device visual review before another phase.

## 2026-11-16 — FINAL.71 tactile microinteraction / swipe threshold feedback polish (production VERIFIED)

Owner said 「じゃあ次の段階に行こう」 after FINAL.70 state contrast was finalized. Followed previously agreed sequential UI design work: **操作時の反応の磨き込み**, not new features or other-tab redesign. Added isolated CSS `#final71-interaction-feedback`: subtle 150ms pressed feedback for navigation tabs, Today nav, end-of-day button and Today KPIs; 230ms progress bar width easing. Added only temporary `readyComplete`/`readySkip` classes to existing `makeSwipeComplete()` **at the unchanged existing +/-70px release thresholds** so left completion displays a green ✓ and machine right-skip a darker ↷; partial/withdrawn/canceled swipe clears the readiness cues. Delivery right swipe remains inert; 140ms original completion path, task confirmation, item ordering, navigation and all saved data unchanged. `prefers-reduced-motion:reduce` disables only cosmetic transitions/press transforms, not gesture recognition. **FINAL.70 done opacity remains .48; pending1.0.** Version `2026.11.16-FINAL.71`; no DB/schema, engine, AN15 or calendar migration.

Immutable annotated pre-edit safety tag `backup-pre-FINAL71-MICRO-INTERACTION-POLISH-20261116-20261116` verified at `a5f41cf873c825f4f654be014b9857afb26e2715` (Issue #287). Product [PR #288](https://github.com/tenta0604/VENDRIVE2/pull/288) merged `d8b9c9b1356c6dc1ce4cd00042e91dcfb15ccf34`. First browser/Edge run exposed a *test-only* mismatch due to browser CSS normalizing `translateX(0)` to `translateX(0px)`; revised test accepted either literal zero representation; no product fix necessary. Exact-head Browser suite `43822988325` PASS including 320/390/430px partial/threshold/backoff/cancel, delivery no-right-skip, reduced-motion, legacy/weather/visual. Real Edge navigation/MAP `43822988263` PASS. Production Vercel `dpl_AthSUp7UMxTPwgjhizcJ5Mx91B9C` READY at exact product SHA; public GitHub Pages + Vercel `/version.json` both `2026.11.16-FINAL.71` verified. COMPLETE. Await owner's real-device assessment; next optional phase is other-tabs visual polish only by owner request.

## 2026-11-16 — FINAL.72 five non-Today tabs visual finishing pass (production VERIFIED)

Owner accepted FINAL.71 swipe microinteraction and instructed 「いい感じだね！仕上げていこう！」. Authorized one focused next design phase **other-tabs visual consistency**, not new features. Scoped late isolated `#final72-other-tabs-visual-cohesion` stylesheet for Task, Map, Machines, Order and Delivery: shared 44px header rhythm, 38px action button targets, 13px/27px section headings, 44px white search rows, 38px MAP weekdays, 42px Machine filters, coherent white 15px list/history cards with 12px readable title, 58px minimum, balanced padding and long Japanese name wrapping. Page controls and app copy retain their original labels; no new prose or removed safety/OSM credits. **Explicitly excluded Today** (FINAL.70 done opacity .48, FINAL.71 +/-70px swipe readiness, reduced-motion) and MAP map geometry/overlays/fullscreen, all existing functions and user data. No engine/schema migration or AN15 promotion. App/manifest `2026.11.16-FINAL.72`.

Immutable pre-edit annotated tag `backup-pre-FINAL72-OTHER-TABS-VISUAL-COHESION-20261116-20261116` dereferenced to `1a2e7c52f40f81f21d17499628221a2e0b6b30da` (Issue #290 PASS). Product [PR #291](https://github.com/tenta0604/VENDRIVE2/pull/291) merged `5f970acdb528fec3fc9af571c2561de0d50725ce`. Exact-head Browser regression `43824736011` PASS including 320/390/430px updated five-tab visual checks and seeded real long-name Machine/Delivery cards; existing weather/copy/reduced-motion/swipe and legacy suites PASS. Real Microsoft Edge external-navigation/MAP `43824735932` PASS. Production Vercel `dpl_5DG7PxDCEXyKRmXfSjcvn5Sc1Lfw` READY at exact product merge; public GitHub Pages and Vercel `/version.json` both `2026.11.16-FINAL.72` verified. No persisted data changes. COMPLETE; await phone UX assessment before additional visual corrections.

## 2026-11-16 — VENDRIVE 1.0 official named release (v1.0.0) (production VERIFIED)

Owner accepted completed FINAL.72 design as satisfactory and requested formal version name: 「もうこれでいいよ！そしたらバージョン名をVENDRIVE1.0とかにしようか」. Approved scoped release naming only. Public product name: **VENDRIVE 1.0**; internal semantic application version: **1.0.0**. `index.html` browser title `VENDRIVE 1.0`, header brand `VENDRIVE` with `Ver. 1.0.0` from existing renderHeader(), `manifest.webmanifest` full name `VENDRIVE 1.0`, short name `VENDRIVE`, `version.json` 1.0.0. CRITICAL: PWA manifest `id`, `start_url`, `scope` unchanged `/VENDRIVE2/`; GitHub repo remains `tenta0604/VENDRIVE2`; existing localStorage/IndexedDB data keys, backup file contract, weather, navigation, gestures, delivery and all operational code unchanged. Do not change the PWA id to match marketing name or encourage deletion of installed iOS app. Historical release `2026.11.16-FINAL.72` remains frozen as final design milestone and is recorded here.

Immutable pre-edit annotated tag `backup-pre-VENDRIVE-1.0-RELEASE-NAMING-20261116-20261116` at exact `d0bbb806ef748a61be70c9e162c607612ec76a67` verified (Issue #293 PASS). Product [PR #294](https://github.com/tenta0604/VENDRIVE2/pull/294) merged `455c6cef18a28fc08a8b9e86cfb505b8afde1fb7`. Exact-head Browser regression `43826193603` PASS (320/390/430px new public title, PWA name + unchanged identity + version match, all legacy/weather/visual/swipe suites). Real Edge external-navigation/MAP `43826193424` PASS. Vercel `dpl_EHJz8J3YTiTK6wEGfhVWpgFn6yRJ` READY exact product SHA; public GitHub Pages + Vercel `/version.json` both `1.0.0` independently verified. Engine AN14B3B5 and DB/schema4 unchanged; existing AN15 pause preserved. COMPLETE; no new feature initiated. Future version suggestions: 1.0.1 for small fixes, 1.1.0 for features; confirm scope with owner.

## 2026-11-25 — VENDRIVE v1.1.0 calendar-month unvisited machines (production VERIFIED)

Owner requested 自販機 > 今月未訪問 plus next visit date. Calendar month based on valid existing last visit date (including manually registered visit date), not today's visited flag or rolling 28-day cycle. Dedicated subtab shows names, maker/code/address, count and upcoming date sorted ascending; dates beyond the current month are flagged, unknown dates shown as 未定. Existing Today skip/force/order and manual next-work plan, rest days and standard recurrence govern date estimates. Existing details, completion and undo refresh the list; no new data fields or migrations.

PWA id/start_url/scope /VENDRIVE2/, public approved brand VENDRIVE 1.0, legacy storage, backup format, engine AN14B3B5 DB/schema4, 28-day scheduling, weather, delivery, external navigation, and AN15 pause unchanged. APP_VERSION/version.json 1.1.0 per agreed new-feature semver policy. iPhone owner field confirmation not performed.

Safety tag `backup-pre-VENDRIVE-1.1.0-MONTHLY-UNVISITED-20261125` at exact `f7d0f9d4e8cd113724a79df8409d920133e9ed23` (Issue #296 PASS). Product [PR #297](https://github.com/tenta0604/VENDRIVE2/pull/297) merged `bc595617352e6e84e7fc09c438e4a9a2079b5540`; exact head `933bd8c7a7f0bd89650900d4a29df60a3c53e6b2`. Static JS syntax and 16 actual source-function logic assertions PASS. Exact-head Browser regression [45558823414](https://github.com/tenta0604/VENDRIVE2/actions/runs/45558823414) PASS including mobile 320/390/430px monthly list, completion and undo; real Edge [45558823336](https://github.com/tenta0604/VENDRIVE2/actions/runs/45558823336) PASS. Vercel `dpl_ENPEvaUWmgppcG6PWhv6D7QTgqDC` READY at exact product SHA; GitHub Pages and Vercel public version.json 1.1.0 and new subtab markup verified fresh. COMPLETE for automated release; owner iPhone display/data check is separate. No automatic next phase; preserve AN15 pause.

## 2026-11-25 — VENDRIVE v1.2.0 approved six-tab design (production VERIFIED)

Owner approved Today and all-six-tab VENDRIVE 1.2.0 design previews. Ported navy/blue-grey palette, bottom six-tab dock with vector icons, integrated Today live progress/percentage and metrics, coordinated cards/forms, and icon-only external navigation with accessible labels. Existing monthly-unvisited, visit/delivery order, completion/undo, 28-day calendar, weather, map geometry and fullscreen, navigation safety, storage/backup, PWA identity /VENDRIVE2/, brand VENDRIVE 1.0 and AN15 pause remain unchanged. Actual owner iPhone check not performed.

Safety tag `backup-pre-VENDRIVE-1.2.0-DESIGN-20261125` at `0336a555bd24e69398394f87c6322f8a618a0a18` (Issue #299 PASS). Product [PR #300](https://github.com/tenta0604/VENDRIVE2/pull/300) merged `b263467061c67d3fc738e12d0007c5d82e5d641a`. First Browser gate identified narrow completed-card line height just below 18px; corrected to 1.45 at <=360px. Exact head `968b50e0d870ea0636e81b0638395370292af653`; [Browser 45567463082](https://github.com/tenta0604/VENDRIVE2/actions/runs/45567463082) and [Edge 45567463144](https://github.com/tenta0604/VENDRIVE2/actions/runs/45567463144) PASS. Vercel `dpl_3f7hGgJPzeuQFECmNVVgcPjJC4yA` READY; public Pages and Vercel version.json 1.2.0 and new progress markup verified. COMPLETE. Owner may open existing app without reinstall; await new instruction.

## 2026-11-25 — VENDRIVE v1.2.1 owner-approved app icon (production VERIFIED)

Owner approved the exact textless blue V vending-machine icon. Resized the approved source to 180/192/512px PNG with no redesign; added Apple touch icon, favicon and web manifest icon references. Patch version 1.2.1. Existing PWA identity, data, UI layout, business logic and AN15 pause remain unchanged. Existing iPhone home screen may retain its cached icon; actual owner device verification not performed.

Safety tag `backup-pre-VENDRIVE-1.2.1-ICON-20261125` at `fc51bb2e63d6a684156954a3c937b710bcfc81e7` (Issue #302 PASS). Product [PR #303](https://github.com/tenta0604/VENDRIVE2/pull/303) merged `1f32923514aca471a9b247797c0ed3b964c1a6c4`. Exact PNG blobs verified against approved-source derivatives. Exact head `c7ea9bff9b9168244b9643afd19722325033f21e`; [Browser 45632573343](https://github.com/tenta0604/VENDRIVE2/actions/runs/45632573343) and [Edge 45632573438](https://github.com/tenta0604/VENDRIVE2/actions/runs/45632573438) PASS. Vercel `dpl_Bj4PYGkGPWxviXodkditQBknRidP` READY; public Pages and Vercel version.json and icon manifest verified. COMPLETE. Owner should open existing app without reinstall; do not delete existing home-screen app to force icon refresh before safe backup and recovery confirmation. Await new instruction.

## 2026-11-25 — VENDRIVE v1.2.2 header icon (production VERIFIED)

Owner confirmed the v1.2.1 home-screen icon changed on iPhone and requested the identical icon in the upper-left header. Reuse the existing approved 180px PNG, 33px square header image with unchanged surrounding spacing and brand name. Only header markup/style and patch version 1.2.2 changed; existing PWA identity/icons, data, business logic, UI layout and AN15 pause preserved. New header actual iPhone display not yet confirmed.

Safety tag Issue #305 PASS. Product [PR #306](https://github.com/tenta0604/VENDRIVE2/pull/306) merged `5660c46219d62855e3e29b3c62e07676031b56db`; exact head `0fba56fcb3456f9df83fc0268cc1362cca2869be`. Browser [45634980798](https://github.com/tenta0604/VENDRIVE2/actions/runs/45634980798) and Edge [45634980581](https://github.com/tenta0604/VENDRIVE2/actions/runs/45634980581) PASS. Vercel deployment `dpl_7LuU7xKmHeWiLiMknNkjVSpL6aTT` READY; both public versions 1.2.2 and header img reference verified. COMPLETE. Open existing app, no reinstall needed. Await owner instruction.

## 2026-11-25 — VENDRIVE v1.2.3 weather line icons (production VERIFIED)

Owner confirmed v1.2.2 header icon and noticed weather emoji remained. Approved v1.2.0 preview sun SVG restored exactly, with matching line icons for other conditions; Today and next-workday weather use SVG. Weather labels, temperatures, precipitation, request/cache/timeout and location privacy unchanged. Patch version 1.2.3. Existing PWA identity, storage, scheduling, delivery, UI layout and AN15 pause preserved. Actual iPhone display not yet verified.

Safety tag Issue #308 PASS. Product [PR #309](https://github.com/tenta0604/VENDRIVE2/pull/309) merged `f68798e5cfbf772f89663e791219eb5430dc93d5`; exact head `4e44231e1c76fee732fd84480eb3aff42606b38d`. Browser [45636738706](https://github.com/tenta0604/VENDRIVE2/actions/runs/45636738706) and Edge [45636739061](https://github.com/tenta0604/VENDRIVE2/actions/runs/45636739061) PASS. Vercel deployment `dpl_HbmBESXegsiChnCm9iXzietEuR4m` READY; both public version manifests 1.2.3. Earlier two CI failures caused by test harness private function access and unaccepted dialogs, corrected. COMPLETE. Open existing app without reinstall; await owner instruction.

## 2026-12-10 — VENDRIVE v1.3.0 editable monthly calendar (production VERIFIED)

Owner requested editable monthly visit calendar. Today entry opens date grid (12 months each direction), counts, date-specific add/exclude with immediate persistence, forecast recurrence, next-workday manual plan sync, applies future overrides on arrival, refresh on resuming a new date, known last visits only for past dates, read-only deliveries. Existing completed visits and current orders protected, regular schedules and 28-day cycle unchanged, optional calendar override records included in existing backup, PWA identity and AN15 pause preserved. Future forecast assumes visits completed, next-workday defaults preserve legacy behavior; actual iPhone not yet verified.

Safety tag Issue #311 PASS. Product [PR #312](https://github.com/tenta0604/VENDRIVE2/pull/312) merged `bb4ff1729d985f95169d59f613cb31bb478df0c6`; exact head `c6bac037e2733e3b76cc08fbd276428ed3be5190`. Browser [48474043872](https://github.com/tenta0604/VENDRIVE2/actions/runs/48474043872) and Edge [48474043881](https://github.com/tenta0604/VENDRIVE2/actions/runs/48474043881) PASS. Vercel `dpl_8LWEsMDwW1UbKjXoErYquDhF821A` READY; both live versions 1.3.0 and calendar markup verified. COMPLETE. Open existing app without reinstall, Today → 予定管理表. Await owner instruction.

## 2026-12-10 — VENDRIVE v1.3.1 concise calendar action labels (production VERIFIED)

Owner clarified that exclusion button should simply say 除外. Actual production PR #316 uses 訪問追加 / 除外 without added decoration. Exact comparison to v1.3.0 confirms only labels and APP_VERSION changed in index.html. Existing scheduling, data, calendar and styling unchanged. Duplicate PR #317 closed unmerged after concurrent #316 release was identified. Actual iPhone not checked.

Product [PR #316](https://github.com/tenta0604/VENDRIVE2/pull/316) merged `fc79bb17f5c2c1e5c42789fd2da1f28284a46dff`; exact head `394e0203a6435c16b53a523b3e56510979cd2f85`. Browser [48474981911](https://github.com/tenta0604/VENDRIVE2/actions/runs/48474981911) and Edge [48474981869](https://github.com/tenta0604/VENDRIVE2/actions/runs/48474981869) PASS. Vercel `dpl_3N6s81ad8UG2Sce38E4FYEAVRhg1` READY; both public versions 1.3.1 verified. COMPLETE; open existing app; no reinstall.
