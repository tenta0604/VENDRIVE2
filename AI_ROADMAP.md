# VENDRIVE2 AI Development Roadmap

## Current state

- Visible app baseline: **2026.10.09-FINAL.50** (destination-anchored nearby arrival cards, compact landscape overlays, per-machine task history, fullscreen guidance and smoother zoom; engine **AN14B3B5**, DB/schema remain 4).
- Latest intelligence milestone: **AN15G2 production transport closeout + AN15 lifecycle hardening**.
- Active engineering phase: **AN15 real evidence accumulation and promotion gate — intentionally paused by product decision**. FINAL.50 is released and production-verified. Reopen AN15 evidence capture only with explicit authorization or a genuinely usable authorized outcome source.
- 2026-10-07 evidence-gate decision: after confirming that the current field workflow has no authorized low-friction real sales-outcome source, the user chose to **pause AN15 learned numeric promotion for now**. This is an intentional product pause, not an active defect. Do not add a new manual outcome-capture flow, silently restore OCR/Analysis, or weaken exact/no-lookahead matching. Keep the deterministic production baseline unchanged and reopen AN15 evidence capture only with explicit authorization or a genuinely usable authorized outcome source.
- Production forecast values remain on the established AN9/AN14B3B2 deterministic baseline. AN15 learned corrections remain evaluation-only.
- AN15G2 `/api/explain` Vercel runtime blocker is resolved: the production adapter mismatch was fixed, PR #100 merged, and the matching production deployment is READY. The prior `FUNCTION_INVOCATION_FAILED` / `request.headers.get` crash no longer blocks the route.
- OPS10C remains withdrawn. Preserve existing Today nearest-machine ordering.

## Completed production foundations

AN1-AN14, FINAL, OPS-REAL-WORKFLOW, OPS10A, OPS10B1 and OPS10B2 remain the established production foundations.

## AN15 Intelligence v2

- **AN15A — Forecast ledger/scoring:** deterministic snapshot and exact/censored scoring API.
- **AN15B — Bounded self-calibration:** hierarchical shrinkage and walk-forward evaluation; production promotion disabled.
- **AN15C — Weather/calendar context response:** explicit context only; unknown weather stays unknown; evaluation is incremental over AN15B.
- **AN15D — Explainable machine profiles:** descriptive signals with sample confidence.
- **AN15D2 — Cross-machine pooling backtest:** no-lookahead evaluation; live pooling disabled.
- **AN15E — Substitution/cannibalization v2:** confirmed-event, censored-aware, non-causal evidence.
- **AN15F — Joint optimizer foundation:** proposal-only multi-objective scoring; no downstream writes.
- **AN15G/G2 — Grounded AI explanation:** no numeric authority; dedicated `/api/explain` Gemini transport with deterministic fallback. Production Vercel runtime adapter issue is resolved.
- **AN15 hardening — lifecycle integration:** production `listForecasts()` creates idempotent evaluation snapshots only for complete, non-lower-bound machine/product forecasts. The adapter deliberately uses a narrow exact 24-hour target. Later confirmed sales score only on exact interval identity; sold-out outcomes are censored and excluded from exact learning. Executable Node CI verifies A-C lifecycle, censoring, sparse fallback, bounds, no-lookahead, unknown weather, and AN15C-over-AN15B evaluation.

## Operational evidence phase

Do not invent another development phase merely because implementation capacity exists. The system now needs real use more than more features.

Real field use on 2026-09-18 produced bounded maintenance corrections rather than a new speculative feature phase. FINAL.16 hardened OCR period/identity correction. The FINAL.17 maintenance release added explicit post-confirm visit closeout and sales-period overlap protection. Real-device use then exposed a narrower FINAL.18 issue: a compact-review rerender could drop visit callbacks, especially after correcting a sales-journal field, which removed the post-confirm continuation/end choices. FINAL.18 preserves those callbacks and connects explicit OCR visit closeout to the existing Today completion flow, including the existing task and order confirmations. PR #108 is merged and production/live browser verification passed, so focused real-device confirmation is the remaining operational check before normal evidence accumulation continues. FINAL.19 restores the missing per-machine vehicle-bring proposal control as strict opt-in: legacy/unset and new machines default OFF, and only explicitly ON machines feed bring-from-vehicle or end-of-day loading proposals. PR #111 is merged and production/live verification passed, so normal evidence accumulation has resumed. Real-device continuation then exposed a FINAL.20 maintenance defect: the same visit could reject a later input/recovery paper with `Visit vendor mismatch` because visit continuity was keyed too strictly to the first paper's vendor identity. FINAL.20 uses an already trusted same-machine identity as the visit anchor while preserving each paper's own maker/vendor identity, and starts OCR automatically immediately after image capture. PR #114 is merged and production/live verification passed. Later product-master maintenance connected confirmed OCR products into searchable master/stocktake flows, repaired the Product Master controls and Analysis inventory ordering, and HF2D now standardizes product presentation as maker group → smaller detected container size → younger natural product number, with the maker-group order itself based on each maker's youngest product number. PR #130 is merged and both PR/main browser regression plus production deployment checks passed.

FINAL.21 intentionally withdraws the user-facing report-photo/OCR and Analysis surfaces because the operator does not have time for photo capture in normal field work. Historical Analytics data/code remains preserved rather than destructively deleted. The same maintenance release also fixes manual next-workday plan carryover: saved additions/exclusions are applied to the actual workday through existing force/skip semantics, with urgent orders remaining visible as a safety override. PR #136 and both PR/main browser gates passed, along with GitHub Pages and Vercel production deployment.

FINAL.22 adds task targeting and partial-rollout completion without reopening Analytics. The five-tab navigation now explicitly fills the full row. Task creation can target one vending machine directly as well as the existing all/manufacturer scope. Each task can use a 1–100% auto-completion threshold (legacy/default 100%), and existing active tasks can edit that threshold. Completion triggers on the exact completed/target ratio reaching the threshold. PR #139 and both PR/main browser gates passed, along with GitHub Pages and Vercel production deployment.

FINAL.23 replaces the fixed one-machine task mode from FINAL.22 with a true selection-type workflow. Operators can choose any number of arbitrary vending machines via search, see/remove the selected set before save, or continue to use all/manufacturer-wide targeting. Existing single-machine/custom target sets migrate to selection semantics. Percentage auto-completion is unchanged. PR #142 and both PR/main browser gates passed, along with GitHub Pages and Vercel production deployment.

During normal field use, treat these as evidence that can reopen engineering:

1. Repeated operator friction or avoidable manual work.
2. Incorrect, misleading, or poorly grounded proposals/explanations.
3. Information that is repeatedly needed but unavailable at the decision point.
4. Failure of eligible exact forecast/outcome pairs to accumulate as intended.
5. Measured forecast errors or patterns that real held-out evidence shows can be improved safely.

Absent such evidence, keep the current system stable.

## Remaining promotion gates

Before any learned numeric correction may influence production forecasts:

1. Accumulate enough **real exact** 24-hour scored pairs. Do not weaken interval matching merely to increase sample count.
2. Demonstrate held-out/no-lookahead improvement for AN15B versus deterministic baseline.
3. Demonstrate incremental held-out improvement for AN15C versus AN15B before context adjustment can be promoted.
4. Evaluate AN15D2 pooling only after local AN15B/C baselines have enough evidence; pooling remains disabled unless it improves held-out error without unstable donor dependence.
5. Any promotion must be bounded, versioned, reversible, auditable, sample/confidence gated, and fall back to the deterministic baseline when evidence is sparse.

## Withdrawn

### OPS10C — Explicit Active Visit / Nearby Candidate Workflow

Field verification rejected the install-spot workflow. It was removed from production and must not be treated as pending.

## Permanent analysis principles

- Normalize sales over `previousClearAt` → `observedAt`.
- Treat sold-out information as censored-demand evidence; never invent lost demand.
- Keep RAW observations, COMPUTED evidence, and RECOMMENDATION proposals separate.
- Do not claim causality from correlation or substitution signals.
- Unknown product/weather/context facts remain unknown.
- Gemini/LLM explains grounded results; deterministic/statistical code owns numeric forecasting and optimization.
- Learned corrections require no-lookahead evidence, bounded effects, reversibility, and auditability before production promotion.
- Prefer field evidence over speculative feature expansion.

## Recovery note

Current work and blockers live in `.ai/STATE.json`; the most recent completed operation and next gate live in `.ai/LAST_RUN.json`; locked decisions live in `.ai/DECISIONS.md`.

## FINAL.24 truck-route release (2026-10-06)

FINAL.24 released user-configurable HGV routing. PR #145 merged, final real Edge and regression gates passed, a real HeiGIT/openrouteservice `driving-hgv` Preview route passed, Vercel production is READY, and live GitHub Pages reports `2026.10.06-FINAL.24`. The 5.57m / 1.88m / 2.38m / 6.095t values remain validation-only evidence and are not hard-coded defaults; every user supplies their own actual vehicle profile. Resume AN15 real-evidence work unless field use produces a new concrete routing defect or friction.

## FINAL.25 route-guidance display release (2026-10-06)

FINAL.25 improves the released HGV route display without changing routing authority or vehicle-profile semantics. ORS `waycategory` bit 1 (`motorway` / `motorway_link`) is rendered orange and ordinary road sections remain blue. The current-position marker becomes a direction arrow when heading is known, preferring browser Geolocation heading and falling back to bearing from meaningful movement. Visual GPS movement is eased between fixes and clearly poor fixes over 100m accuracy do not visually jump an existing marker; raw runtime GPS state remains available to the existing route-position logic. PR #147 merged after 13/13 Node tests, real Microsoft Edge at 320/390, all five existing regressions, and a real ORS `waycategory` Preview call passed. Vercel production and GitHub Pages FINAL.25 were verified. The one-phase pre-edit safety exception used an untouched backup branch at `398d1d9bd93b37092c6e780a0d0fe2445d8168b2`, explicitly approved by the user because annotated-tag creation was unavailable through the active write path.

## FINAL.26 route-mode/orientation validation (2026-10-06)

Field feedback reported that motorway coloring appeared unchanged and requested portrait-only non-MAP screens plus a landscape/fullscreen MAP. Real ORS `driving-hgv` verification between Nagoya IC and Komaki IC returned `waycategory` values `3 / 1 / 3 / 0 / 3`, confirming the motorway bit is supplied and the FINAL.25 bit test is correct. An all-blue route is valid when the chosen route contains no motorway, especially when the saved `有料道路を避ける` option is ON. FINAL.26 therefore keeps the deterministic classifier, adds explicit `高速区間あり/なし` and `有料道路回避中/使用可` status, and clarifies the toll setting instead of silently changing it. Non-MAP mobile screens attempt portrait lock with a landscape guard fallback. MAP remains rotatable and adds app-managed fullscreen, with native Fullscreen/landscape lock used when supported. PR #150 final validation head `9ee560e71f986cb7ab1275b46e9760a4d88d77be` passed 13/13 Node tests, real Edge 320/390, the orientation/fullscreen gates, and all five existing browser regressions. Production remains FINAL.25 pending explicit release approval.

## FINAL.26 route-mode/orientation production release (2026-10-06)

FINAL.26 is released and production-verified. A real ORS HGV route from Nagoya IC to Komaki IC confirmed motorway-bit data is present; the product keeps the existing bit classifier and now makes `高速区間あり/なし` plus `有料道路回避中/使用可` explicit so an all-blue route is understandable. Non-MAP mobile screens are portrait-first with a guard fallback, while MAP can remain landscape and enter an app-managed full-viewport mode, optionally using native fullscreen/orientation lock where supported. PR #150 merged after final Edge/regression gates, Vercel production is READY, GitHub Pages run 37487664235 succeeded, and the live site reports `2026.10.06-FINAL.26` with the new UI visible. Resume AN15 real-evidence accumulation unless field use reveals another concrete issue.

## FINAL.27 route-color/fullscreen-PIN production release (2026-10-07)

Repeated field feedback showed two concrete presentation defects. First, FINAL.25/26 used orange for motorway spans even though the desired operational distinction was red; it also highlighted only ORS Highway bit 1. FINAL.27 renders ordinary route spans blue and any Highway-bit or Tollways-bit span red, with legend/footnote text matching that meaning. Second, fullscreen MAP elevated the map above normal modal z-order and could use map-element native Fullscreen, which made PIN-opened machine details inaccessible. FINAL.27 uses app-managed full-viewport MAP as the authoritative fullscreen mode, places open modals above it, and keeps machine PIN wrappers pointer-interactive. Real Edge at 320/390 now explicitly taps a machine PIN during fullscreen and requires the machine detail modal to be visible. PR #152, Vercel production, main push regression and GitHub Pages all passed; live version is `2026.10.07-FINAL.27`.

## FINAL.28 routing-asset cache production release (2026-10-07)

The repeated all-blue field symptom exposed an asset-version defect rather than a new ORS classification defect. The app HTML had advanced through FINAL.27 while the external routing script URL remained fixed at `truck-routing.js?v=2026.10.06-TRUCK-ROUTE`. A client could therefore reuse an older routing module whose `routeSections` output lacked `highlight`, while FINAL.27's drawing code checked only `highlight`; that mixed-version state paints every span blue. FINAL.28 requests `truck-routing.js?v=2026.10.07-FINAL.28`, exports the same runtime `assetVersion`, verifies HTML/runtime/version.json agreement in real Edge, and falls back to `motorway || tollway` for legacy section objects. 15/15 Node tests, Edge 320/390, existing five regressions, Vercel production, main push regression and GitHub Pages all passed. Live version is `2026.10.07-FINAL.28`.

## FINAL.29 dedicated tollways-extra validation (2026-10-07)

FINAL.28 field evidence showed the route summary itself reported `高速・有料区間なし`, so the remaining all-blue symptom was no longer a draw/cache defect. The relay had requested only ORS `waycategory`, even though ORS exposes dedicated `tollways` extra information separately. FINAL.29 requests and sanitizes both sources, then marks a geometry span red when either waycategory Highway/Tollways evidence or dedicated `tollways=1` evidence exists. It intentionally does not use `waytype=1` as a red fallback because that bucket also includes primary/trunk roads. The browser fixture reproduces the field-shaped case `waycategory=0` plus `tollways=1` and requires a red span and `有料区間あり`. Final clean Edge 320/390 and all five existing browser regressions pass. A real Vercel Preview provider probe confirmed dedicated tollways values `[1,0]` and three tollway spans on Nagoya IC → Komaki IC. PR #156 is merged and FINAL.29 is production/live verified: Vercel production is READY, main browser regression passed, GitHub Pages deployed successfully, and the public app/routing asset report FINAL.29.

## FINAL.29 dedicated tollways-extra production release (2026-10-07)

FINAL.29 is released and production-verified. The HGV relay requests both ORS `waycategory` and dedicated `tollways` extras, sanitizes each independently, and merges their classifications edge-by-edge so differing span boundaries are safe. A span is red when either source provides motorway/toll evidence; ordinary spans remain blue. The field-shaped fixture `waycategory=0` + `tollways=1` passes in real Edge, and a real Preview provider probe confirmed dedicated tollway spans. PR #156 merged, Vercel production is READY, main regression and GitHub Pages passed, and the live app/routing asset report `2026.10.07-FINAL.29`. Resume AN15 evidence accumulation unless the exact same field route still reports no classification; if it does, capture its endpoints for upstream OSM/ORS investigation.

## FINAL.30 MAP highway-toggle validation (2026-10-07)

Field use showed the practical issue was route choice: the displayed route was not entering an expressway. FINAL.30 adds a compact `高速 ON/OFF` control to the MAP tool stack and synchronizes it with the existing persisted truck preference. ON means highways/tollways are allowed and the HGV request uses `preference=fastest`; OFF explicitly avoids `highways`, `tollways`, and ferries. Toggling an active route immediately recalculates it. Vehicle settings use the same preference with positive wording `高速道路を使う`. Real Edge at 320/390 and all existing regressions pass. A real Preview provider comparison on the same origin/destination returned motorway+tollway with four red sections for ON, and no motorway/tollway/red sections for OFF. PR #158 is merged and FINAL.30 is production/live verified: Vercel production is READY, main browser regression passed, GitHub Pages deployed successfully, and the live app/routing asset report FINAL.30.

## FINAL.30 MAP highway-toggle production release (2026-10-07)

FINAL.30 is released and production-verified. The MAP now has a compact `高速 ON/OFF` control sharing the same persisted preference as truck settings. ON requests fastest HGV routing with highways/tollways allowed; OFF explicitly avoids highways/tollways. Active routes recalculate immediately on toggle. Real provider comparison confirmed ON used motorway+tollway/red sections while OFF used no motorway/tollway/red sections. PR #158 merged, Vercel production is READY, main regression and GitHub Pages passed, and the live version/routing asset report `2026.10.07-FINAL.30`.

## FINAL.31 highway-candidate preference validation (2026-10-07)

FINAL.30 exposed the remaining semantic gap: highway ON only allowed expressways; ORS could still return an all-surface fastest route and VENDRIVE accepted it. FINAL.31 requests up to three HGV alternative routes when highway mode is ON, then selects motorway candidates first, tollway-only candidates second, and the normal optimal route only when no highway/toll candidate exists. Same-priority candidates are ordered by duration then distance. OFF remains strict and requests no alternatives while avoiding highways/tollways/ferries. 19/19 Node tests, real Edge 320/390, and all five existing browser regressions pass. A real Preview ORS probe returned three alternative HGV features for Nagoya IC → Komaki IC and all three contained motorway/tollway evidence. PR #160 is merged and FINAL.31 is production/live verified: Vercel production is READY, main browser regression passed, GitHub Pages deployed successfully, and the live app/routing asset report FINAL.31.

## FINAL.31 highway-candidate preference production release (2026-10-07)

FINAL.31 is released and production-verified. Highway ON now requests up to three ORS HGV alternatives and actively prefers motorway evidence, then tollway-only evidence, before using the ordinary optimal fallback. This closes the FINAL.30 semantic gap where highways were merely allowed. Real ORS Preview confirmed alternative-route support, 19/19 Node tests and real Edge 320/390 passed, all existing regressions passed, PR #160 merged, Vercel production is READY, GitHub Pages succeeded, and the live app/routing asset report `2026.10.07-FINAL.31`. If the operator's exact route still stays off expressways, exact endpoints are the next required evidence because the provider did not return a usable highway candidate under the registered HGV restrictions.

## FINAL.32 natural highway + live navigation validation (2026-10-07)

FINAL.31 still treated any motorway-bearing candidate as equivalent, so a short expressway segment could win even when another reasonable candidate used substantially more expressway. FINAL.32 measures actual motorway/toll distance and selects the longest eligible priority-road usage while bounding detours to +35% time (max +15 min) and +50% distance (max +20 km) versus the provider primary route. It also converts route display into live navigation behavior: accurate GPS progress clips already-travelled geometry from the visible line, and three sustained off-route fixes beyond an adaptive 60–100m threshold trigger automatic recalculation with a 30-second cooldown. Poor GPS (>50m accuracy) cannot advance or reroute. 22/22 Node tests, real Edge 320/390 and all five existing regressions pass. A real Preview call through the production route handler selected about 16.8 km of motorway on Nagoya IC → Komaki IC. PR #162 is merged and FINAL.32 is production/live verified: Vercel production is READY, main browser regression passed, GitHub Pages deployed successfully, and the live app/routing asset report FINAL.32.

## FINAL.32 natural highway + live navigation production release (2026-10-07)

FINAL.32 is released and production-verified. Highway ON now measures real motorway/toll distance across ORS HGV alternatives and prefers the longest reasonable expressway usage while rejecting excessive detours. Real provider validation selected about 16.8 km of motorway for Nagoya IC → Komaki IC. Navigation display now removes already-travelled geometry as accurate GPS progress advances, and three sustained accurate off-route fixes automatically recalculate from the current position with a 30-second cooldown; failed automatic reroutes retain the previous route. 22/22 Node tests, real Edge 320/390, all existing regressions, Vercel production, main regression and GitHub Pages passed. Live version is `2026.10.07-FINAL.32`.

## FINAL.33 arrival visit cards + fullscreen MAP software rotation validation (2026-10-07)

A new bounded field-work maintenance scope adds automatic arrival closeout and faster visit handling without reopening the withdrawn OCR/Analysis workflow. Accurate GPS fixes (<=50m accuracy) within 100m of the active destination end the in-app route and open one nearby visit card at a time. The destination is first when unvisited, followed by other unvisited machines on today's plan within 100m. Left swipe completes through the existing task/order confirmation flow; right swipe skips today's visit. The standard Today list gains the same right-swipe skip.

The prior landscape blocking guard is withdrawn. Normal app/MAP remain portrait-width and portrait orientation is requested where supported. Fullscreen MAP adds a software 90-degree 🔄 rotation mode so rotation-locked iPhone users can change MAP viewing direction without bypassing the OS orientation lock. Fullscreen PIN/modal behavior is preserved.

Safety tag `backup-pre-FINAL33-ARRIVAL-CARDS-MAP-ROTATION-20261007` points to `42e9d4565e64a90abec6933d5b8d958e2e461983`. PR #164 validation passed Truck route readiness / real Edge 320/390 run `37609873036` and Browser regression run `37609873072`. Production release evidence is still pending.

## FINAL.33 arrival visit cards + fullscreen MAP software rotation production release (2026-10-07)

FINAL.33 is released and production-verified. Accurate <=50m GPS within 100m of the active destination ends the in-app route, then presents one unvisited visit card at a time: destination first and other today's-plan machines within 100m after it. Left swipe uses the existing task/order confirmation path before visit completion; right swipe skips today's visit. Standard Today cards use the same bidirectional swipe behavior.

The old landscape-blocking portrait guard is withdrawn. Normal app/MAP remain portrait-width and request portrait orientation where supported. Fullscreen MAP alone exposes a `🔄` software-rotation control so rotation-locked devices can rotate the MAP view without bypassing OS orientation lock. Fullscreen PIN/modal interaction remains preserved.

Safety tag `backup-pre-FINAL33-ARRIVAL-CARDS-MAP-ROTATION-20261007` -> `42e9d4565e64a90abec6933d5b8d958e2e461983`. PR #164 merged at `1e0c68b2829349a2d30ba93e0414b6194ceedc0b`. Final PR runs `37610172801` and `37610172731`, main Browser regression `37610334284`, and Pages `37610333585` passed. Vercel production `dpl_B7PYTGPGRCNHE56dG68uPtx8voPq` is READY for the exact merge SHA. Public version and routing asset report `2026.10.07-FINAL.33`.

FINAL.33 closes this maintenance scope. Normal project state returns to the intentionally paused AN15 real-evidence/promotion gate.

## FINAL.34 rotated fullscreen MAP gesture + arrival-card orientation validation (2026-10-07)

Real-device evidence showed that FINAL.33's software-rotated MAP transformed pixels but not the Leaflet drag coordinate system, and its arrival visit sheet did not rotate with the MAP. FINAL.34 remaps fullscreen software-rotated pointer deltas by 90 degrees before Leaflet pan, while leaving normal MAP dragging untouched. The arrival visit sheet rotates only in this fullscreen software-rotated mode and its visible left/right swipes are interpreted on the rotated axis.

Safety tag `backup-pre-FINAL34-ROTATED-MAP-GESTURE-ARRIVAL-CARD-20261007` -> `aa23bca23109dfb549dd7d84fe14c912e26b6c51`. PR #166 final product validation passed Truck route readiness / real Edge 320/390 run `37612564670` and Browser regression run `37612564593`. Production release evidence is pending.

## FINAL.34 rotated fullscreen MAP gesture + arrival-card orientation production release (2026-10-07)

FINAL.34 is released and production-verified. Software-rotated fullscreen MAP now remaps drag input into the rotated Leaflet axes, while normal MAP dragging remains native. Arrival visit UI rotates only in that software-rotated fullscreen mode, and its visible left/right gestures are interpreted on the rotated pointer axis so complete/skip semantics stay unchanged.

Safety tag `backup-pre-FINAL34-ROTATED-MAP-GESTURE-ARRIVAL-CARD-20261007` -> `aa23bca23109dfb549dd7d84fe14c912e26b6c51`. PR #166 merged at `4914b905a02b74969ce5d7a199fa68424fe5d6cb`. Final PR runs `37612820361` and `37612820358`, main Browser regression `37612956449`, and Pages `37612955809` passed. Vercel production `dpl_ETa4iD6suyBsosBnaXJRXb2BkxLp` is READY for the exact merge SHA. Public version and routing asset report `2026.10.07-FINAL.34`.

FINAL.34 closes this maintenance scope. Normal project state returns to the intentionally paused AN15 real-evidence/promotion gate.

## FINAL.35 rotated machine-detail card validation (2026-10-07)

A new bounded field-work maintenance scope aligns PIN-opened machine details with the existing software-rotated fullscreen MAP experience. The machine detail sheet rotates 90 degrees only while fullscreen MAP software rotation is active, and stays portrait in normal or unrotated MAP modes. Existing machine controls and FINAL.34 interactions remain preserved.

Safety tag `backup-pre-FINAL35-ROTATED-MACHINE-CARD-20261007` -> `f5294949edca2783f45e7abbe3232b8249d70ced`. PR #168 validation passed Truck route readiness / real Edge 320/390 run `37614566359` and Browser regression run `37614566431`. Production release evidence is pending.

## FINAL.35 rotated machine-detail card production release (2026-10-07)

FINAL.35 is released and production-verified. A machine detail opened from a MAP PIN rotates 90 degrees only while fullscreen MAP software rotation is active and remains portrait otherwise. Existing machine controls and FINAL.34 rotated MAP/arrival behavior remain preserved.

Safety tag `backup-pre-FINAL35-ROTATED-MACHINE-CARD-20261007` -> `f5294949edca2783f45e7abbe3232b8249d70ced`. PR #168 merged at `0be90de6a25b779819a14ccf09b03718a9c44490`. Final PR runs `37614817452` and `37614817466`, main Browser regression `37614981166`, and Pages `37614979975` passed. Vercel production `dpl_9Zp3oos5JnPKHxvabRnubrhThjcU` is READY for the exact merge SHA. Public version and routing asset report `2026.10.07-FINAL.35`.

FINAL.35 closes this maintenance scope. Normal project state returns to the intentionally paused AN15 real-evidence/promotion gate.

## FINAL.36 route sanity + visibility validation (2026-10-07)

A bounded routing maintenance scope addresses non-highway detours, inconsistent reroute origins, highway candidate diversity, and weak ordinary-route visibility while preserving HGV safety constraints. Initial route GPS is now fresher/stricter, automatic reroute uses the median of three sustained accurate fixes, and extreme replacement detours are rejected. ORS remains driving-hgv with registered vehicle restrictions and uses recommended weighting. Highway alternatives are more diverse but tighter-bounded, with expressway distance preference limited to near-fast candidates. Ordinary route geometry is fluorescent cyan with a dark casing; priority sections remain red.

Safety tag `backup-pre-FINAL36-ROUTE-SANITY-VISIBILITY-20261007` -> `beb9325938954a7fa8afec8a559d4b58ee5b44d6`. PR #170 validation passed Truck route readiness / real Edge run `37629834281`; browser regression on identical product code passed run `37629618914`. Production release evidence is pending.

## FINAL.36 route sanity + visibility production release (2026-10-07)

FINAL.36 is released and production-verified. It reduces non-highway detour risk with fresher route-origin GPS, median sustained-off-route recalculation origin, an extreme replacement-detour guard, and ORS recommended HGV weighting while retaining exact vehicle restrictions. Highway ON alternatives are more diverse but tighter-bounded and expressway distance is only maximized among near-fast candidates. Ordinary route geometry is fluorescent cyan over a dark casing; priority sections remain red.

Safety tag `backup-pre-FINAL36-ROUTE-SANITY-VISIBILITY-20261007` -> `beb9325938954a7fa8afec8a559d4b58ee5b44d6`. PR #170 merged at `c68a6a283cac5074916bd40a9ae0fb814d1eb9cb`. Final PR runs `37630470134` and `37630470259`, main Browser regression `37630690705`, and Pages `37630688603` passed. Vercel production `dpl_9q64prYCtNWhUysBRtRs5hGy2gzr` is READY for the exact merge SHA. Public version and routing asset report `2026.10.07-FINAL.36`.

FINAL.36 closes this maintenance scope. Any still-bad route should be investigated from an exact field origin/destination pair rather than globally weakening HGV routing. Normal project state returns to the intentionally paused AN15 evidence/promotion gate.

## FINAL.37 active highway IC search validation (2026-10-07)

FINAL.37 changes highway ON from passive ranking to bounded active discovery when normal ORS alternatives contain insufficient motorway use. The server queries nearby OSM motorway junctions, creates at most two plausible entry/exit pairs, and evaluates driving-hgv routes through those ICs while preserving all vehicle restrictions. IC candidates remain subject to FINAL.36 detour limits and near-fast ranking; failures fall back to the normal HGV route. Extra route calls share the warm-instance quota guard and no car fallback is introduced.

Safety tag `backup-pre-FINAL37-ACTIVE-HIGHWAY-IC-SEARCH-20261007` -> `77b7b437469e8100f94661fb4f5707acd1320e13`. PR #172 validation passed Truck route/API/Edge run `37636311481` and Browser regression run `37636311451`. Production release evidence is pending.

## FINAL.37 active highway IC search production release (2026-10-07)

FINAL.37 is released and production-verified. Highway ON now goes beyond passive ranking: when normal ORS HGV alternatives contain too little motorway use, the server discovers nearby OSM motorway junctions and evaluates at most two plausible entry/exit IC pairs as additional driving-hgv waypoint routes. Every extra route preserves registered vehicle restrictions and remains subject to FINAL.36 detour limits and near-fast ranking. Discovery failures fall back safely to the normal HGV route and no car fallback exists.

Safety tag `backup-pre-FINAL37-ACTIVE-HIGHWAY-IC-SEARCH-20261007` -> `77b7b437469e8100f94661fb4f5707acd1320e13`. PR #172 merged at `04ce9033731bb52a49c9d0dc636b46e7826f3a82`. Final PR runs `37636733086` and `37636733333`, main Browser regression `37636924246`, and Pages `37636923395` passed. Vercel production `dpl_58RHPeSbzBG3urLD54WrMYsCtCTo` is READY for the exact merge SHA. Public version and routing asset report `2026.10.07-FINAL.37`.

FINAL.37 closes this maintenance scope. Retest the previously failing field route; any remaining issue should become a new exact origin/destination evidence case. Normal project state returns to the intentionally paused AN15 evidence/promotion gate.

## FINAL.38 highway adoption + fullscreen route persistence validation (2026-10-07)

FINAL.38 addresses field evidence that FINAL.37 still looked unchanged and fullscreen MAP could lose active route geometry. Active via-IC driving-hgv candidates now bypass the old near-fast +2 minute filter once they pass the stricter global detour caps, while normal provider alternatives retain near-fast ranking. Active IC search remains bounded, requires meaningful motorway use, and preserves exact vehicle restrictions. Fullscreen/rotation viewport refresh explicitly redraws the active route after size invalidation.

Safety tag `backup-pre-FINAL38-HIGHWAY-ADOPTION-FULLSCREEN-ROUTE-20261007` -> `84effdd4fc616f8c4c8e9b508cd5c673d5e92dfd`. PR #174 validation passed Truck route/API/Edge run `37639777479` and Browser regression run `37639777130`. Production release evidence is pending.

## FINAL.38 highway adoption + fullscreen route production release (2026-10-07)

FINAL.38 is released and production-verified. Active via-IC HGV motorway candidates that pass the established global detour envelope can now win highway-ON selection without the old near-fast +2 minute band forcing the route back to a surface-road candidate. Normal provider alternatives still use near-fast ranking. Fullscreen and software-rotation viewport refresh explicitly redraws the active route after Leaflet size invalidation at two settle points so iOS viewport changes do not drop route geometry.

Safety tag `backup-pre-FINAL38-HIGHWAY-ADOPTION-FULLSCREEN-ROUTE-20261007` -> `84effdd4fc616f8c4c8e9b508cd5c673d5e92dfd`. PR #174 merged at `f1987f5f2c73c0c642d36ce72959836233c885e1`. Final PR runs `37640151684` and `37640151587`, main Browser regression `37640387020`, and Pages `37640385887` passed. Vercel production `dpl_6j227M7n3db77s3hfFACap9M7XyM` is READY for the exact merge SHA. Public version and routing asset report `2026.10.07-FINAL.38`.

FINAL.38 closes this maintenance scope. Real-device retest should now focus on the previously failing highway route and fullscreen route persistence.

## FINAL.39 route robustness validation (2026-10-08)

FINAL.39 addresses three field failures together: fullscreen route not visibly in frame, occasional route timeout, and decreasing highway use on longer destinations. Remaining active route geometry is explicitly fit after fullscreen/rotation settle; client route budget is 20s while junction discovery is parallelized and bounded; long-distance IC radius/access/motorway-sufficiency thresholds scale beyond the old 18km limits. Final route detour caps and HGV restrictions remain unchanged.

Safety tag `backup-pre-FINAL39-ROUTE-ROBUSTNESS-20261007` -> `170289c08866bf6120df46d5c9545ed22e3a9b35`. PR #177 validation passed Truck route/API/Edge run `37643412185` and Browser regression run `37643412287`. Production release evidence is pending.

## FINAL.39 route robustness production release (2026-10-08)

FINAL.39 is released and production-verified. The active remaining route is refit into the visible fullscreen/software-rotated MAP after viewport settle. Client/server route timing is aligned with a 20s client budget, parallel bounded junction discovery, 2.8s Overpass, and 5.5s via-IC ORS. Long-distance highway discovery scales beyond the old 18km motorway and IC-access caps while FINAL.36 final detour safety caps remain unchanged.

Safety tag `backup-pre-FINAL39-ROUTE-ROBUSTNESS-20261007` -> `170289c08866bf6120df46d5c9545ed22e3a9b35`. PR #177 merged at `6b843d988fddba509cedcd590c6fe71ba1afd6db`. Final PR runs `37643816604` and `37643816472`, main Browser regression `37644030491`, and Pages `37644029832` passed. Vercel production `dpl_7Brq9TY4PciGB65jAQoLWi1rNwm4` is READY for the exact merge SHA. Public version and routing asset report `2026.10.08-FINAL.39`.

FINAL.39 closes this maintenance scope. Retest the same field long-route/highway, timeout, and iPhone fullscreen cases; any remaining exact failure becomes a new bounded evidence case. Normal project state returns to the intentionally paused AN15 evidence/promotion gate.


## FINAL.40 iPhone fullscreen routing + diversified highway corridor validation (2026-10-08)

Real-device evidence after FINAL.39 showed a fullscreen-specific iPhone route-acquisition timeout that did not reproduce in normal MAP, plus insufficient motorway use on longer routes that may require a different IC corridor and JCT transitions. FINAL.40 removes the redundant MAP-tab rerender on fullscreen route start, prevents fullscreen viewport-settle route redraw/refit from competing with an in-flight route request, and ends the client network timer once the response body arrives. Highway discovery keeps the maximum-two via-IC budget but uses one balanced probe plus one geographically distinct bounded corridor where available, allowing ORS driving-hgv to choose farther JCT-connected motorway paths. The long-route motorway search target may scale to 80km; FINAL.36 final detour caps and exact HGV restrictions remain unchanged.

Safety tag `backup-pre-FINAL40-IOS-FULLSCREEN-HIGHWAY-JCT-20261007` -> `9541bd9d1d8242ec880f87315ae4fcf05052b006`. PR #180 validation passed Truck route readiness / API / real Edge run `37699925874` and Browser regression run `37699925873`. Production release evidence is pending.


## FINAL.40 iPhone fullscreen routing + diversified highway corridor production release (2026-10-08)

FINAL.40 is released and production-verified. Fullscreen route start no longer re-clicks the already-active MAP tab, in-flight route acquisition is isolated from fullscreen redraw/refit work, and the client network timeout is cleared after the response body arrives before local route rendering. Highway discovery still uses at most two extra via-IC ORS calls but reserves a bounded geographically distinct corridor when available, allowing `driving-hgv` to traverse farther JCT-connected motorway networks. The long-route motorway discovery target may scale to 80km while the FINAL.36 final detour envelope and exact vehicle restrictions remain unchanged.

Safety tag `backup-pre-FINAL40-IOS-FULLSCREEN-HIGHWAY-JCT-20261007` -> `9541bd9d1d8242ec880f87315ae4fcf05052b006`. Product PR #180 merged at `7f58726df3ed7a69820013f94f78e80d914f32f6`; validation runs `37699925874` and `37699925873` passed. Follow-up PR #179 merged at `1aefd847ffc38945d305e80c560fe1e9f8b2a714` with a test-only effective delta relative to the product merge, and final Truck route readiness run `37709837666` passed. Main Browser regression `37700422796` passed on the identical product tree, GitHub Pages `37709999513` passed, Vercel production `dpl_H6MTgzUTv4z72HQSERcJcgBdRY8H` is READY for current main, and the public app/routing asset report `2026.10.08-FINAL.40`.

FINAL.40 closes this maintenance scope. The next step is the same real-device iPhone retest: fullscreen route start timeout, long-distance highway/JCT usage, fullscreen route visibility, and software-rotated fullscreen visibility. Any remaining failure becomes new bounded field evidence; do not globally weaken HGV safety. AN15 remains intentionally paused.


## FINAL.41 direction-aware reroute + turn-aware follow zoom validation (2026-10-08)

FINAL.41 improves live navigation without changing initial route semantics. Initial and manual searches remain direction-agnostic, while a sustained off-route automatic reroute may constrain only the starting road direction when accurate movement evidence is available. MAP current-position follow now gradually zooms toward significant upcoming route bends one level per GPS update and relaxes again afterward. HGV restrictions, highway/JCT logic, FINAL.36 detour limits, and fallback prohibitions remain unchanged.

Safety tag `backup-pre-FINAL41-DIRECTIONAL-REROUTE-TURN-ZOOM-20261008` -> `695eaa74716446f3e1f147be226d46521b7747a8`. PR #183 validation passed Truck route readiness / API / real Edge run `37720662646` and Browser regression run `37720662617`. Production release evidence is pending.


## FINAL.41 direction-aware reroute + turn-aware follow zoom production release (2026-10-08)

FINAL.41 is released and production-verified. Initial and manual routing remain direction-agnostic. Sustained off-route automatic rerouting may constrain only the starting road direction when reliable movement evidence is available; otherwise it reroutes normally without a bearing. MAP current-position follow detects significant upcoming bends from existing route geometry and adjusts zoom gradually one level per GPS update toward zoom 16/17/18/19 as the turn approaches, then relaxes afterward. No new turn-instruction dependency was added.

Safety tag `backup-pre-FINAL41-DIRECTIONAL-REROUTE-TURN-ZOOM-20261008` -> `695eaa74716446f3e1f147be226d46521b7747a8`. PR #183 merged at `b8427d859afe0c9cc05d26f55859022c41c11037`. PR runs `37720662646` and `37720662617`, main Browser regression `37720926478`, and Pages `37720925836` passed. Vercel production `dpl_7sUicoU7Pbk1TtejLZWBKGwefmNa` is READY for the exact merge SHA. Public version and routing asset report `2026.10.08-FINAL.41`.

FINAL.41 closes this implementation/release scope. The next evidence is real-device iPhone confirmation of direction-aware off-route rerouting and turn-aware follow zoom. AN15 remains intentionally paused.


## FINAL.42 arrival-card order + task detail production release (2026-10-08)

FINAL.42 is released and production-verified. The arrival visit card now has its own work-detail rendering: it shows pending order type/subtype/full detail/deadline state and every active incomplete task assigned to the arriving machine. This is independent from the Today-list task decoration, so arrival information does not depend on how the Today list is rendered. Unchecked tasks remain incomplete during visit completion.

Safety tag `backup-pre-FINAL42-ARRIVAL-WORK-DETAILS-20261008` -> `1a84a1c5830d39b715990753fc327a059eaa7f1f`. PR #186 merged at `55f304892fcb626a73a755c4a8e0129272da91c7`. PR runs `37723986337` and `37723986287`, main Browser regression `37724083359`, and Pages `37724082816` passed. Vercel production `dpl_8RTReXLPWn2fLGWLCAQhNNM25xCR` is READY for the exact merge SHA. Public version and routing asset report `2026.10.08-FINAL.42`.

FINAL.42 closes this implementation/release scope. The next evidence is real-device iPhone confirmation of the arrival-card display. FINAL.41 and FINAL.40 field checks remain pending. AN15 remains intentionally paused.


## FINAL.43 office internal HGV route production release (2026-10-08)

FINAL.43 is released and production-verified. Office navigation now uses the same internal VENDRIVE `driving-hgv` route flow from both the office list and office MAP pin. Office destinations are typed separately from vending-machine visit destinations, so arriving at an office ends routing without opening machine visit/task/order actions. The explicit external-navigation action remains available from the active route panel.

Safety tag `backup-pre-FINAL43-OFFICE-INTERNAL-HGV-ROUTE-20261008` -> `af8f34f363b25ea1885df22adc35dc6b01ac3ec0`. PR #189 merged at `e648323947019745e507015f61ddb0b464163f43`. PR runs `37730660379` and `37730661344`, main Browser regression `37730783341`, and Pages `37730782368` passed. Vercel production `dpl_9HEPeoR4Cd8QLSb5GuA1FuHn7HWM` is READY for the exact merge SHA. Pages and Vercel version endpoints report `2026.10.08-FINAL.43`.

No routing safety policy changed. FINAL.42 arrival-card task display has now been user-confirmed OK; the other previously pending field checks remain pending. AN15 remains intentionally paused.


## FINAL.44 task threshold-relative gauge production release (2026-10-08)

FINAL.44 is released and production-verified. Task-tab progress gauges now use each task's configured auto-completion percentage as the full-scale target. For example, with a 70% completion threshold, 35% actual completion fills half the gauge and 50% actual completion fills about 71.4%. The task detail progress bar uses the same scale. The displayed numeric percentage remains the true actual completion rate, and task auto-completion logic is unchanged.

Safety tag `backup-pre-FINAL44-TASK-THRESHOLD-GAUGE-20261008` -> `712f89119ce14ed62cb028cbaafdb46e2c730f64`. PR #192 merged at `afcbf0b639959fa6c3d80bf202021f060d487593`. PR runs `37733253158` and `37733253132`, main Browser regression `37733379642`, and Pages `37733378870` passed. Vercel production `dpl_6aoh9uco7ahAzzr53MtxV6Y9Egqw` is READY for the exact merge SHA. Pages and Vercel version endpoints report `2026.10.08-FINAL.44`.

No routing, HGV, task-target, persistence, arrival, or order semantics changed. FINAL.44 closes this implementation/release scope; only real-device visual confirmation remains.


## FINAL.45 privacy-safe highway diagnostics release (2026-10-08)

FINAL.45 is production-complete, **not** an expressway-selection fix. The MAP route panel can reveal and copy location-free highway-search diagnostics for one real-world route that still differs from Google Maps. The existing ORS/Overpass pipeline now distinguishes IC lookup failure/empty sets, evaluated pairs, provider rejection, no geometry, too little motorway, timeout and other candidate errors, plus final adoption status, without extra provider calls.

Tag `backup-pre-FINAL45-HIGHWAY-DIAGNOSTICS-20261008` points to `f6c5052d0def10a5f64ab842395bcbab04f5a7ec`. Product PR #196 merged at `da376f589387144774c7d7e8dc6eb6f024a919b9`. Final Truck route readiness `37751032915`, PR Browser `37751032983`, main Browser `37751257933`, and Pages `37751256803` passed. Vercel `dpl_Dhk2ZmXDw748B9UfdcxvREmKuf8M` READY for the exact SHA. Public versions are `2026.10.08-FINAL.45`.

Next step: the user shares one copied/screenshot diagnosis from the affected route; determine whether the problem is missing provider/IC candidates or final acceptance and only then choose the next limited route-quality fix. No HGV/FINAL.36 safety-policy changes; AN15 remains paused.


## FINAL.46 HGV timeout bounds — backend quota blocked (2026-10-08)

User reported that a route cannot appear because search itself times out. FINAL.46 addresses upstream response-body hangs (instead of only header fetch deadlines) and prevents optional via-IC motorway probes from delaying an already validated HGV baseline beyond a 14.5-second server budget. No HGV safety or final detour policy changed.

Safety tag backup-pre-FINAL46-HGV-TIMEOUT-BOUNDS-20261008 targets be83e6c8aee36caa114dc8926425bff81555d305. PR #199 merged at c2307edf38c1e1256c3eaa125e86d8e9fd461edc. PR Truck route 37754575289 and PR Browser 37754575245 PASS; main Browser 37754745261 and Pages 37754744610 PASS.

NOT COMPLETE: Pages serves FINAL.46, Vercel route backend FINAL.45. Explicit production deploy was refused 402 payment_required api-deployments-free-per-day, retryAfter 86400. After quota reset, deploy exact latest main once, live verify correct backend, then request affected-route iPhone retest. AN15 paused.


## FINAL.46 Vercel quota recovery and production release — 2026-10-09

The former Vercel free daily deployment quota block was cleared without billing changes. Production deployment dpl_4hqEhQPKHQJUHgY3io8XCKj4Bpum is READY for git SHA 8155695040e877614081a927aa39d7cfe534da35, containing the already tested FINAL.46 timeout bounds. Both GitHub Pages and Vercel public version endpoints report 2026.10.08-FINAL.46.

FINAL.46 release is verified, but the original iPhone route timeout and highway selection remain pending real-world retest. Next ask for the same route to be retried. If successful, collect location-free highway diagnostics to classify remaining expressway routing quality before further modifications. No HGV/FINAL.36 safety changes; AN15 remains paused.


## 2026-10-09 FINAL.46 owner-requested pause and complete handoff

No new feature phase was started. The owner explicitly requested a deliberate work pause plus a complete recoverable snapshot of progress and the current stopping point.

FINAL.46 production release has been verified: GitHub Pages version.json and Vercel route API version.json both return 2026.10.08-FINAL.46; Vercel latest known main-aligned deployment dpl_EKLbpJ4rgm7mDenWcxZ4KidAqcqU is READY for source SHA cadfc1ca5e5f65998dc5e5a54371ef7cdc9f7d20. Prior Vercel free daily quota blocker is cleared without billing changes.

Primary outstanding user-evidence checkpoint, not an assigned execution task: user previously experienced timeout before any route geometry could appear on the same highway-ON iPhone route, and has not yet confirmed whether FINAL.46 resolves it. Secondary motorway preference question (why Google Maps chooses highway where VENDRIVE may not) can be investigated only after a route is returned; FINAL.45 privacy-safe diagnostics are available for a successful route.

Earlier FINAL.40–44 improvements received broad "基本全部OK" feedback; FINAL.42 arrival-card task display received explicit OK. Do not falsely mark all individual device scenarios validated.

Full reproduction and safety policy are documented in the newest section of .ai/HANDOFF.md; .ai/STATE.json and .ai/LAST_RUN.json align. AN15 remains intentionally paused, no autonomous next phase or code work. The next action depends entirely on a new explicit owner instruction.


## FINAL.47 field UX PR validation — 2026-10-09

The owner confirmed FINAL.46's previously reported timeout resolved in real use and authorized focused operational improvements. Draft PR #204 implements destination-anchored unvisited nearby planned arrival cards, compact landscape sheets for all software-rotated fullscreen MAP dialogs, task-history per-machine completion drilldown, fullscreen-only numeric-ORS-step/verified motorway-transition cues, and fractional eased turn zoom. Existing HGV restrictions/FINAL.36 detour caps/max two IC attempts/warm 30 calls-min guard remain. No new navigation service calls; DB/schema and AN15 unchanged. Pre-edit immutable annotated safety tag backup-pre-FINAL47-FIELD-UX-20261009 -> e1ce4b4091a799629d563669c659d4d6eb6757a5. PR #204 tests: Truck/API/real Edge run 37909127571 PASS; Browser regression 37909127498 PASS. **Production merge, deployment and live checks pending; do not label FINAL.47 shipped until terminal.** After completion, remain stopped at AN15 intentional pause awaiting explicit owner instruction.


## FINAL.47 production release and owner stop — 2026-10-09

PR #204 merged `5e67667a3d85c83f11aea43605226f84ce6a5b44` after product gates `37909127571` (Truck route / API / real Edge 320/390 PASS) and `37909127498` (Browser regression PASS). Post-merge Browser regression `37909629725` PASS; Pages `37909629247` PASS; Vercel `dpl_Hjzu9pLUYeERc1Z7NFyDuHdLxMgD` READY at exact source SHA. Both public GitHub Pages and Vercel versions = `2026.10.09-FINAL.47`. Scope and invariants are recorded at end of HANDOFF.md. User confirmed FINAL.46 timeout OK; FINAL.47 real-device UI checks remain future evidence. Highway-ON route-choice accuracy independently outstanding. No further product work or AN15 progression is authorized without a new explicit owner instruction.


## FINAL.48 nav cue landscape adjustment and zoom preservation — 2026-10-09

Scoped owner maintenance: portrait HUD top-center stays; native/software-rotated fullscreen landscape HUD moves upper-left and shows a large maneuver arrow beside supported ORS-based text and distance. Preserved unmodified `navigationZoomTarget` and fractional zoom easing; tests explicitly verify zoom-in on approach and zoom-out after the last significant corner. No added route requests or HGV/FINAL.36/AN15 changes. Immutable safety tag `backup-pre-FINAL48-NAV-CUE-20261009-20261009` -> `23f59b5a2c4e28934eaef9c0a2519d492d675a13`. PR #207 product/test head `fd6d0fda80944518e6826f9242db5ee43af6bdd3` CI: Truck/Node/real Edge `37913947231` PASS; Browser `37913947189` PASS. Merge/live Pages/Vercel status **pending**, do not claim FINAL.48 in production yet.


## FINAL.48 verified production closeout and owner stop — 2026-10-09

PR #207 merged at `6a84a0139f74cee5c2118ad4c3eaaad996d4256b`, after final PR route/Node/Edge `37914210715` PASS and final PR browser `37914210633` PASS. Main browser `37914366529` PASS and GitHub Pages `37914365913` PASS. Vercel production `dpl_oapZwu7kCr8JQBBPVQaaHqvWisd1` READY at product SHA; both public version.json endpoints FINAL.48. Existing turn zoom-in and zoom-out was preserved and verified. Historical FINAL.48 PR-pending documentation is superseded by this checkpoint. Owner field visual validation is future evidence; no automatic AN15 restart or new development without a new owner instruction.


## FINAL.49 compact landscape HUD maintenance — 2026-10-09 (PR verified, production pending)

Owner screenshot shows FINAL.48 software-rotated navigation overlay extends too far into central map. Bound the landscape-only cue width to 224 CSS px and safe upper-left 8px, hide MAP・本日 in fullscreen landscape, preserve portrait and big maneuver arrow. Pre-edit annotated safety tag `backup-pre-FINAL49-COMPACT-CUE-20261009` at `5c2b3b26f625bc5b0912cf8b3704176a8182bd75`. PR #210 product/test `ba2a317fc31c838db138e8b2105397ddadb8daa0`: Truck/real Edge `37917405398` PASS and Browser `37917405381` PASS. **Production release pending**; AN15 intentionally paused.


## FINAL.49 production release / field handoff — 2026-10-09

PR #210 merged at `bc83dda66c4f0676872006aa356dd0fba5e25ce5`; final PR Truck/Node/Edge `37917628703` and Browser `37917628558` PASS; main Browser `37917777126` and Pages `37917776644` PASS. Vercel `dpl_37PEBYHwQKMzf5YkrsdjdQNS4WvZ` READY for exact main; public Pages/Vercel versions FINAL.49. Compact 224px landscape HUD and hidden landscape MAP label published; portrait and zoom/HGV unchanged. Owner field visual confirmation pending. No AN15 restart or speculative new phase.


## FINAL.50 HGV long-distance reliability and highway use — owner-directed maintenance (2026-10-09)

Owner's real-device field complaint on FINAL.49: long route API timeouts and prematurely exiting/not entering expressways. Code/root references documented at end of HANDOFF.md. Public ORS alternatives are restricted to 100km and `avoid_features:ferries` may cause dynamic routing limits; code previously requested 3 alternatives unconditionally. FINAL.50 limits alternative requests to under 55km direct, uses safe bounded HGV retries and proven non-ferry `waytype` for long/2004 fallback. Increases primary HGV provider allowance to 12s within server budget, avoids optional two IC probes when only <3s remains, raises motorway coverage target 55% -> 85%, expands OSM IC query count 80 -> 200, broadens bounded near-fast motorway selection while preserving global 8min/10km guard, HGV dimensions, 30/min warm quota and AN15 intentional pause. Pre-edit immutable safety tag `backup-pre-FINAL50-HGV-ROUTING-ROOT-CAUSE-20261009` -> `59662534ff65b49cab69ada64c99557e24736054`. PR #213 `233c775e6dc9383b40fbc00021d6c7a161a638ee`: Truck Node/API/real Edge `37920551366` PASS; Browser `37920551383` PASS. **Production pending; real owner route quality not yet evidenced**, needs exact failing pair and diagnostics.


## FINAL.50 production verification and field boundary — 2026-10-09

PR #213 merged `1eb762dc1ed4cc5f573f07a6894b77bd02296deb`; final PR Truck/Node/real Edge `37920822527` PASS, Browser `37920822721` PASS, main Browser `37920983030` PASS, Pages `37920982456` PASS. Vercel `dpl_4pQfJK7u7oGeLufkLikZ45k7Egwe` READY exact main; public frontend/backend FINAL.50 verified. Code mitigating ORS alternatives/dynamic distance caps and limited expressway search is deployed. **Real owner's long trip/IC quality is still unverified**, not equivalent to CI. Owner should supply approximate failed route start/destination and safe MAP 高速診断 if ongoing. AN15 pause and HGV/cost constraints unchanged. No further phase on its own.


## 2026-10-11 migration / next evidence intake (no new product phase)

FINAL.50 is already merged and live-verified, but not route-specific iPhone-confirmed. Owner has copied the private-safe `VENDRIVE 高速診断` and will PASTE IT at the START of a new chat; it has not been provided yet. First analyze that exact report, including its app version, routing decision, motorway usage and IC search counters, before seeking approximate route/IC location or considering further code changes. Historical PR #213 is merged/closed; do not treat it as pending work. This is a docs-only cross-chat handoff and does not change product priority, engine, DB/schema, costs, or the intentionally paused AN15 phase.

## FINAL.51 (2026-10-11) — HGV IC search after alternative timeout (release pending)

FINAL.50 received field report near DCM尾西店 → 飛島コンテナ confirmed alternative-timeout fallback with highway 0.0km and no IC exploration. Code `!baselineRetried` guard suppressed search. PR #217 fixes bounded retry gate and prioritizes simple HGV for medium direct trips >=25km; two synthetic regressions passed. Annotated safety tag `backup-pre-FINAL51-IC-RETRY-GATE-20261011` at old main; PR Node/API/real Edge `38104318588` PASS, Browser `38104318680` PASS at product head `ea92f3a9...`. Still awaiting merge/public FINAL.51 verification. Correct entry/exit IC and truck feasibility unverified in real ORS. AN15 intentionally paused.

## 2026-10-11 FINAL.51 release verified; user field boundary

PR #217 merged `5cc7c0b258af705c6996d6018e669a722b45a100`; final PR HGV Node/API/real Edge `38104482648` PASS and Browser `38104482589` PASS; postmerge Browser `38104563171` PASS, Pages `38104563073` PASS; Vercel production `dpl_Adv5Pnp5Q5b1K5bbBp1jF5eV6vrV` READY. Both live version endpoints reported `2026.10.11-FINAL.51`. Above release-pending note superseded. Real operator DCM尾西店→飛島コンテナ IC/motorway quality still requires new FINAL.51 field report; do not confuse mocked tests with real route success. AN15 remains intentionally paused.

## 2026-10-11 FINAL.52 public Overpass IC reliability — PR release pending

Owner's FINAL.51 field data for DCM尾西店→飛島コンテナ shows safe basic HGV selected but `provider-error` while loading IC nodes; no highway and zero candidate evaluation. FINAL.52 PR #220 addresses the IC data provider single point of failure with bounded and independent free backup, faster bbox query and original local radial filtering, plus source/HTTP/timeout sanitized diagnostics; HGV safety/quota/policy, AN15 pause unchanged. Safety tag `backup-pre-FINAL52-OVERPASS-RESILIENCE-20261011` at c6869522; code/test PR HGV Node/API/real Edge `38105181217` PASS, Browser `38105181191` PASS at dfa4806. Pending final PR doc-aligned gates/merge/public FINAL.52 verification. No real IC outcome verified; request a NEW owner diagnostic only after live release.

## FINAL.52 2026-10-11 released; field evidence pending

PR #220 merged `f6290b52858f5c41c33076ae0d6b78430d730358`, HGV/Node/API/real Edge `38105299934` PASS, PR Browser `38105299950` PASS, postmerge main Browser `38105375746` PASS and Pages `38105375057` PASS; Vercel dpl_6ZUy9Cu4U55nueU3AsG7GwaoZFKC READY exact main. Public frontend/backend both `2026.10.11-FINAL.52`. Prior PR pending state superseded. True motorway IC outcomes for DCM尾西店→飛島コンテナ require new safe parked/passenger operator diagnostic; no conclusion from synthetic provider tests. AN15 intentionally paused, no further product work without evidence.

## FINAL.53 2026-10-11 — Overpass identity, explicit refusal and cooldown (pending live release)

New owner FINAL.52 copied field report showed primary 406 and backup 429 while searching ICs, all IC candidates zero and motorway 0km. FINAL.53 PR #223 identifies VENDRIVE2 with a true HTTP UA, stops fallback on public operator 406/429, cools down instead of spamming, and deduplicates identical concurrent IC requests. Mocked gates Node/API/real Edge `38107598478` PASS and Browser `38107598454` PASS at product head d6f288e. Annotated safety tag backup-pre-FINAL53-OVERPASS-CLIENT-COMPLIANCE-20261011 to old main. Pending final-head docs CI, merge and public FRONTEND+API FINAL.53 checks. Next after release is the owner's NEW privacy-safe highway report for same corridor. 2t HGV/quotas, AN15 pause preserved.

## 2026-10-11 FINAL.53 public release verified — next safe operator field test

Previous FINAL.53 PR pending is superseded. PR #223 product merged `c3589d30ff2c6ae5dcd33cd65778ecc5f5348bdd`; final PR HGV/Node/API/real Edge `38107720855` PASS, PR Browser `38107720853` PASS, postmerge Browser `38107793467` PASS, Pages `38107792826` PASS, Vercel production dpl_GuK54BrgqsYCqHUP8gAgfhdW9WtJ READY exact product main; both public endpoints `2026.10.11-FINAL.53`. Next owner safely retests same DCM尾西店→飛島コンテナ route and shares a NEW location-free FINAL.53 highway diagnosis. Real safe highway IC route remains unproven. AN15 paused.

## 2026-10-11 FINAL.53 actual field data: offline IC proposal pending decision (Issue #225)

Owner reported same DCM尾西店→飛島コンテナ vicinity: baseline `driving-hgv` route available, motorway 0.0km, IC lookup primary timeout / backup HTTP500, zero IC candidate generation. Public Overpass availability remains runtime bottleneck despite FINAL.50-53 bounded fixes. Architecture **proposal only** in Issue #225: build versioned Chubu local OSM IC/entry-ramp catalog offline rather than runtime querying; respect correct exit/entry semantics and ODbL, validate resulting routes with original restricted HGV engine/quotas/detour/ferry rules. No FINAL.54 implementation/release authorized; AN15 remains paused. Do not request unchanged FINAL.53 report again.

## 2026-10-11 FINAL.54 Chubu offline IC source (approved; PR gates passed, release pending)

Owner approved static IC data for 一宮〜名古屋〜飛島 pilot after FINAL.53 primary timeout/backup HTTP500. Generated from pinned Geofabrik Chubu 2026-10-09 ODbL PBF with SHA256 3c654074f641466a5ee7be802be3e270f7521682fad67b29835a94b06442e150: 299 directional entrances, 298 directional exits, 51.9 KB ESM + metadata, source reproducible with manual GitHub Actions guarded workflow; snapshot expires after 120 days. Product PR #233 code/Node/API/real Edge 38137741378 and Browser 38137741373 PASS. Restricted HGV remains final route authority with old ferry/detour/quotas. Pending final docs HEAD gates/main merge/Pages/Vercel FINAL.54. Do not infer real safe motorway route until owner NEW FINAL.54 report. AN15 paused.

## 2026-10-11 FINAL.54 shipped, await owner same-route motorway diagnosis

Product PR #233 merged `6bd92036f9cc8439a1d7c359173dde17481387b8` after final Node/API/real Edge `38137934135` PASS, Browser `38137934150` PASS, main Browser `38138035028` PASS and GitHub Pages `38138034770` PASS. Vercel production dpl_EHKs8HDyjsuogURvphmFuNMj7S4h READY exact product main, public Pages and backend both FINAL.54. Target-area calls now use static sourced Chubu IC snapshot (299/298) with zero runtime Overpass, HGV only route verification. Real safe IC and motorway success remains unproven until owner NEW FINAL.54 report. Update snapshot within 120d, preserve ODbL source; AN15 remains paused.

## 2026-10-11 FINAL.54 field report received: eligibility gates are remaining blocker (Issue #235)

Live FINAL.54 already solved volatile IC sourcing: 244 local OSM nodes and zero external requests; 2 entry/exit pairs, 2 via HGV candidate routes with highway, but final eligibility 0 and selected motorway 0.0km. Both valid via candidates were excluded by time (baseline + min(8min,20%)) and/or distance (baseline + min(10km,30%)) limits. Exact failing dimension cannot be determined until diagnostic adds safe rounded rejection details. Propose FINAL.55 in Issue #235 **only** for source-free duration/distance gate reporting; cap relaxation/new ORS calls/highway forcing not approved. Preserve AN15 pause, OSM snapshots and registered 2t HGV.

## 2026-10-12 JST FINAL.55 approved diagnostic-only gate provenance

Owner approved Issue #235. PR #238 adds specific duration-only/distance-only/both route rejection counts, up to 2 anonymous candidate overages rounded upwards, threshold policy in copied diagnosis. Eligibility (baseline+min(8min,20%) and +min(10km,30%)), full HGV safety, ORS call count, ferry, free provider, OSM snapshot, and AN15 pause unchanged. Annotated safety tag on b6361548... confirmed. PR real Edge/Node/browser CI not yet observed; do not merge until PASS. Public is FINAL.54 pending true FINAL.55 deploy, then get NEW owner real corridor diagnosis.

## 2026-10-12 JST FINAL.55 deployed — HGV via-IC gate causes now exposed

PR #238 merged `f16ee87e6b4dbd1dc0fd416162ef5cff5adef095`; final PR Truck/Node/API/Edge `38157458757` and Browser `38157458791` PASS; main Browser `38157565052`, Pages `38157558531` PASS, Vercel READY `dpl_GTqKaCX8ozsSGhbztfWK4rnQpRNk` exact SHA; public frontend/backend both `2026.10.11-FINAL.55`. Final route eligibility remains exact previous +min(8min,20%) time, +min(10km,30%) distance. New privacy-safe diagnostic alone categorizes route rejection. Next is one human safe same-route FINAL.55 report; no further code or altered truck limits without evidence. AN15 paused.

## 2026-10-12 FINAL.56 route timeout diagnostics — PR validation pending

Owner authorized a narrow diagnostic implementation instead of speculative API retries or changing 2t truck routing. PR #241 instruments location-free client stages (GPS, HTTP request, response JSON, route validation), bounded server stages and elapsed times (baseline/optional IC), and logs only enum stages/timing on server failures. Failures now expose copyable evidence even when no route is returned. Privacy: no coordinates, address, vehicle measurements, API key, request payloads, or per-trip identifier in reports/logs. No additional provider calls or changes to 30/min, two via-IC attempts, 14.5s/20s budgets, HGV/ferry/detour rules, AN15 paused, DB/schema4. Annotated safety tag via Issue #240 at 7821291. **PR gates, merge and live release pending**; actual owner-specific timeout root cause still unknown.

## 2026-10-12 FINAL.56 production release — timeout diagnostic live, root cause still unknown

PR #241 merged `c219ec657cc8fd98672682ad51ecc8f14f78658a`, Node/API/real Edge `38213221433` PASS, Browser `38213221479` PASS, Vercel READY `dpl_FrMDiuEYrxM6MTrX2e7ynajkqvJU` exact merge, public Pages/backend version both `2026.10.12-FINAL.56`. Failed route reports now show sanitized GPS/request/body/validation stage, HTTP if known, server restricted HGV stage and bounded durations; success route report includes safe timing. No route-selection or ORS provider call changes. No real specific timeout measured; human-safe retest is the only remaining next evidence. AN15 remains paused.

## 2026-11-12 — FINAL.57 maintenance: monthly display with 28-day schedule

Approved product maintenance unrelated to intentionally paused AN15: existing visible/stored `1ヶ月に1回` keeps its name; actual visits recur after 28 days (4 weeks) since last visit, respecting selected weekdays. Shared scheduling automatically applies to Today/Tomorrow/detail and temporary cycle. No visit-data migration, no other cycle/route/provider/engine/DB changes. Version `2026.11.12-FINAL.57`. PR #244 new real browser gate + full Node/real Edge gates PASS `43164050934`, `43164050974`; immutable safety checkpoint Issue #243. **Product merge and live release pending at this checkpoint.**

## 2026-11-12 — FINAL.57 four-week monthly maintenance deployed

Previous pre-release checkpoint is superseded. PR #244 merged `ef048757437ede27300740f38fcccba5c5d0bd0b`, final Browser `43164397997` and Truck/Node/API/real Edge `43164397939` PASS, Vercel READY `dpl_BGnmBAVcwoVQUvVWfQLJkeaeDDWw` at exact merge, GitHub Pages + Vercel public versions both `2026.11.12-FINAL.57`. Display and stored `1ヶ月に1回` unchanged; internal 28-day rule live for pre-existing machines, selected weekdays and manual plans maintained. No DB/analytics/routing edits; AN15 still intentionally paused.

## 2026-11-12 — FINAL.58 delivered: independent on-demand deliveries

Owner-requested new **納品** tab is shipped separately from 自販機: site registry with management code and map pin, request-only date/product/quantity/unit/salePrice free-text notes (never money arithmetic or sums), explicit previous **completed** delivery cloning without mutating previous item/price history, durable complete/pending states, Today overdue carry, Tomorrow view, distinct map 📦 markers, truck HGV existing-safe route and end-day pending warning. No periodic recurrence; sites without an open request do not become automatic scheduled tasks. Browser gate covers full create/completion/copy/old-machine/reload lifecycle; real Edge covers pin picker/pin selection/HGV route. PR #247 product merge `fb7672f3647fef7d625856cb488a9b2b88d6f954`, Browser `43182652023` PASS, Truck Node/API/real Edge `43182651954` PASS, Vercel READY `dpl_FKphC7fGkZb3GysfPj6iiLMRCtBo` exact merge; public Pages + backend both `2026.11.12-FINAL.58` and delivery.js accessible. No change to upstream provider traffic or route limits; DB/schema4, AN15 pause and FINAL.57 monthly-28-day rule preserved. Production scope COMPLETE.

## 2026-11-13 — FINAL.59 maintenance complete: include deliveries in Today work counts

Owner-approved small maintenance release: Today total/done/remaining/progress/tooltip now includes nonrecurring delivery requests (each 1 item). Pending scheduled today or overdue and delivered on today's local date count once; future scheduled and prior-day completed do not. Mixed unit 件; completed delivery remains visible for the rest of Today, with immutability of historical delivery. New browser gate covers calculations and old machine counts. PR #250 merged `503fbb373e3738999308bae4fab9596987302785`; Browser `43345443648`, Truck/Node/API/real Edge `43345443656` PASS; Vercel READY `dpl_6ueBSBQ8rD3oHg2ygfW6WSgUDSRc`, public Pages/Vercel `2026.11.13-FINAL.59`. Monthly four-week schedule and other existing policies unchanged. COMPLETE.

## 2026-11-13 — FINAL.60 external navigation only (owner-driven replacement) — COMPLETE

Owner explicitly retired the app's internal restricted 2t HGV routing UX and chose **external Google Maps navigation only**. This OVERRIDES prior roadmap emphasis on improving the in-app route engine; do not autonomously revive route optimization, motorway/IC exploration, or route diagnostics. The app no longer loads the route client or makes route API requests, and its internal route panels, vehicle settings, motorway controls, route lines and cue UI are removed. Keep ordinary map, GPS, position/pin registration, deliveries, vending management, Today counters and local data untouched. Machines, delivery sites and offices open external Google Maps instead. External navigation cannot receive HGV vehicle dimensions/weight; a visible safety note warns drivers to follow local rules. The archived backend route handler and standalone module remain unused rather than being destructively removed. FINAL.60 PR #254 merge `ac23b7a6d9e09ce6aa312735716577d2aee49fae`; Browser `43357633388` PASS, real Edge map/external `43357633483` PASS; Vercel `dpl_CJAfXg4gmLdr682cqrobY1vvhzra` READY and Pages/API public `2026.11.13-FINAL.60` verified. No DB/schema migration; 28-day monthly rule and AN15 pause remain. COMPLETE.

## 2026-11-13 — FINAL.61 Today-card direct external navigation shipped

Owner-approved scoped UI maintenance: **本日** vending cards now have a direct 外部ナビ button; event bubbling and swipe-start guard ensure the normal machine details/left-complete/right-skip gestures remain. Today delivery rows (due/overdue and completed today) also offer direct external navigation, without affecting 編集/完了 or history. Existing coordinate/address Google Maps handoff reused, missing location handled with toast, Today shows warning that external Maps does not inherit registered 2t height/width/weight restrictions. No reactivation of retired internal route engine/API. [PR #258](https://github.com/tenta0604/VENDRIVE2/pull/258) merged `96c3d89d967011e616926877223fad8cccced09a`, Browser gate `43360425724`, Real Edge + MAP `43360425745` PASS; Vercel READY `dpl_EZRQkdenMuZWQUGwVkeYegm4b5w6`, both public Pages and backend `2026.11.13-FINAL.61`. No migration; existing visit/delivery data, FINAL.59 mixed Today counts, FINAL.57 monthly 28-day rule, AN15 pause preserved. COMPLETE.

## 2026-11-13 — FINAL.62 completed: remove seasonal temporary-visit cycle feature

Owner-directed simplification: remove 臨時期間設定 and 臨時訪問周期 from existing/new machine registration and all scheduling calculations. Use only regular per-machine cycle + weekdays, including 1ヶ月に1回=28 days. Distinct one-time manual 臨時訪問 and separate 24h オーダー **retained**. Old `temporaryVisitPeriods` and `temporaryVisitCycles` remain inert in local state/backups and are never overwritten by a normal machine edit; no conversion/purge, manual Tomorrow plan untouched. PR #261 product merge `1b46fc5fa3fff6be13bee19449269971a9a7fe7a`, Browser `43366680462`, Real Edge `43366680516` PASS, Vercel `dpl_5zGCtPp5XWF4LGXHygwKoH9PxUpn` READY exact product merge and both public versions `2026.11.13-FINAL.62`. No route/API/DB changes; existing external navigation, deliveries, mixed Today counter, monthly-28 rule, AN15 pause preserved. COMPLETE.

## 2026-11-13 — FINAL.63 owner-requested Today list simplification complete

納品 items (pending due/overdue plus completed today) now share the existing **本日の一覧** `#todayList` and normal swipe-card layout with vending stops; **本日の納品** separate block removed. Left swipe delivery completes & saves durable history; right swipe delivery is a no-op, avoiding a silent skip/cancellation. Vending left-complete/right-skip stays unchanged. Cards still include direct **外部ナビ**, and tap opens delivery-site details; completed-today stays visible/done in the shared progress count. Standard delivery tab retains edit/explicit completion/previous copy, price notes and history. Product PR #264 merged `8ea2ce01165001357a136d18cd2d66d43c3621b7`, Browser `43371125976`, real Edge `43371126154` PASS; Vercel READY `dpl_5VeTfEMQPjhJysJF1Ws6KYSonnUK`, public Pages/backend `2026.11.13-FINAL.63`. Version manifest synchronized to prevent unexpected refresh. No schema/migration/route/provider changes, monthly 28 days and paused AN15 unchanged. COMPLETE.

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
