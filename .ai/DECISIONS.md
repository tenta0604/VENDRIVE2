# VENDRIVE2 Canonical Decisions

This file records confirmed project decisions that must survive chat migration. Treat it as durable project memory, not as a scratchpad. Do not silently change a locked decision; change it only when the user explicitly changes product direction or when a later reviewed phase intentionally supersedes it.

## Source of truth and recovery

- `main` is the production and recovery authority.
- A chat transcript is temporary working context. Durable project state must be recoverable from GitHub without requiring a copied handoff prompt.
- Canonical recovery files are:
  1. `AGENTS.md` — operating and safety rules.
  2. `.ai/STATE.json` — current implementation state, active work, progress, blockers, and required user input.
  3. `AI_ROADMAP.md` — phase order and future development sequence.
  4. `.ai/LAST_RUN.json` — most recent completed operation, evidence, and next action.
  5. `.ai/DECISIONS.md` — locked product/architecture decisions.
  6. `.ai/WORKFLOW.md` — repeatable execution and recovery procedure.
- On a new chat, a short instruction such as `VENDRIVE続き` is sufficient. ChatGPT must fetch the latest `main`, read the canonical files above, verify consistency, and continue from repository state.
- When the current chat becomes long enough that continuity risk is increasing, ChatGPT must propose migration proactively. Before migration, update the canonical files so the next chat does not depend on the old transcript.
- Do not ask the user to write or manually maintain long handoff prompts, progress summaries, or Codex relay messages when connected tools can preserve the state directly.

## Repository and architecture

- Repository: `tenta0604/VENDRIVE2`.
- Production branch: `main`.
- The old `tenta0604/VENDRIVE` repository is historical reference only and must never be modified.
- Preserve the current direct HTML/JavaScript application architecture. Do not rewrite the app in React or add dependencies merely for convenience.
- Prefer minimal, phase-scoped changes over broad refactors.

## Execution ownership

- ChatGPT is the default lead and executor.
- Prefer ChatGPT + connected GitHub/Vercel/GitHub Actions/tools over asking the user to perform mechanical development work.
- Ask the user to act only for consent, credentials/security, production or user-data risk, factual real-world input unavailable to tools, physical/local interaction, or materially different UX/product judgment.
- Codex is an escalation path for work that genuinely benefits from its environment/capabilities, not a mandatory relay step.

## Git safety

- Before production-code edits for a phase, create an immutable annotated safety tag at the verified pre-edit `HEAD`.
- Never move/delete/overwrite an existing safety tag.
- No force push, rebase, history rewrite, destructive reset/restore/clean, or stash-based replacement workflow.
- Required gates must pass before production phase commit/push.
- Git `HEAD` / `origin/main` is the authority for revision identity; do not store the current commit SHA as self-referential state inside the same commit.

## Data and analytics safety

- Analytics layers remain separated as `RAW` → `COMPUTED` → `RECOMMENDATION`.
- Do not overwrite raw observations with computed values.
- Do not invent unknown values as zero or present estimates as measurements.
- Analytics/recommendations must not silently modify legacy schedules, visit cycles, weekdays, Today plan, or other operational state.
- Legacy write flow remains: proposal → user adoption → final confirmation → legacy write.
- Legacy storage (`vendrive2_v7_data`, `vendrive2_last_day`, legacy `VENDRIVE2_DB`) remains separate from Analytics storage.
- Current Analytics DB/schema version is 4 unless a later explicit migration phase changes it.
- Legacy backup storage remains separate from Analytics. The internal IndexedDB database `VENDRIVE2_DB` is version 2 as of FINAL only to guarantee the `snapshots` object store and repair previously created empty version-1 databases; `STORAGE_VERSION` and `BACKUP_FORMAT_VERSION` remain 1, and this does not change Analytics DB/schema version 4.

## OCR and report capture

- Supported report families are `sales`, `input`, `recovery`, and `input_recovery`.
- OCR is an input layer, not an automatic authority.
- Production OCR uses the Vercel relay and Google Gemini; provider credentials remain server-side and must never be embedded in GitHub Pages/client code.
- OCR output must remain structured. Do not retain or return raw OCR text, image bytes, base64/Data URLs, or credentials.
- Selecting an image does not upload it. Upload begins only from the explicit user OCR action.
- OCR candidates require human review. No automatic report confirmation, Analytics write, inventory movement, or legacy write may be introduced unless a later explicit phase authorizes it.
- Field-level review UI must be calibrated against real paper samples rather than guessed layouts.

## AN14B3B real-paper decisions and split

- `AN14B3B` is split at the real-world evidence boundary: `AN14B3B1` covers the sales journal; `AN14B3B2` covers input/recovery papers.
- Real samples have now confirmed four relevant physical forms: sales journal, standalone **投入確認**, standalone **回収品確認**, and a joined paper containing both input and recovery sections.
- Confirmed sales-journal concepts include report identity/header data, vendor/machine context, product code/name, price, sales quantity, total quantity, total amount, previous-clear/elapsed-period information, and sold-out information.
- Sales review supports human comparison/correction, visible quantity/amount consistency checks, and explicit paper approval before creating an Analytics draft.
- Input review follows the printed structure: header, counter rows (**売価・枝番・前回・今回・売上数**), card/cash/sales amounts, product input rows, and printed **投入合計**.
- Input review must check `今回 - 前回 = 売上数`, counter-derived sales amount, `カード + 現金 = 売上金額`, and product-row quantity total before approval.
- Recovery review preserves the printed **ケース** and **バラ** counts separately. Existing inventory/report movement continues to use the unit-equivalent `quantity` field.
- When recovery **ケース = 0**, unit-equivalent `quantity` must equal printed **バラ**. When **ケース > 0** and case size is not certain, VENDRIVE2 must not invent a conversion; human-reviewed unit-equivalent quantity is required before the report can become valid.
- Joined `input_recovery` uses the same calibrated input and recovery sections rather than a separate persistence path.
- All real-paper review remains draft-only after explicit paper comparison: no automatic report confirmation, inventory movement, image/raw-OCR retention, or legacy write.
- The immutable annotated pre-edit safety tag used for `AN14B3B1` is `backup-pre-AN14B3B-canonical-main-20260914`, targeting `c107298c3f08196de2ac97bc51d596aea403f310`.
- The immutable annotated pre-edit safety tag used for `AN14B3B2` is `backup-pre-AN14B3B2-20260915`, targeting `4b60c23d618c7995fcd7cb25bc0dbed20b0f35e2`.

## Current release boundary

- Latest completed product phase: `FINAL — Full Regression / Mobile / Backup / Release Gate`.
- Release app version is `2026.09.15-FINAL`; Analytics engine remains `AN14B3B2` with DB/schema version 4.
- The immutable annotated FINAL pre-edit Safety Tag is `backup-pre-FINAL-20260915`, targeting `1f0189c859c489355b5d0dc852fc470f56f5148f`.
- FINAL fixed two release blockers without expanding product scope: stale client APP_VERSION metadata and the legacy `VENDRIVE2_DB` snapshot-store initialization path that could prevent safe restore checkpoints.
- Full legacy, Analytics, OCR/review, schema 2/3/4 backup/restore, data-safety, and exact 320px/390px real Microsoft Edge regression passed.
- VENDRIVE2 is release-ready. No next product phase is active; any future product work must be explicitly scoped and safety-tagged before production edits.


## Post-FINAL.9 operational decisions

- Production app baseline is `2026.09.16-FINAL.9`; Analytics engine remains `AN14B3B2`, DB/schema remain 4.
- OCR review is no longer "draft-only forever": reviewed content still creates a draft first, but a second explicit user action may confirm it. Confirmed sales reports feed Analytics; confirmed input/recovery reports feed inventory/planning. There is still no automatic confirmation.
- Report capture is positioned directly below Today work progress.
- Visit completion warns when that vending machine has unfinished tasks. The warning is advisory and the user can explicitly continue.
- End-of-day warning is scoped to vending machines in today's active route target set and covers unfinished orders and task assignments; out-of-route machines do not count.
- Input-confirmation OCR prioritizes analysis-relevant product/quantity fields. Counter/payment detail is not required for the primary OCR extraction path.

## Vehicle inventory bootstrap decision

- Do not reconstruct past vehicle inventory history merely to initialize current stock.
- The preferred bootstrap is one physical stocktake of the vehicle, saved as an Analytics inventory baseline at that timestamp.
- Provide a dedicated stocktake UI with vending-machine-list-style product search by product name, product code, and maker.
- Case + loose-unit entry is allowed only with known case size for automatic conversion; unknown case size must not be invented.
- Unentered is not silently equivalent to zero. The UI must make "counted as zero" versus "not counted" explicit before final baseline confirmation.
- After baseline, confirmed inventory movements determine current stock. Future physical stocktakes correct drift through reconciliation/correction rather than rewriting raw movement history.

## Product intelligence decision for revenue analysis

- A single product category is insufficient for VENDRIVE2's revenue-growth objective.
- Product intelligence must support a broad family plus multiple structured attributes/tags so similarity can be evaluated at several levels.
- Coffee must be distinguishable beyond "coffee", including dimensions such as black/milked, sugar level, milk presence, volume band, container, temperature compatibility, price band, and brand/maker where known.
- Carbonated products must be distinguishable beyond "carbonated", including classes such as unsweetened sparkling water, cola, fruit soda, energy-style carbonation, and lactic carbonation, plus other relevant attributes such as flavor, sugar, volume, container, price band, and brand/maker.
- Attributes are family-specific and may be unknown. Do not invent missing product facts just to fill the taxonomy.
- When a product first appears, AI may propose a classification. The user should only need to confirm once or correct the wrong fields. Confirmed product intelligence becomes reusable master data.
- Classification exists to improve analysis: when one product falls, the engine should check whether sales rose in sufficiently similar products before treating the movement as true demand decline.
- Replacement recommendations should use similarity evidence rather than assuming all products within a broad family are interchangeable.

## Active visit / nearby decision direction

- GPS distance must never automatically set the currently visited vending machine.
- 100m proximity is only a candidate-discovery signal because adjacent vending machines can be very close and are serviced sequentially.
- The workflow should support one explicit active-work machine at a time.
- Switching active work to another machine requires confirmation while an existing machine is active.
- Active work should survive app reopen and clear automatically on visit completion.
- Preferred Today hierarchy is: WORK PROGRESS → report capture → compact active-work / nearby area → normal Today list.
- When no machine is active, nearby machines should be presented as compact distinct candidates; do not silently pick the nearest one as active.
- When a machine is active, keep a compact active-work card pinned near the top and avoid unnecessary duplicate presentation in the normal list.
- OCR identity should be cross-checked against the active machine. Matching identity is positive evidence; mismatch must warn before association.
- This is the current agreed design direction for the next implementation phase; do not regress to the earlier idea of treating the nearest ≤100m machine as automatically visiting.


## OCR reviewed-field correction decision

- A human correction made in OCR review is the authoritative value for that reviewed candidate; the stale OCR-read value must not silently replace it before draft creation.
- Vendor number, maker, report time, and other review identity fields must remain directly correctable even when OCR returned a non-empty value.
- Changing vendor number or maker must re-run vending-machine candidate matching before draft creation.
- A corrected identity may surface a vending-machine candidate, but it must never auto-link the machine. The existing explicit user linkage action remains required.
- For sales reports, malformed or missing required period data such as `previousClearAt`, report time, or elapsed hours must block draft creation in the review UI rather than failing only inside Analytics persistence.
- Full-editor changes must have an explicit apply/revalidation path back to the compact review, and draft creation must perform a final blocking-field revalidation.
- Re-rendering after a material correction may require the user to re-approve the paper comparison; preserving explicit human approval is more important than preserving a stale checked state.


## Finite verification decision

- Verification must be finite and declared before execution.
- Once every required gate for the current scope passes, stop. Do not create an additional reassurance loop.
- Re-run only gates affected by a real change to code, test methodology, deployment state, or another relevant precondition.
- A later real-device problem opens a new scoped maintenance phase; it does not justify extending a completed verification loop indefinitely.

## Sales-period continuity and visit closeout decision

- A sales journal is a period observation, not evidence that product was physically input or recovered. Only confirmed input/recovery paper may create those inventory movements.
- Before an OCR sales draft is created, and again before a sales report is confirmed, compare its `previousClearAt → occurredAt` interval with prior confirmed sales for the same maker/vendor. A materially overlapping interval must fail closed because it can represent a cumulative/reprinted journal and would otherwise double-count demand.
- Adjacent sales periods are valid. A small boundary tolerance may absorb minor clock/print noise, but it must not turn materially overlapping periods into valid independent observations.
- After a report is confirmed, the capture UI should explicitly ask whether to continue with related paper or end the visit instead of leaving the operator on a dead-end confirmed screen.
- “No input” and “no recovery” are explicit visit facts, not synthetic zero-quantity reports. Do not invent an input/recovery report merely to make visit completeness pass.
- A sales-only visit can be complete when the operator explicitly confirms both no input and no recovery. A visit with confirmed input can be complete when the operator explicitly confirms no recovery, and vice versa.
- Closing the capture UI without making those explicit choices may leave the Analytics visit incomplete; safety is preferred over silently assuming no work occurred.
- A later actual input/recovery report conflicts with an already confirmed corresponding “none” resolution until that resolution is explicitly cleared.

## OCR visit-flow continuity decision

- Compact OCR review rerenders must preserve the active mount callbacks/options. A human correction that causes rerender must not detach the reviewed candidate from its Analytics visit or remove the post-confirm continuation/closeout actions.
- Explicit OCR visit closeout may mark the corresponding legacy Today machine visited only when the Analytics/OCR visit has a trusted machine association and that machine is in Today's target set.
- OCR visit closeout must reuse the existing normal visit-completion workflow rather than bypassing it: unresolved tasks still get the standard task checklist, and an existing order still gets the standard order confirmation.
- Merely closing the OCR modal is not equivalent to completing the Today visit.
- If the linked machine cannot be trusted/resolved or is not a Today target, do not silently mark a legacy machine visited.

## Per-machine vehicle bring recommendation opt-in decision

- “車から持っていく本数の提案” is a per-machine explicit opt-in setting.
- The default is OFF. Existing/legacy machine records with no setting are OFF, and newly created machines start OFF.
- Only a machine whose setting is explicitly ON may produce machine bring-from-vehicle recommendations or contribute demand to the end-of-day next-workday vehicle-loading proposal.
- OFF affects only these vehicle bring/loading proposals. It must not suppress raw sales observations, demand forecasting, generic sales recommendations, visit planning, tasks, orders, OCR capture, or normal visit completion.
- Disabled machines are intentionally out of scope for the end-of-day loading proposal and must not be reported as missing/uncovered loading evidence.
- The setting remains proposal-only. Turning it ON never authorizes automatic inventory movement, route/schedule mutation, report confirmation, or machine linkage.

## Same-visit OCR identity continuity and automatic-read decision

- A confirmed/explicitly established visit machine identity is the continuity anchor for related sales, input, and recovery papers captured through “次の帳票を撮影”.
- Different paper types may retain different maker/vendor identities. A differing report `vendorKey` must not by itself split or reject the visit when report and visit resolve to the same trusted `machineId`.
- If a continued report has no machineId but the open visit already has a trusted machineId, persistence may inherit that machineId for the report. This is visit continuity, not creation of a new durable vendor→machine mapping.
- Vendor mismatch remains fail-closed when no trusted same-machine context exists. Machine mismatch remains fail-closed whenever report and visit identify different machines.
- Human corrections to report maker/vendor remain authoritative for that report and must not be overwritten merely to make visit continuity pass.
- Selecting/capturing a valid report image should immediately start OCR when the secure adapter is available. Do not require a separate initial “読み取る” tap.
- The OCR action button is retry-only on the normal workflow: hide it while automatic OCR is available/running/successful, and expose “もう一度読み取る” only after OCR failure or when the adapter is unavailable.
- Automatic OCR start does not change the human-review boundary: draft creation still requires explicit paper approval, and formal report confirmation remains explicit.

## FINAL.21 field-workflow simplification decision

- The field workflow no longer exposes report-photo/OCR capture. The Today screen must not show a 帳票撮影 button or report-capture entry point.
- The field workflow no longer exposes the Analysis tab/page. This supersedes earlier user-facing analysis/OCR workflow decisions, but does not require destructive deletion of historical Analytics data or code.
- Preserve historical Analytics storage and DB/schema compatibility so existing data is not silently destroyed and rollback remains possible.
- A manually saved next-workday plan is operational intent, not a preview-only list. When its date becomes Today, its additions and exclusions must be materialized into the existing daily force/skip mechanism.
- Apply that saved plan once per target date, including when FINAL.21 first loads after an older build already wrote the current-day marker.
- Urgent orders remain an operational safety override and must still appear in Today even if they were not included in the saved manual next-workday plan.
- The simplification does not otherwise change task, order, visit-completion, route, inventory, Analytics engine, DB, schema, or learned-numeric promotion behavior.

## FINAL.22 task targeting and percentage-completion decision

- The five remaining top navigation tabs must consume the full row; do not leave an unused Analysis-sized slot after the Analysis tab was withdrawn.
- Task creation must preserve the existing all-manufacturer / one-manufacturer targeting flow and additionally support direct selection of exactly one vending machine.
- Single-machine task selection must be searchable by the same practical machine identity fields used elsewhere (name, address, management code/id, maker).
- Every task has an automatic-completion threshold from 1% through 100%.
- New tasks default to 100%. Legacy tasks with no threshold also default to 100% so previous "all targeted machines must complete" behavior is preserved.
- Existing active tasks must allow threshold changes from Task Detail.
- A task auto-completes when completed target count / current target count is greater than or equal to the configured threshold. Use exact ratio comparison rather than rounded display percentage.
- Task cards/details/history should show completion progress and the configured threshold so partial rollout tasks such as 70% deployments remain understandable.
- Changing task targeting continues to use the existing explicit add/remove flow. Single-machine tasks that are later expanded may become custom individual-target tasks.
- This feature does not change visit completion, order handling, Analytics engine, DB/schema, inventory semantics, or numeric learning behavior.

## FINAL.23 arbitrary task-selection decision

- The task target mode must not constrain explicit machine targeting to exactly one vending machine.
- The two creation modes are manufacturer-based targeting and 選択型 targeting.
- 選択型 allows any non-zero number of arbitrary vending machines to be chosen individually by search, regardless of maker.
- The creation UI must show the current number/list of selected machines and allow a machine to be removed before the task is saved.
- Existing all-manufacturer and one-manufacturer targeting remains available and unchanged.
- FINAL.22 single-machine tasks and other custom individual target sets migrate to 選択型 while preserving their existing targetMachineIds.
- If a manufacturer-based task's target set is manually changed in Task Detail, the resulting task becomes 選択型 because its actual scope is now an explicit machine set.
- The 1–100% automatic completion threshold remains independent of target mode and continues to use exact completed-target / total-target ratio.
- This change does not alter visit completion, order handling, task-per-machine completion facts, Analytics engine, DB/schema, inventory semantics, or numeric learning behavior.


## 2026-10-06 approved truck-route display decision (unreleased)

- Provide road-following internal route geometry using explicit 2t vehicle conditions from the first release. Do not ship a car-only first version.
- Require confirmed actual height/width/length and gross vehicle weight; 2t denotes payload class rather than the routing weight. Optional axle load remains unset when unknown.
- Preserve external Google navigation as a separate action. It does not inherit the truck profile.
- Scope is route geometry, existing GPS tracking, distance/estimated time and manual recalculation/end. No voice guidance, speculative multi-stop optimization or visit/schedule mutation.
- Use the free Standard ORS key through a server relay; no paid-plan purchase/upgrade is authorized. Candidate routes cannot guarantee all local restrictions.
- This work is not a released FINAL.24. Validation draft PR #145 has passed real Edge 320px/390px and existing browser regression gates; all production versions and the completed intelligence phase remain unchanged. Activation still requires the ORS key, actual vehicle facts, an actual provider-route preview test, and explicit production merge/release approval. See .ai/pending/TRUCK_ROUTING.md and .ai/pending/TRUCK_ROUTE_EVIDENCE.json for exact evidence and the resume point.

- The user prefers resuming this work in ordinary GPT. The archived patch/evidence on main remains the continuity source, while draft PR #145 holds the browser-verified implementation. Passing validation is not permission to merge or release production code.

## 2026-10-06 — Truck route live-provider validation
- Final clean validation head: `61e801185fe0d1bc2a60a4b4f157d3e274e713af`; draft PR #145 remains unmerged.
- Preview routing must use same-deployment `/api/route`; GitHub Pages production continues to use `https://vendrive2-ocr-relay.vercel.app/api/route`.
- The API may accept the existing explicit allowed origins plus an exact same-origin request; do not broaden this to arbitrary Vercel origins.
- Real provider gate passed through the Vercel Preview secret with validation-only vehicle values: length 5.57m, width 1.88m, height 2.38m, gross weight 6.095t, axle load unset, avoid tolls true. Returned driving-hgv LineString: 2133m, 181.4s, 46 coordinates.
- These vehicle values are test evidence only. Never hard-code them as product defaults; each user must enter their own actual vehicle profile.
- The temporary smoke probe was removed; final clean Preview is READY and the probe path returns 404.
- Production ORS secret targeting, merge, deployment and live verification require explicit production release approval.

## 2026-10-06 — FINAL.24 truck-route production release
- User explicitly approved production release after the live-provider gate passed.
- Release app version is `2026.10.06-FINAL.24`; Analytics engine remains `AN14B3B5`, DB/schema remain 4.
- PR #145 merged to main at `e8ca88c9ebdea05ffa464ad22fd986a0172cb395` after final release-head gates passed (browser run 37471603824; truck-route run 37471603821).
- `ORS_API_KEY` remains a Vercel sensitive secret targeted to Preview + Production. Its value was never decrypted, copied into Git, or exposed to the client.
- Vercel production deployment `dpl_H7tAaYtGc5uLahaaRK7yhN37CYdq` is READY. Live GitHub Pages reports FINAL.24 and contains the truck vehicle/routing UI.
- Vehicle dimensions/weight are user-specific configuration. The validation values 5.57m length / 1.88m width / 2.38m height / 6.095t gross weight must never become application defaults.
- Existing external Google navigation remains separate and does not inherit HGV profile. Road signs and local restrictions remain authoritative over route candidates.

## 2026-10-06 — FINAL.25 route guidance display
- Release version is `2026.10.06-FINAL.25`; Analytics engine remains `AN14B3B5`, DB/schema remain 4.
- User-requested road styling is deterministic from ORS extra info: `waycategory` bit 1 means `highway=motorway` or `highway=motorway_link` and is drawn orange (`#f97316`); other route sections are blue (`#2563eb`). This is road class, not a guess from geometry or speed.
- Current-position direction uses a finite browser Geolocation `heading` first. When unavailable, a bearing is inferred only after at least 4m of meaningful movement. If neither yields a new direction, the last reliable heading may remain visible.
- Current-position display motion is visual interpolation only. It does not rewrite stored route geometry or invent GPS measurements. When an existing display position is available, fixes with accuracy worse than 100m do not move the visual marker; the raw runtime GPS fix is still retained for existing position handling.
- The route-follow map pan is animated together with the marker when follow mode is ON.
- Vehicle dimensions/weight remain user-specific. No validation vehicle dimensions are product defaults.
- PR #147 merged at `c8c5908a576c449b2832f226c622534a0a08ddc1`. Final validation head `f3f78564bd985ab264cd9d04b8e868c650ed190a` passed truck-route run 37478095863 and browser regression run 37478095852; main push regression 37478367744 and Pages deployment 37478364850 also passed.
- Real ORS Preview verification confirmed `extra_info: ["waycategory"]` is accepted and returned sanitized category spans. The known-good validation route returned 2133m / 181.4s / 46 coordinates / category value 0. Motorway bit-1 rendering was separately exercised in real Edge with a controlled fixture.
- Pre-edit safety used the explicit user-approved one-phase exception: never-modified backup branch `backup-pre-FINAL25-route-heading-20261006` at `398d1d9bd93b37092c6e780a0d0fe2445d8168b2`. Do not move or repurpose that branch.

## 2026-10-06 — FINAL.26 validated route-mode and orientation decisions
- The reported all-blue route did not reveal a broken motorway bit classifier. Real ORS `driving-hgv` verification from Nagoya IC to Komaki IC returned category spans containing values 1 and 3; both include `waycategory` motorway bit 1. Keep `(category & 1) === 1` as the motorway classifier.
- Preserve the user's saved `avoidTolls` preference. Do not silently disable `有料道路を避ける` merely to produce orange sections. When avoidance is ON, an all-blue route may be the correct result.
- Route UI must state both whether the returned route actually contains a motorway section (`高速区間あり/なし`) and whether toll avoidance is active (`有料道路回避中/使用可`). Vehicle settings must explicitly explain that toll avoidance can prevent expressway use.
- Non-MAP mobile UI is portrait-first. Use Screen Orientation portrait lock when the browser permits it, but do not rely on that API alone; when a touch device is physically landscape and MAP is not active, show an in-app portrait guard with a direct MAP action.
- MAP is the sole landscape-capable operational page. It has an app-managed full-viewport mode that works without native Fullscreen API support. When native fullscreen and Screen Orientation landscape lock are available, use them opportunistically; failure must not break the fallback.
- Annotated safety tag: `backup-pre-FINAL26-MAP-ORIENTATION-20261006` -> `b51ffe064e22e7096e74324578ff0f88ff9d300d`.
- PR #150 validation head `9ee560e71f986cb7ab1275b46e9760a4d88d77be` passed truck-route run 37483742121 and browser regression run 37483742234. Vercel Preview `dpl_8KbaaM2BWvSGUMqE6MUsZKyf3AHg` is READY. Production release requires explicit approval.

## 2026-10-06 — FINAL.26 production merge, Pages pending
- User explicitly approved production release.
- PR #150 merged to main at `efd6ab30c6ac4937ff2cec482cbac450127ee75f` after the latest-main integration head `991957c85f63948ae3a1ca4bb8975419bce0126a` passed truck-route run 37486967621 and browser regression run 37486967417.
- Main push browser regression run 37487130052 passed.
- Vercel production deployment `dpl_Ctz1iykQeqkf7idiDF9rCFQuBV4N` is READY for the merge SHA.
- Live GitHub Pages still returned FINAL.25 at the first post-merge check, so FINAL.26 is not considered fully closed until Pages reports FINAL.26 and the new UI is visible.

## 2026-10-06 — FINAL.26 production release complete
- User explicitly approved production release.
- PR #150 merged at `efd6ab30c6ac4937ff2cec482cbac450127ee75f` after latest-main integration head `991957c85f63948ae3a1ca4bb8975419bce0126a` passed truck-route run 37486967621 and browser regression run 37486967417.
- Main push browser regression run 37487130052 passed.
- Vercel production deployment `dpl_Ctz1iykQeqkf7idiDF9rCFQuBV4N` is READY. The later documentation deployment `dpl_3fEQkdY4Hacr6LKzeDk4ypv7UV3z` is also READY with unchanged runtime code.
- GitHub Pages run 37487664235 completed successfully and the live version endpoint reports `2026.10.06-FINAL.26`.
- Live page verification confirms the portrait guard, MAP-only landscape guidance, ⛶ full-screen control, general/highway color legend, route footnote and toll-avoidance explanation are present.
- FINAL.26 closes the current routing/orientation maintenance phase. Return to AN15 real-evidence accumulation unless new field evidence opens another bounded maintenance scope.

## 2026-10-07 — FINAL.27 route red color and fullscreen PIN fix
- Operational route colors are now explicit: ordinary road spans are blue `#2563eb`; spans whose ORS `waycategory` contains Highway bit 1 or Tollways bit 2 are red `#dc2626`.
- This supersedes the earlier orange motorway-only presentation. The prior orange implementation was a direct mismatch with the requested red distinction.
- Tollway-only spans are highlighted red as well because ORS represents Highway and Tollways as independent bit fields and Japanese toll/high-speed routing can contain either or both. The UI labels the red class `高速・有料道路` rather than pretending every red span is strictly an OSM motorway.
- Fullscreen MAP is app-managed full-viewport mode. Do not rely on putting only `#map` into native Fullscreen, because PIN-triggered modal UI lives outside the map element.
- While MAP fullscreen is active, open modals must remain above the map (modal z-index 25000 vs map 15000) and machine PIN wrappers remain pointer-interactive.
- Real Edge validation must include fullscreen -> actual machine PIN click -> visible machine detail modal; a synthetic event dispatch is not sufficient.
- Safety tag `backup-pre-FINAL27-ROUTE-COLOR-FULLSCREEN-PINS-20261006` points to pre-edit main `fb57b9bf4c58f825af83c6417f67521f28e262db`.
- PR #152 merged at `db781de00bf684e4fab0f4ba0aea7efbb9d67b1c`; final validation head `dba1dac3c888c9acae074d0932d69bb47d5d7b1e` passed 14/14 Node tests, real Edge 320/390 and all existing regressions. Production Vercel `dpl_AxpA47bQjVqAk5K38ipVL8p6aVAy` and Pages run 37492638028 passed; live version is FINAL.27.

## 2026-10-07 — FINAL.28 routing asset cache fix
- Root cause of the repeated all-blue symptom: the app release changed but the external `truck-routing.js` URL kept the old fixed query `?v=2026.10.06-TRUCK-ROUTE`. This allowed a newer HTML draw implementation to run with an older cached routeSections implementation.
- In the failing mixed-version combination, the HTML expects `section.highlight` while the older routing module does not provide it; all spans therefore fall through to blue. This failure mode is deterministic and is now covered by regression evidence.
- `truck-routing.js` must use the same release version as `version.json`/APP_VERSION whenever its semantics change. FINAL.28 uses `?v=2026.10.07-FINAL.28` and exports `assetVersion='2026.10.07-FINAL.28'`.
- Real Edge route gates must assert that the HTML script query, runtime routing `assetVersion`, and `version.json` all match.
- Route rendering remains defensive: red priority is true when `highlight === true || motorway === true || tollway === true`. This preserves known motorway/tollway coloring if a legacy section object is ever encountered.
- Safety tag `backup-pre-FINAL28-ROUTING-ASSET-CACHE-20261006` -> `3a510603de037c09dba04ae36c93d6c8a5938a7d`.
- PR #154 merged at `676e2e12debe529f620895b3c5911d855ef14768`; validation head `5726577560c1eec81d5cb1de2639d1aff8295bbe` passed 15/15 Node tests, Edge 320/390 and all existing regressions. Production Vercel `dpl_F1zukXiJkKwxfKDgwjUBRqzusFAy`, main regression 37495337396 and Pages 37495335651 passed; live version is FINAL.28.

## 2026-10-07 — FINAL.29 dedicated ORS tollways classification
- FINAL.28 field evidence `高速・有料区間なし` means the remaining all-blue report is not explained by route paint or asset cache alone; the client received no priority classification from the data it was given.
- The production relay must request both ORS `waycategory` and dedicated `tollways` extra information for HGV routes.
- Red priority is true when waycategory contains Highway bit 1, waycategory contains Tollways bit 2, or dedicated tollways extra is 1. Ordinary spans remain blue.
- Dedicated extras may have different span boundaries. Merge classification edge-by-edge across the route geometry rather than assuming the two span arrays align.
- Do not use ORS `waytype=1` as a red fallback: the official bucket includes primary, primary_link, motorway, motorway_link, trunk and trunk_link, so using it would incorrectly color many ordinary major roads red.
- Real provider evidence in Preview confirmed dedicated `tollways` is returned for `driving-hgv`: Nagoya IC → Komaki IC returned `[1,0]` values and three tollway spans.
- Safety tag `backup-pre-FINAL29-TOLLWAYS-EXTRA-20261006` -> `99c49c38ff6f37d7e95d3353d52e3ea489daa6de`.
- PR #156 final clean head `90c4a487a6d68b418029e4e9377e0bea177e1de3` passed 16/16 Node tests, Edge 320/390 run 37499628848 and browser regression run 37499628758. Clean Preview `dpl_2rKPYSXETn64FteYT8hM85rUsoUL` is READY; temporary provider probe is removed.

## 2026-10-07 — FINAL.29 production release complete
- PR #156 merged at `e24d82fc10a53614493e041cdba29715b303963e` after clean validation head `90c4a487a6d68b418029e4e9377e0bea177e1de3` passed 16/16 Node tests, Edge 320/390 run 37499628848, and browser regression run 37499628758.
- Vercel production deployment `dpl_6PyUsLB4QQEnyfjWkWG5kRu3VTqv` is READY. Main push browser regression run 37500262557 passed and GitHub Pages run 37500261666 completed successfully.
- Live version is `2026.10.07-FINAL.29`; the public routing asset also reports FINAL.29 and contains dedicated tollways classification logic.
- The production relay remains server-side and secure; unsupported GET returns 405. Real provider POST behavior was already verified in Preview with the exact same route code and Preview secret.
- If the operator's exact field route still reports `高速・有料区間なし`, do not add broader guesses such as `waytype=1`; obtain exact route endpoints and inspect upstream OSM/ORS data for that route.
- FINAL.29 closes the current routing-color maintenance scope and returns to AN15 real-evidence accumulation.

## 2026-10-07 — FINAL.30 MAP highway mode
- Highway use is an operator route-mode preference, not a vehicle dimension. The existing persisted `routeVehicle.avoidTolls` field remains the compatibility storage, but both UI surfaces present the mode positively as highway ON/OFF.
- MAP contains a compact `高速 ON/OFF` control in the existing tool stack. It must not create a separate conflicting preference.
- ON means `avoidTolls=false`: ORS HGV requests use `preference='fastest'`, allow highways/tollways, and still avoid ferries.
- OFF means `avoidTolls=true`: ORS explicitly avoids `highways`, `tollways`, and ferries.
- Changing the MAP toggle while a destination route exists must persist first, cancel stale in-flight/geometry state, and immediately recalculate using the new mode.
- Vehicle settings use the same mode with positive wording `高速道路を使う`; checked=ON. Existing stored values remain compatible by inversion of `avoidTolls` only at presentation.
- Real provider evidence for the same test route: ON returned motorway+tollway and four red sections; OFF returned neither motorway nor tollway and zero red sections.
- Safety tag `backup-pre-FINAL30-HIGHWAY-MAP-TOGGLE-20261006` -> `5d1727f653c5b5d3b41e547654ea5cc95fa247d8`.
- PR #158 clean validation head `180ddcf056fd1ce44f2ef32fb93ee86b8e282076` passed 17/17 Node tests, Edge 320/390 run 37502908710 and browser regression run 37502908758. Clean Preview `dpl_DSXZYZZW5PV6wcWHTd2oXYT5WL5B` is READY and the temporary probe is removed.

## 2026-10-07 — FINAL.30 production release complete
- PR #158 merged at `5ba067cac0bd660d5908a5848716d591190453a8` after clean validation head `180ddcf056fd1ce44f2ef32fb93ee86b8e282076` passed 17/17 Node tests, Edge 320/390 run 37502908710, and browser regression run 37502908758.
- Real ORS Preview comparison on the same route verified the routing control itself: ON returned motorway+tollway with four red sections; OFF returned neither motorway nor tollway and zero red sections.
- Vercel production `dpl_4EUA1J2Qp8ZsderuHTYoodSzNSN7` is READY. Main browser regression run 37503368121 and Pages run 37503366758 passed. Live version and routing asset are FINAL.30.
- FINAL.30 closes the highway-mode maintenance scope and returns to AN15 real-evidence accumulation.

## 2026-10-07 — FINAL.31 highway candidate preference
- Highway ON means prefer a route that actually contains expressway evidence, not merely permit expressways.
- The public ORS API has no direct driving-hgv prefer-highway weighting, so ON requests `alternative_routes={target_count:3,share_factor:0.85,weight_factor:1.8}` on the fastest HGV calculation.
- Candidate selection order is: motorway evidence first, then tollway-only evidence, then the normal optimal route only when no highway/toll candidate exists. Within the same class, choose lower duration then lower distance.
- Highway OFF does not request alternatives and continues to avoid highways, tollways and ferries.
- Invalid optional alternatives may be ignored, but the primary provider route must validate fail-closed; never fall back to car routing or straight-line geometry.
- The existing compact MAP toggle remains the operator control and keeps the same persisted preference. Vehicle dimensions/weight restrictions remain applied to every candidate by ORS.
- Safety tag `backup-pre-FINAL31-HIGHWAY-CANDIDATE-PREFERENCE-20261006` -> `7620d348633f0de547110facc8c1de5073af4a6a`.
- PR #160 clean validation head `9b9341deb58241ce79b698c9e5ea6cb98a9e4224` passed 19/19 Node tests, Edge 320/390 run 37536273305 and browser regression run 37536273218. Real Preview deployment `dpl_9F5T9oumpJUfdeELGW39bdKRRe3B` confirmed three ORS HGV alternatives; clean Preview `dpl_6v1R5UBYRSuxw5utwiSDX6vXswaL` is READY and the temporary probe is removed.

## 2026-10-07 — FINAL.31 production release complete
- PR #160 merged at `00d8f0398680af4411a59fe393ceb43b5671a766` after clean validation head `9b9341deb58241ce79b698c9e5ea6cb98a9e4224` passed 19/19 Node tests, Edge 320/390 run 37536273305, and browser regression run 37536273218.
- Real ORS Preview confirmed `alternative_routes` on `driving-hgv`: Nagoya IC → Komaki IC returned three candidate features, all carrying motorway+tollway evidence.
- Vercel production `dpl_2N4u6GfxFjYzg8ewB5zFLRgDvTJm` is READY. Main browser regression run 37536656828 and Pages run 37536654747 passed. Live version and routing asset are FINAL.31.
- Highway ON now means actual candidate preference: motorway > tollway-only > ordinary optimal fallback. If no motorway/toll candidate is returned, do not fabricate a highway route or bypass HGV restrictions.
- FINAL.31 closes the current highway-selection maintenance scope and returns to AN15 real-evidence accumulation.

## 2026-10-07 — FINAL.32 natural expressway preference and live route progress
- Highway ON should prefer meaningful expressway usage, not merely the presence of any motorway/toll segment.
- Rank eligible ORS HGV alternatives by actual priority-road distance first, then motorway distance, then duration/distance. The alternative search uses `target_count=3`, `share_factor=0.95`, `weight_factor=2.0`.
- Do not select an expressway route just to maximize red line. A candidate is eligible only within +35% travel time capped at +15 minutes and +50% route distance capped at +20 km versus ORS primary.
- Route progress is display-only state: raw route geometry remains intact internally while the rendered line starts at the nearest accepted progress point. Already-travelled line disappears progressively.
- Navigation progress must be monotonic; do not jump backwards because of a later GPS fix.
- GPS fixes worse than 50m accuracy do not change route progress or off-route counters.
- Auto reroute requires three consecutive accurate fixes beyond the adaptive 60–100m remaining-route threshold, excludes positions within 100m of destination, and has a 30-second cooldown. Recalculation uses the current GPS position and the same HGV/highway setting.
- If auto reroute fails, keep the previous route visible; never replace it with car routing or straight-line fallback.
- Real provider evidence through FINAL.32 route handler: Nagoya IC → Komaki IC selected `expressway-distance-preferred` with motorway 16,818m / tollway 16,654m / route 27,027.6m.
- Safety tag `backup-pre-FINAL32-NAV-PROGRESS-REROUTE-20261006` -> `d059ed2740ead98bd315e7fe7ad41ceb8bc04b17`.
- PR #162 clean validation head `75832390bfd0d4c2c5995121dc11597d35e4d524` passed 22/22 Node tests, Edge 320/390 run 37539563883 and browser regression run 37539563945. Clean Preview `dpl_9wcgk6rMFy8NL1QKRxEXGZBFs6Kw` is READY; temporary smoke endpoint is removed.

## 2026-10-07 — FINAL.32 production release complete
- PR #162 merged at `2188bee148f3c6e93b817dd0fe1b5acccb366f2f` after clean validation head `75832390bfd0d4c2c5995121dc11597d35e4d524` passed 22/22 Node tests, Edge 320/390 run 37539563883, and browser regression run 37539563945.
- Real ORS through the production route handler selected `expressway-distance-preferred` for Nagoya IC → Komaki IC with motorway 16,818m, tollway 16,654m, route 27,027.6m and duration 1,669.1s. Additional invalid HGV validation routes failed closed with 422.
- Vercel production `dpl_AprtKGD6qT8f573vrGTYwhXGtfx1` is READY. Main browser regression run 37539937999 and Pages run 37539936859 passed. Live version and routing asset are FINAL.32.
- Travelled route geometry is display-clipped only; raw route geometry remains intact for route matching and safety. Sustained off-route rerouting never falls back to car/straight-line guidance.
- FINAL.32 closes the current navigation/highway maintenance scope and returns to AN15 real-evidence accumulation.

## 2026-10-07 — FINAL.33 arrival visit and MAP rotation decisions
- Arrival authority is an accurate GPS fix: accuracy must be <=50m and straight-line distance to the active destination must be <=100m. Arrival ends the active in-app route before any further progress/reroute logic.
- Arrival visit handling is one card at a time. Show the unvisited destination first, then other unvisited machines on today's active plan within 100m of the arrival position.
- Arrival card left swipe means visit complete and MUST use the existing task-confirmation and order-confirmation flow. Do not create an arrival-only bypass.
- Arrival card right swipe means today's visit skip. The standard Today list uses the same right-swipe skip; left swipe remains visit complete.
- Already visited machines are not included in the arrival deck. Nearby non-destination machines are eligible only when they are on today's current visit plan and within 100m.
- The old blocking landscape portrait guard is withdrawn. Normal pages and normal MAP remain portrait-width, the app requests portrait orientation when the platform supports it, and the manifest declares portrait preference.
- Fullscreen MAP is the only surface with a manual orientation-view control. The fullscreen-only 🔄 button software-rotates the MAP 90 degrees; this is specifically the fallback for iPhone/other rotation-lock cases where Web APIs cannot override OS orientation lock.
- Software rotation must keep the full MAP viewport filled and preserve machine PIN interaction plus modal visibility above the MAP.
- Safety tag: `backup-pre-FINAL33-ARRIVAL-CARDS-MAP-ROTATION-20261007` -> `42e9d4565e64a90abec6933d5b8d958e2e461983`.

## 2026-10-07 — FINAL.33 production release complete
- PR #164 merged to `main` at `1e0c68b2829349a2d30ba93e0414b6194ceedc0b`.
- Final PR Truck route / Edge run `37610172801` and Browser regression run `37610172731` passed.
- Main Browser regression run `37610334284` and GitHub Pages run `37610333585` passed.
- Vercel production deployment `dpl_B7PYTGPGRCNHE56dG68uPtx8voPq` is READY for the exact merge SHA.
- Live public version and routing asset report `2026.10.07-FINAL.33`; public UI exposes `🔄` plus left-complete/right-skip Today guidance.
- FINAL.33 is closed. Return to the intentionally paused AN15 evidence/promotion gate unless new field evidence opens a new bounded maintenance scope.

## 2026-10-07 — FINAL.34 rotated gesture decisions
- CSS software rotation alone is not sufficient for interactive MAP dragging. While `mapFullscreen + mapSoftRotated` is active, native Leaflet dragging must be disabled and pointer deltas remapped by 90 degrees before pan.
- Normal/unrotated MAP keeps native Leaflet dragging.
- Interactive MAP controls, machine PINs and form controls must remain outside the custom rotated-drag capture path.
- Arrival visit UI follows the MAP software orientation only while `mapFullscreen + mapSoftRotated` is active. It remains normal portrait orientation otherwise.
- In rotated arrival mode, visible left/right swipe semantics remain unchanged: left = complete, right = skip. The pointer axis is remapped rather than changing product semantics.
- Task and order confirmation logic remains the existing authority after an arrival-card complete gesture.
- Safety tag: `backup-pre-FINAL34-ROTATED-MAP-GESTURE-ARRIVAL-CARD-20261007` -> `aa23bca23109dfb549dd7d84fe14c912e26b6c51`.

## 2026-10-07 — FINAL.34 production release complete
- PR #166 merged to `main` at `4914b905a02b74969ce5d7a199fa68424fe5d6cb`.
- Final PR Truck route / Edge run `37612820361` and Browser regression run `37612820358` passed.
- Main Browser regression run `37612956449` and GitHub Pages run `37612955809` passed.
- Vercel production deployment `dpl_ETa4iD6suyBsosBnaXJRXb2BkxLp` is READY for the exact merge SHA.
- Live public version and routing asset report `2026.10.07-FINAL.34`.
- FINAL.34 is closed. Return to the intentionally paused AN15 evidence/promotion gate unless new field evidence opens a new bounded maintenance scope.

## 2026-10-07 — FINAL.35 rotated machine-detail decision
- A machine detail opened from a MAP PIN follows the MAP software orientation only while `mapFullscreen + mapSoftRotated` is active.
- Outside that exact mode, machine detail remains portrait.
- Use the same centered 90-degree sheet presentation established for the rotated arrival sheet; do not rotate every modal globally.
- Existing machine-detail actions, route controls, task/order flows, PIN interaction and FINAL.34 rotated drag/swipe behavior must remain unchanged.
- Safety tag: `backup-pre-FINAL35-ROTATED-MACHINE-CARD-20261007` -> `f5294949edca2783f45e7abbe3232b8249d70ced`.

## 2026-10-07 — FINAL.35 production release complete
- PR #168 merged to `main` at `0be90de6a25b779819a14ccf09b03718a9c44490`.
- Final PR Truck route / Edge run `37614817452` and Browser regression run `37614817466` passed.
- Main Browser regression run `37614981166` and GitHub Pages run `37614979975` passed.
- Vercel production deployment `dpl_9Zp3oos5JnPKHxvabRnubrhThjcU` is READY for the exact merge SHA.
- Live public version and routing asset report `2026.10.07-FINAL.35`.
- FINAL.35 is closed. Return to the intentionally paused AN15 evidence/promotion gate unless new field evidence opens a new bounded maintenance scope.

## 2026-10-07 — FINAL.36 route sanity decisions
- Non-highway route detours are treated independently from expressway preference; do not assume every detour is caused by highway ranking.
- Initial routing must not use a cached GPS position older than 5 seconds or worse than 50m accuracy. If the cache is not good enough, request a fresh high-accuracy fix with `maximumAge=0`; reject >50m for route origin.
- Sustained off-route automatic rerouting keeps the existing three-fix trigger but uses the median of the three accurate fixes as the recalculation origin rather than trusting the final single sample.
- If an automatic replacement route is an extreme distance detour relative to the remaining existing route plus reconnect distance, keep the old route and tell the operator rather than silently replacing it.
- Routing stays `driving-hgv`; registered height/width/length/weight/axleload restrictions remain authoritative. Never fix detours by falling back to car routing or straight-line guidance.
- ORS base weighting changes from `fastest` to `recommended` to reduce pure travel-time detours while retaining HGV restrictions.
- Highway ON alternative generation uses `target_count=3, share_factor=0.85, weight_factor=1.6` to seek more distinct alternatives without permitting the broad FINAL.32 detour envelope.
- Highway ON candidate admissibility is tightened to +20% travel time capped at +8 minutes and +30% distance capped at +10km versus ORS primary. Expressway distance is maximized only inside a near-fast subset (within +10% / +2min and +15% / +3km of the fastest eligible highway candidate).
- Ordinary route geometry is fluorescent cyan `#00e5ff` over a dark `#0b132b` casing; motorway/toll remains red over the same casing.
- Safety tag: `backup-pre-FINAL36-ROUTE-SANITY-VISIBILITY-20261007` -> `beb9325938954a7fa8afec8a559d4b58ee5b44d6`.

## 2026-10-07 — FINAL.36 production release complete
- PR #170 merged to `main` at `c68a6a283cac5074916bd40a9ae0fb814d1eb9cb`.
- Final PR Truck route / API / Edge run `37630470134` and Browser regression run `37630470259` passed.
- Main Browser regression run `37630690705` and GitHub Pages run `37630688603` passed.
- Vercel production deployment `dpl_9q64prYCtNWhUysBRtRs5hGy2gzr` is READY for the exact merge SHA.
- Live public version and routing asset report `2026.10.07-FINAL.36`.
- FINAL.36 is closed. Remaining route-quality anomalies require exact field-route evidence; do not weaken HGV safety globally.
- Return to the intentionally paused AN15 evidence/promotion gate unless new field evidence opens a bounded maintenance scope.

## 2026-10-07 — FINAL.37 active highway search decisions
- Highway ON must not rely solely on ORS alternative-route generation when field evidence shows a usable motorway route can be omitted entirely.
- Normal ORS driving-hgv alternatives remain the first pass. Active IC discovery is triggered only when route distance is meaningful and the best normal candidate's motorway use is below the bounded target.
- Active discovery uses OpenStreetMap `highway=motorway_junction` nodes via a bounded Overpass request around origin/destination.
- Build at most two plausible entry/exit IC pairs. Extra routes use ordered ORS waypoints origin -> entry IC -> exit IC -> destination.
- Every extra route MUST stay `driving-hgv` and carry the same registered vehicle height/width/length/weight/axleload restrictions. Ferries remain avoided.
- Active IC routes are candidates, never mandatory. FINAL.36 maximum time/distance detour bounds and near-fast expressway ranking remain authoritative.
- If Overpass is unavailable, no plausible IC pair exists, an extra ORS request fails, or the via route lacks meaningful motorway use, keep the normal HGV route.
- Overpass discovery is deferred until normal alternatives are known to be insufficient and cached only briefly per warm instance.
- At most two extra ORS route calls are allowed per route request; baseline and extra route calls share the 30/minute warm-instance upstream route-call guard.
- No car or straight-line fallback is permitted.
- Safety tag: `backup-pre-FINAL37-ACTIVE-HIGHWAY-IC-SEARCH-20261007` -> `77b7b437469e8100f94661fb4f5707acd1320e13`.

## 2026-10-07 — FINAL.37 production release complete
- PR #172 merged to `main` at `04ce9033731bb52a49c9d0dc636b46e7826f3a82`.
- Final PR Truck route / API / Edge run `37636733086` and Browser regression run `37636733333` passed.
- Main Browser regression run `37636924246` and GitHub Pages run `37636923395` passed.
- Vercel production deployment `dpl_58RHPeSbzBG3urLD54WrMYsCtCTo` is READY for the exact merge SHA.
- Live public version and routing asset report `2026.10.07-FINAL.37`; public UI describes active nearby-IC HGV highway search.
- FINAL.37 is closed. The next evidence is real-device retest of the previously failing highway case; do not weaken HGV safety globally without an exact failing route.
- Return to the intentionally paused AN15 evidence/promotion gate unless new field evidence opens a bounded maintenance scope.

## 2026-10-07 — FINAL.38 highway adoption/fullscreen decisions
- FINAL.37 field evidence proved that generating via-IC HGV candidates is insufficient if final ranking filters them through the old near-fast +2 minute window.
- When highway ON active-IC candidates pass the existing global detour caps (+20% duration capped at +8min; +30% distance capped at +10km), prefer the active IC candidate with the strongest meaningful motorway use. Do not reapply the old near-fast +2min filter to those active candidates.
- Normal/non-active ORS alternatives continue using the near-fast ranking rule.
- Active IC search should continue until normal motorway usage is materially sufficient: target 55% of primary route distance, capped at 18km.
- A generated via-IC candidate must have at least 1.5km motorway and at least 15% of the primary route distance as motorway.
- Fullscreen and software-rotation viewport changes must preserve the active route. After Leaflet `invalidateSize`, explicitly redraw the route after both early and late viewport-settle delays.
- Browser/Edge regression must directly assert route visibility before fullscreen, after fullscreen, and after software rotation.
- HGV restrictions, provider caps, global detour caps, and the no-car/no-straight-line policy remain unchanged.
- Safety tag: `backup-pre-FINAL38-HIGHWAY-ADOPTION-FULLSCREEN-ROUTE-20261007` -> `84effdd4fc616f8c4c8e9b508cd5c673d5e92dfd`.

## 2026-10-07 — FINAL.38 production release complete
- PR #174 merged to `main` at `f1987f5f2c73c0c642d36ce72959836233c885e1`.
- Final PR Truck route / API / Edge run `37640151684` and Browser regression run `37640151587` passed.
- Main Browser regression run `37640387020` and GitHub Pages run `37640385887` passed.
- Vercel production deployment `dpl_6j227M7n3db77s3hfFACap9M7XyM` is READY for the exact merge SHA.
- Live public version and routing asset report `2026.10.07-FINAL.38`.
- FINAL.38 is closed. The next evidence is real-device retest of the previously failing highway route and fullscreen route persistence.
- Return to the intentionally paused AN15 evidence/promotion gate unless new field evidence opens a bounded maintenance scope.

## 2026-10-08 — FINAL.39 route robustness decisions
- Fullscreen route correctness means visible geometry, not merely DOM path persistence. After fullscreen/software-rotation viewport settle, refit the remaining active route into the visible MAP unless follow-current-position mode is active.
- Route client timeout must exceed the bounded server critical path. Use a 20s client route budget; run OSM junction discovery in parallel with baseline ORS; cap Overpass at 2.8s and via-IC ORS at 5.5s.
- Long-distance highway discovery must not stop after a fixed 18km motorway amount. Scale target to 55% of primary route up to 45km.
- Long-distance endpoint IC discovery may use radius up to 25km, per-end access up to 25km, and combined prefilter up to 35km.
- These are candidate-discovery bounds only. FINAL.36 final route safety caps remain authoritative: +20% duration capped at +8min and +30% distance capped at +10km.
- Preserve exact registered HGV restrictions, maximum two active via-route candidates, 30 route-call/min warm guard, and no car/straight-line fallback.
- Browser/Edge regression must assert active route overlap with the visible MAP rectangle before fullscreen, after fullscreen, and after software rotation.
- Safety tag: `backup-pre-FINAL39-ROUTE-ROBUSTNESS-20261007` -> `170289c08866bf6120df46d5c9545ed22e3a9b35`.

## 2026-10-08 — FINAL.39 production release complete
- PR #177 merged to `main` at `6b843d988fddba509cedcd590c6fe71ba1afd6db`.
- Final PR Truck route/API/Edge run `37643816604` and Browser regression run `37643816472` passed.
- Main Browser regression run `37644030491` and GitHub Pages run `37644029832` passed.
- Vercel production deployment `dpl_7Brq9TY4PciGB65jAQoLWi1rNwm4` is READY for the exact merge SHA.
- Live public version and routing asset report `2026.10.08-FINAL.39`.
- FINAL.39 is closed. Next evidence is the same real-device long-route/highway, timeout, and iPhone fullscreen cases.
- Return to the intentionally paused AN15 evidence/promotion gate unless new field evidence opens a bounded maintenance scope.


## 2026-10-08 — FINAL.40 fullscreen routing and highway-corridor decisions

- Treat the new iPhone evidence as fullscreen-specific when the same long route succeeds in normal MAP but times out when started from fullscreen MAP. Do not explain it away as generic long-distance latency.
- Starting a route while MAP is already active must not re-click the MAP tab or trigger an unnecessary full `renderMap()`.
- While route acquisition is busy, fullscreen viewport-settle work may invalidate Leaflet size but must not redraw/refit the active route until the request has completed.
- The 20-second client timeout is a route network/body-acquisition budget. Once the response body has been received, local parsing/drawing/fitting must not be able to trip that network timeout.
- Highway ON may use JCT transitions chosen naturally by ORS between the selected entry and exit ICs. VENDRIVE should improve which bounded IC corridors are probed rather than attempting to hard-code JCT sequences.
- Keep the maximum of two active via-IC ORS candidates. When possible, use one balanced access pair plus one geographically distinct corridor so both probes are not spent on the same nearby motorway cluster.
- For long routes, the motorway-sufficiency discovery target may scale to 80km. This changes only whether active highway discovery continues; it does not loosen final route acceptance.
- FINAL.36 final caps remain authoritative: duration primary + min(20%, 8 minutes), distance primary + min(30%, 10km).
- Keep `driving-hgv`, exact registered vehicle height/width/length/weight/optional axleload, ferry avoidance, the warm 30 route-call/minute guard, and no car/straight-line fallback.
- Safety tag: `backup-pre-FINAL40-IOS-FULLSCREEN-HIGHWAY-JCT-20261007` -> `9541bd9d1d8242ec880f87315ae4fcf05052b006`.


## 2026-10-08 — FINAL.40 production release complete

- FINAL.40 product PR #180 merged to `main` at `7f58726df3ed7a69820013f94f78e80d914f32f6`.
- PR #180 Truck route readiness / API / real Edge run `37699925874` and Browser regression run `37699925873` passed.
- Follow-up PR #179 merged at `1aefd847ffc38945d305e80c560fe1e9f8b2a714`; compared with the product merge, the effective delta is test-only (`tests/run-truck-route-gates.mjs`).
- The final follow-up Truck route readiness run `37709837666` passed.
- Main Browser regression `37700422796` passed on the identical FINAL.40 product tree.
- Current-main GitHub Pages run `37709999513` passed.
- Vercel production deployment `dpl_H6MTgzUTv4z72HQSERcJcgBdRY8H` is READY for Git SHA `1aefd847ffc38945d305e80c560fe1e9f8b2a714`.
- Public `version.json` and public routing asset report `2026.10.08-FINAL.40`.
- FINAL.40 implementation/release is closed. The remaining evidence is the exact iPhone field retest of fullscreen route acquisition and the long-distance highway/JCT route.
- Automated PASS must not be treated as real-device confirmation.
- If the field issue persists, instrument the exact failing case before changing route thresholds or iOS viewport behavior again.
- AN15 learned numeric promotion remains intentionally paused; OCR/Analysis remains withdrawn.


## 2026-10-08 — FINAL.41 directional reroute and turn zoom decisions

- Direction must affect only sustained off-route automatic rerouting. Initial search and manual recalculation remain direction-agnostic.
- Use a start-bearing constraint only when travel direction evidence is reliable. Accurate raw GPS heading while moving is preferred; otherwise use an accurate movement vector; otherwise omit the bearing and reroute normally.
- ORS bearing requests must set `optimized=false`; routing remains `driving-hgv` with exact registered vehicle restrictions.
- Use a 60-degree start-bearing deviation so the reroute favors the current travel direction without over-constraining road snapping.
- Turn-aware zoom is active only while MAP current-position follow is ON.
- Detect significant upcoming bends from existing route geometry; do not increase ORS response size or add a turn-instruction dependency just for zoom.
- Zoom target is cruise 16, then 17/18/19 as the next significant bend enters 260m/120m/50m, moving by at most one zoom level per GPS update.
- Keep FINAL.40 highway/JCT discovery, FINAL.36 detour limits, upstream-call guards, and no-car/no-straight-line fallback unchanged.
- Safety tag: `backup-pre-FINAL41-DIRECTIONAL-REROUTE-TURN-ZOOM-20261008` -> `695eaa74716446f3e1f147be226d46521b7747a8`.


## 2026-10-08 — FINAL.41 production release complete

- PR #183 merged to `main` at `b8427d859afe0c9cc05d26f55859022c41c11037`.
- Final PR Truck route readiness / API / real Edge run `37720662646` and Browser regression run `37720662617` passed.
- Main Browser regression `37720926478` and GitHub Pages `37720925836` passed.
- Vercel production deployment `dpl_7sUicoU7Pbk1TtejLZWBKGwefmNa` is READY for the exact merge SHA.
- Public `version.json` and routing asset report `2026.10.08-FINAL.41`.
- FINAL.41 implementation/release is closed. The remaining evidence is real-device confirmation of direction-aware automatic reroute and turn-aware MAP follow zoom.
- Automated PASS must not be treated as real-device confirmation.
- AN15 learned numeric promotion remains intentionally paused and OCR/Analysis remains withdrawn.


## 2026-10-08 — FINAL.42 arrival-card work-detail decisions

- Arrival cards must render work details independently from Today-list card decoration.
- “All tasks” on the live arrival card means every active incomplete task currently assigned to that arriving machine; completed task history is not mixed into the visit-action card.
- Pending order display on the arrival card includes type, subtype, full detail text, and current remaining/deadline state.
- Visit completion semantics are unchanged: only tasks explicitly checked in the confirmation modal are marked complete.
- FINAL.42 makes no routing/HGV/highway/JCT/directional-reroute/turn-zoom behavior changes.
- Safety tag: `backup-pre-FINAL42-ARRIVAL-WORK-DETAILS-20261008` -> `1a84a1c5830d39b715990753fc327a059eaa7f1f`.

## 2026-10-08 — FINAL.42 production release complete

- PR #186 merged to `main` at `55f304892fcb626a73a755c4a8e0129272da91c7`.
- PR Truck route readiness `37723986337` and Browser regression `37723986287` passed.
- Main Browser regression `37724083359` and GitHub Pages `37724082816` passed.
- Vercel production deployment `dpl_8RTReXLPWn2fLGWLCAQhNNM25xCR` is READY for the exact merge SHA.
- Public `version.json` and routing asset report `2026.10.08-FINAL.42`.
- FINAL.42 implementation/release is closed. Remaining evidence is real-device confirmation of arrival-card order/task display.
- AN15 learned numeric promotion remains intentionally paused and OCR/Analysis remains withdrawn.


## 2026-10-08 — FINAL.43 office internal-route decisions

- Office navigation is an internal VENDRIVE HGV destination, not a vending-machine visit target.
- Office list row/button and office MAP pin both start the internal `driving-hgv` route.
- Office destination validity must resolve against `state.offices`; vending-machine destinations continue resolving against `state.machines`.
- Office arrival ends the route but must not open machine visit/task/order arrival workflows.
- Keep the explicit external-navigation action in the active route panel as an optional secondary path.
- Do not alter registered HGV restrictions, highway/JCT selection, direction-aware reroute, turn-aware zoom, provider-call guards, or FINAL.36 final detour caps.
- Safety tag: `backup-pre-FINAL43-OFFICE-INTERNAL-HGV-ROUTE-20261008` -> `af8f34f363b25ea1885df22adc35dc6b01ac3ec0`.

## 2026-10-08 — FINAL.43 production release complete

- PR #189 merged to `main` at `e648323947019745e507015f61ddb0b464163f43`.
- PR Truck route readiness `37730660379` and Browser regression `37730661344` passed.
- Main Browser regression `37730783341` and GitHub Pages `37730782368` passed.
- Vercel production deployment `dpl_9HEPeoR4Cd8QLSb5GuA1FuHn7HWM` is READY for the exact merge SHA.
- Public Pages and Vercel version endpoints report `2026.10.08-FINAL.43`.
- FINAL.42 arrival-card task display is now user-confirmed OK; FINAL.42 order-detail display plus FINAL.40/41 field checks remain pending.
- FINAL.43 implementation/release is closed. Remaining evidence is real-device confirmation of office internal routing and office-arrival behavior.
- AN15 learned numeric promotion remains intentionally paused and OCR/Analysis remains withdrawn.


## 2026-10-08 — FINAL.44 task-gauge decisions

- Task progress gauges scale against each task's configured auto-completion threshold instead of always using 100% actual completion as the visual full-scale target.
- The displayed numeric completion percentage remains the actual completion percentage.
- Task auto-completion threshold semantics and persistence remain unchanged.
- The same threshold-relative gauge scale is used on the task card and task detail.
- FINAL.44 does not change routing, HGV, highway/JCT, direction-aware reroute, or turn-aware zoom behavior.
- Safety tag: `backup-pre-FINAL44-TASK-THRESHOLD-GAUGE-20261008` -> `712f89119ce14ed62cb028cbaafdb46e2c730f64`.

## 2026-10-08 — FINAL.44 production release complete

- PR #192 merged to `main` at `afcbf0b639959fa6c3d80bf202021f060d487593`.
- PR Truck route readiness `37733253158` and Browser regression `37733253132` passed.
- Main Browser regression `37733379642` and GitHub Pages `37733378870` passed.
- Vercel production deployment `dpl_6aoh9uco7ahAzzr53MtxV6Y9Egqw` is READY for the exact merge SHA.
- Public Pages and Vercel version endpoints report `2026.10.08-FINAL.44`.
- FINAL.44 implementation/release is closed. Remaining evidence is real-device visual confirmation of threshold-relative task gauges.
- AN15 learned numeric promotion remains intentionally paused and OCR/Analysis remains withdrawn.


## 2026-10-08 — FINAL.45 highway diagnosis decisions and release

- The user's confirmed remaining navigation defect is highway ON selecting surface roads on a route where Google Maps selects expressway; recent other features are basically OK.
- Do not presume the cause is ORS, Overpass IC discovery, pair selection, or FINAL.36 final rejection before a field diagnostic.
- Expose copyable, privacy-safe diagnostics only; no raw coordinates, destinations, truck parameters or provider secrets.
- Expand existing IC search diagnostic counters without increasing any provider request counts or changing how routes are selected.
- Preserve `driving-hgv`, registered restrictions, the maximum of two via-IC active candidates, warm 30/min guard, FINAL.36 time and distance detour limits, highway OFF avoidance, and no car/straight-line fallback.
- Safety tag: `backup-pre-FINAL45-HIGHWAY-DIAGNOSTICS-20261008` -> `f6c5052d0def10a5f64ab842395bcbab04f5a7ec`.
- PR #196 product merge: `da376f589387144774c7d7e8dc6eb6f024a919b9`; Truck route/real Edge `37751032915` PASS; PR Browser `37751032983` PASS; main Browser `37751257933` PASS; Pages `37751256803` PASS; Vercel `dpl_Dhk2ZmXDw748B9UfdcxvREmKuf8M` READY for merge SHA.
- Public Pages and Vercel versions: `2026.10.08-FINAL.45`.
- Release is complete; exact next evidence is one copied real-device highway diagnosis. Do not mark the expressway-selection mismatch resolved.


## 2026-10-08 — FINAL.46 timeout and deployment-blocker decisions

User corrected the highway issue: route request times out before anything renders. Prioritize getting a safe HGV base route rendered before evaluating motorway preference or requesting FINAL.45 route diagnostics.

Limit upstream timeout to fetch headers AND full JSON body. Cap optional IC searches to remaining server budget; return valid base route if optional IC exploration is too slow.

Preserve driving-hgv, registered vehicle dimensions, max two via-IC ORS requests, 30/minute warm-call guard, FINAL.36 detour caps and no car/straight-line fallback.

Safety tag backup-pre-FINAL46-HGV-TIMEOUT-BOUNDS-20261008 -> be83e6c8aee36caa114dc8926425bff81555d305. Product PR #199 merged c2307edf38c1e1256c3eaa125e86d8e9fd461edc; PR route 37754575289 PASS, PR Browser 37754575245 PASS, main Browser 37754745261 PASS, Pages 37754744610 PASS.

Vercel production API cannot deploy right now: HTTP 402 api-deployments-free-per-day (>100/day), retryAfter 86400. Current Pages FINAL.46 / Vercel API FINAL.45. Treat as TECHNICAL_BLOCKER and do NOT claim the timeout fix is live. No billing/plan changes without user approval.

After quota resets, make one exact-main Vercel production deploy and verify live backend FINAL.46; only then request iPhone retest. AN15 paused.


## 2026-10-09 — FINAL.46 API deployment complete, field retest outstanding

The prior Vercel HTTP 402 api-deployments-free-per-day blocker has been resolved: exact-main deployment dpl_4hqEhQPKHQJUHgY3io8XCKj4Bpum became READY for main SHA 8155695040e877614081a927aa39d7cfe534da35. No upgrade/billing change occurred.

Public GitHub Pages and Vercel version.json both show FINAL.46. Mark only deployment/release as complete; do NOT claim the user’s route no longer times out until the exact iPhone route has been retested.

Maintain exact driving-hgv restrictions, registered dimensions, 2 extra via-IC probes maximum, warm 30/min guard, FINAL.36 detour limits, and AN15 pause. If the route now renders but avoids motorways, use the sanitized FINAL.45 highway diagnostic before any further code changes.


## 2026-10-09 — owner-requested FINAL.46 pause/handoff boundary

Owner deliberately selected a project pause after successful FINAL.46 frontend/backend public release, with detailed GitHub-based continuity and a status-only reusable chat prompt. This documentation-only operation advances no product phase and authorizes no speculative development.

On future status/handoff requests: fresh-read main plus AGENTS.md, STATE, HANDOFF, ROADMAP, LAST_RUN, DECISIONS and WORKFLOW, report precisely that FINAL.46 is live, the same-route device timeout is unverified, motorway route-quality issue remains a secondary question, and wait for further instructions.

On a future explicit troubleshooting request, first check the exact previously timed-out route on-device (safely parked/passenger). Do not infer successful field fix from completed CI and deployments. Only after a route is returned may the location-free highway diagnostics help classify IC/ORS selection failures.

Preserve driving-hgv with registered restrictions, max two via-IC probes, warm 30 calls/min, FINAL.36 both detour caps, no passenger-car or straight-line fallback, and deliberate AN15 pause. No changes to billing, versions, database, or schema for the handoff.


## 2026-10-09 — FINAL.46 field confirmation and FINAL.47 scoped UX decisions

- Owner confirmed that the previously reported FINAL.46 route timeout was OK in actual use. Treat timeout as owner-reported resolved, not as an invitation to change HGV routing or as proof that highway choice is optimized.
- Owner authorized a bounded FINAL.47 update for nearby arrival cards, landscape dialogs, task history and fullscreen visual guidance/zoom; AN15 is still independently paused.
- Arrival neighborhood means other unvisited machines belonging to today's visit plan within 100 meters of the destination machine's registered point. Determine neighbors from that destination point, not the potentially offset arrival GPS point. Keep destination first and action semantics unchanged.
- During software-rotated fullscreen MAP, dialogs and confirmations must rotate consistently; prefer a moderately compact sheet that preserves legibility and allows overflow for long content instead of tiny text.
- Task history must expose the actual per-machine completed/pending distinction, including partial threshold completion; do not mark all target machines done when a parent task completes at a threshold below 100%. Preserve old history and state without destructive migration.
- Fullscreen route cues are display-only, sourced from ORS maneuver indices and known motorway-category boundaries. No voice, provider calls beyond existing requests, invented road names, unsupported turns or relaxed truck limits. Zoom may use fractional easing without altering GPS/re-route safety.
- Pre-edit annotated tag backup-pre-FINAL47-FIELD-UX-20261009 -> e1ce4b4091a799629d563669c659d4d6eb6757a5; PR #204 validation route/Edge 37909127571 and browser 37909127498 passed. Production release not yet asserted at this PR checkpoint.


## 2026-10-09 — FINAL.47 release and stop boundary

FINAL.47 PR #204 merged at `5e67667a3d85c83f11aea43605226f84ce6a5b44`; route/Edge `37909127571`, PR Browser `37909127498`, main Browser `37909629725`, Pages `37909629247` PASS. Vercel production deployment `dpl_Hjzu9pLUYeERc1Z7NFyDuHdLxMgD` READY for the exact merge. Both public versions show `2026.10.09-FINAL.47`. Earlier FINAL.47 PR-pending statements are historical, superseded by this release. The user had confirmed the old timeout OK; new FINAL.47 UX has not been individually field-certified. Preserve all HGV/FINAL.36/ORS limits, keep AN15 intentionally paused, and stop until owner explicitly authorizes new work.


## 2026-10-09 — FINAL.48 upper-left fullscreen landscape cue and prominent arrow

Owner explicitly chose to preserve portrait HUD location, move the HUD to upper-left only in landscape (native and MAP software-rotated), and add large directional arrows to existing trusted step/highway-category guidance. This is a visual change; no increase to provider call volume or HGV routing changes. Existing follow-mode automatic turn zoom-in and post-turn zoom-out were confirmed by new unit and real Edge tests, not replaced. Pre-edit immutable annotated tag `backup-pre-FINAL48-NAV-CUE-20261009-20261009` at `23f59b5a2c4e28934eaef9c0a2519d492d675a13`; PR #207 Node/Edge `37913947231` PASS and browser `37913947189` PASS, production not yet verified as of this PR record. AN15 stays paused.


## 2026-10-09 — FINAL.48 product release complete, no automatic continuation

FINAL.48 PR #207 merged `6a84a0139f74cee5c2118ad4c3eaaad996d4256b`; final PR real Edge/Node `37914210715`, PR Browser `37914210633`, main Browser `37914366529`, and Pages `37914365913` all PASS. Vercel READY deployment `dpl_oapZwu7kCr8JQBBPVQaaHqvWisd1` matches the merge SHA. Both public version endpoints serve `2026.10.09-FINAL.48`. The earlier PR-pending note is historical. Stop this scope; user iPhone visual confirmation remains pending; AN15 remains intentionally paused, and highway route-choice accuracy remains independent future evidence.


## 2026-10-09 — FINAL.49 owner iPhone screenshot: compact nav cue

Owner rejected the FINAL.48 landscape guidance panel width because it intruded far into central map. Lock the replacement: native and software-rotated landscape fullscreen cue should hug the safe upper-left and be much shorter (cap 224 CSS px, safe-edge 8px); landscape MAP・本日 tag may be hidden; large navigation arrow/text/distance stay. Portrait HUD location is unchanged and the portrait MAP tag remains. No additional navigation provider calls, route/zoom algorithm, HGV/DB/schema/AN15 scope. Pre-edit safety tag `backup-pre-FINAL49-COMPACT-CUE-20261009` -> `5c2b3b26f625bc5b0912cf8b3704176a8182bd75`, PR #210 first corrected Edge + browser runs `37917405398` and `37917405381` PASS; production pending at PR checkpoint.


## 2026-10-09 — FINAL.49 release and return to owner stop

FINAL.49 PR #210 merged `bc83dda66c4f0676872006aa356dd0fba5e25ce5`, PR Truck/Edge `37917628703`, PR Browser `37917628558`, main Browser `37917777126`, Pages `37917776644` PASS, Vercel `dpl_37PEBYHwQKMzf5YkrsdjdQNS4WvZ` READY on the merge SHA and both public endpoints FINAL.49. The old PR-pending description is historical. Owner field screen signoff remains; halt development pending explicit instruction and preserve AN15 pause.


## 2026-10-09 — FINAL.50 HGV routing reliability under ORS public-provider limits

Owner demands genuine root-cause investigation of long-route timeouts, too-early expressway exits, missed entries despite highway ON. Authenticated HGV request remains the only route authority; no car/straight-line fallback, unsafe shortcut, paid service, increased IC probe count, or AN15 resumption. Public ORS imposes 100km alternative cap and ferries avoidance may activate dynamic distance ceilings. Bound retries to at most one, require complete non-ferry `waytype` on long HGV highway-ON requests that omit avoid_ferries, fail closed if unverified, and preserve 8min/10km route detour cap and 30/min warm quota. Motorway usage target now 85% of baseline distance with bounded near-fast preference. See [PR #213](https://github.com/tenta0604/VENDRIVE2/pull/213) with Node/API/Edge `37920551366` PASS and Browser `37920551383` PASS, pre-edit tag `backup-pre-FINAL50-HGV-ROUTING-ROOT-CAUSE-20261009`. Tests are not real origin/destination iPhone route signoff; source/destination info necessary before promising specific IC correctness. PR-pending checkpoint, not yet public FINAL.50.


## 2026-10-09 — FINAL.50 release verified, actual route evidence remains mandatory

FINAL.50 PR #213 merged at `1eb762dc1ed4cc5f573f07a6894b77bd02296deb`, final PR Truck/real Edge `37920822527` and Browser `37920822721` PASS; main Browser `37920983030`, Pages `37920982456` PASS. Vercel `dpl_4pQfJK7u7oGeLufkLikZ45k7Egwe` READY for this exact SHA and both public version endpoints FINAL.50. Prior PR-pending note historical. The UI/engine fixes are real and tested, but neither protected preview nor user-specific bad route was available for true-provider origin/destination route-quality confirmation; do not assert that specific IC entry/exit is optimized. Owner may share an approximate route and privacy-safe diagnostic for next scoped iteration. Preserve HGV, free quota and intentional AN15 pause until explicit new instruction.


## 2026-10-11 — migration stop for owner-copied motorway diagnostic

Owner confirms their privacy-safe highway diagnostic has already been COPIED but was **not yet provided**. The new chat must receive the copied text as its first input after current-main/canonical recovery, then analyze the report version and every relevant status/counter; request approximate endpoints/expected ICs only if further context is necessary *after* diagnostic inspection. Never invent or infer the unseen report; do not require the owner to generate a new one prematurely. FINAL.50 remains published, and an already merged PR #213 must not be resumed as draft work. This handoff does not authorize code changes. Retain registered HGV route safety, existing ORS free quotas/budgets, no paid provider, DB/schema 4/4 and paused AN15.

## 2026-10-11 — FINAL.51 medium-distance 2t HGV highway IC retry

- Received actual privacy-safe FINAL.50 highway report: alternatives timed out and base HGV retry succeeded but reported highway 0.0km; implementation skipped IC solely because `baselineRetried` was true. Do not mislabel this as short route/sufficient motorway.
- Approved focused maintenance: optional ORS alternatives only for direct <25km; simple restricted HGV baseline first for medium trips; optional IC search may proceed after recovered alternative timeout/rejection only when residual time and existing 30/min/max-two-probe limits allow. Keep dynamic-distance ferry-safe recovery IC suppression, truck restrictions, the no-car fallback rule and FINAL.36 detour caps.
- Test fixtures are not proof of safe/accurate IC in the DCM尾西店 → 飛島コンテナ route. Require NEW post-deploy FINAL.51 owner field diagnosis. Do not restart AN15 or change payment tier, engine/DB/schema.

## 2026-10-11 — FINAL.51 production sign-off and real-road evidence boundary

- PR #217 merged at `5cc7c0b258af705c6996d6018e669a722b45a100` after final PR, main, Pages and Vercel release gates passed, live app/API both FINAL.51.
- Approval of release does not certify specific DCM尾西店→飛島コンテナ expressway IC sequence; await NEW copied FINAL.51 diagnosis for factual real-route conclusion. Preserve all registered 2t driving-hgv safety and cost restrictions, keep AN15 paused.

## 2026-10-11 — FINAL.52 bounded Overpass IC discovery resilience

- User's privacy-safe FINAL.51 highway diagnosis confirms `provider-error` on attempted IC discovery with zero junctions. Do not infer HTTP 429/504, connection failure, or exact missing junction from this old report because the old diagnostics suppressed these details.
- Permit one backup of public Overpass independent instance on provider failure, optimize bbox lookup with final strict radial inclusion, retain bounded 3.1s/provider and at most two lookup attempts. Diagnostic may show sanitized provider/HTTP/error categories, without coordinates, names or secrets. Never manufacture an IC/route when both providers fail.
- No change to ORS `driving-hgv` restrictions, warm free ORS 30/min cap, maximum 2 optional IC HGV probes, global time and detour limits, ferry safety, cost tier, AN15 pause, DB/schema/engine. User's actual route/IC usability remains a postrelease validation task.

## 2026-10-11 — FINAL.52 shipped and real-route boundary locked

- FINAL.52 IC provider-resilience PR #220 passed final Node/API/real Edge, browser, main Pages, Vercel READY and both public version checks, and is in production at `2026.10.11-FINAL.52`.
- Do not claim DCM尾西店→飛島コンテナ usable IC/highway is fixed until NEW postrelease privacy-safe highway diagnosis arrives. Old FINAL.51 report is already analyzed. Retain safe 2t `driving-hgv`, no car fallback, free rate guard, max two HGV IC probes, ferry and detour/time bounds, deliberate AN15 pause.

## 2026-10-11 — FINAL.53 public Overpass operator compliance

- Owner's FINAL.52 real route report identified HTTP 406 primary and 429 backup (no IC data); these are explicit external access/refusal signals, not safe IC absence evidence.
- Correct the backend's generic User-Agent by a stable, truthful app identity with public VENDRIVE2 URL. Respect a 406/429 without trying another public host to evade the refusal; apply at least 30s warm-instance 429 cooldown and longer 406 hold. Coalesce concurrent identical IC requests; keep bounded fallback for other transient errors.
- Do not increase public API load to fix highway preference. This is per-warm-instance mitigation, not distributed coordination; ultimately the correct IC/route outcome remains unproven until new owner FINAL.53 field data. Keep registered 2t `driving-hgv`, safe ferry/detour/time bounds, max two ORS IC probes, 30/min ORS, no paid tier, AN15 paused.

## 2026-10-11 — FINAL.53 public release signed off; 406/429 not bypassed

- Product PR #223 released at `c3589d30ff2c6ae5dcd33cd65778ecc5f5348bdd`, all real Edge/browser/main Pages/Vercel/version gates PASS. Stable application User-Agent and operator-controlled refusal/cooldown now active. Identical concurrent IC searches coalesce per warm instance.
- Do not claim primary Overpass 406 or backup 429 are cured globally or that a DCM尾西店→飛島コンテナ motorway/IC candidate is safe before a NEW FINAL.53 operator report. Do not retry 429 repeatedly or bypass another public instance on 406/429. Maintain 2t restricted HGV, ORS free quotas, max 2 IC probes, 14.5/20s, ferry/detour bounds, AN15 intentional pause.

## 2026-10-11 — FINAL.54 owner-authorized static Chubu motorway access candidates

- In place of per-request public Overpass calls for fully covered journeys, use an audited snapshot extracted from Geofabrik Chubu PBF dated 2026-10-09 and tracked via SHA256, 299 on-ramps and 298 off-ramps. Direction is proved with shared motorway/motorway_link nodes and roadway one-way orientation. Tag `motorway_junction` alone is an exit marker, not proof of an entrance. Explicit hgv/access denial and ambiguous direction nodes excluded.
- Never assume a catalog candidate is legally usable by a registered 2t truck; send at most the existing two via pairs through ORS driving-hgv with exact limits, verify route distance/time, ferry rules and actual motorway waycategory. If catalog missing/stale/invalid or provider rejects, use safe restricted baseline. Outside coverage retain prior compliant Overpass logic; never bypass 406/429 limits. No new paid calls/engine/DB/schema/AN15 phase.
- OSM/Geofabrik ODbL attribution, immutable pinned source checksum, manual controlled refresh and 120d validity are required. Github Action compute/network/storage are not represented as unlimited free resources. Actual motorway-selected route is unverified until a postrelease new owner FINAL.54 diagnosis.

## 2026-10-11 — FINAL.54 verified production and field boundary

- PR #233 FINAL.54 versioned Geofabrik Chubu on/off-ramp catalog is live on both production endpoints at 2026.10.11-FINAL.54, with PR HGV Node/real Edge, browser, main browser, Pages and Vercel READY evidence PASS.
- No more runtime public Overpass queries within fully covered Chubu pilot. Catalog candidates are OSM-directionally grounded but NOT certified drivable for the truck; real ORS driving-hgv is still required, preserves vehicle limits, ferry and detour limits and max two optional IC probes. No passenger-car/straight-line fallback, no paid services.
- Do not claim DCM尾西店→飛島コンテナ highway routing solved until new actual FINAL.54 field diagnostics; older FINAL.53 timeout/HTTP500 report already analyzed. SNAPSHOT ODbL/Geofabrik provenance and 120-day manual refresh obligation remain. AN15 intentionally paused.

## 2026-10-11 — FINAL.54 field candidates exist, do not guess time/distance eligibility failure

- New real owner diagnostic proves FINAL.54 local catalog works (244 IC, no external calls) and both bounded ORS HGV via-IC requests resulted in meaningful motorway route candidates, but both failed final route-selection eligibility.
- `priorityMeters>100` is satisfied for accepted HGV candidates with meaningful motorway; remaining rejection is the time or distance cap (or both). The report does **not** expose which and must not justify relaxing thresholds blindly. Keep +min(8min,20%) and +min(10km,30%), exactly registered truck, ORS provider and existing quota and ferry checks.
- Record Issue #235 as proposed privacy-safe FINAL.55 rejection-gate telemetry, not implemented or authorized. Do not ask user to repeat FINAL.54 and do not resume AN15.

## 2026-10-12 JST — FINAL.55 owner authorized diagnostics only, no route policy relaxation

- Owner's 進めて authorizes Issue #235: explain final via HGV gate failures using categorical time-only, distance-only, both, and pass counts, no more than 2 anonymized exceeded minutes/km, upward rounded. Never expose raw geocoordinates, routes, vehicle numbers/dimensions, addresses or keys in copied report.
- Preserve existing final eligibility logic unchanged: time <= baseline + min(480s,20%), distance <= baseline + min(10000m,30%); HGV-only restrictions, no new calls, original ferry, ORS free guards, OSM source and AN15 paused. This is NOT authority to increase the caps or force motorway travel.
- PR #238 product code drafted with verified immutable safety tag; CI + live release still required. Mocked new fixtures are diagnostic checks, not proof of real user route safety. Obtain NEW owner FINAL.55 report only after full production verified.

## 2026-10-12 — FINAL.55 diagnostic-only release confirmed

- Owner-approved time/distance/both gate telemetry is LIVE in production, PR #238 `f16ee87e6b4dbd1dc0fd416162ef5cff5adef095`, all Node/API/real Edge/browser/main Pages/Vercel and version gates PASS.
- No HGV route is forced or accepted outside pre-existing min(8min,20%) time and min(10km,30%) extra distance limits; 2t legal constraints, ferry verification, ORS 30/min and 2 extra IC HGV provider calls, OSM sources and ODbL refresh policy, AN15 pause remain.
- Real FINAL.54 report already supplied and shows two source-grounded HGV motorway candidates both ineligible; only NEW FINAL.55 report can explain the time vs distance rejection dimension and actual overage. Do not generalize mocked values to the user's actual corridor.

## 2026-10-12 — FINAL.56 failure-stage telemetry decision (owner-approved)

- When routes time out often and a fresh real-device report is unavailable, prioritize a limited diagnostic feature, not automatic rerouting or increased ORS/API traffic.
- Expose only location-free client GPS/HTTP/body/parse stages and server restricted-HGV-baseline/optional-IC stages with bounded elapsed times, enumerated failure kind and HTTP status, on both success/failure where appropriate. Server logs may contain the same sanitized enums/times but never GPS, address, vehicle details, API key, raw exception or request data.
- A failed lookup must offer a newly generated copyable diagnosis rather than stale previous highway telemetry. No passive user tracking, analytics database recording or privacy-sensitive request correlator.
- Preserve original registered truck restrictions, free provider guards (30/min, maximum two extra ORS via-IC candidates), ferry verification, unchanged selection caps and 14.5s/20s deadlines. AN15 remains intentionally paused. PR #241, immutable annotated pre-edit safety tag Issue #240 at main 7821291; **release not yet confirmed**.

## 2026-10-12 — FINAL.56 release confirmed, do not conflate telemetry with correction

- Owner-approved PR #241 diagnostic-only product merged `c219ec657cc8fd98672682ad51ecc8f14f78658a` with final real Edge/Node gate `38213221433` and Browser `38213221479` PASS; both public version endpoints returned FINAL.56 and Vercel dpl_FrMDiuEYrxM6MTrX2e7ynajkqvJU READY for merged SHA.
- Diagnostic may identify failing stage/time and coarse server error; it does not itself reduce ORS latency or guarantee a successful real route. Await privacy-safe fresh report from owner only when safe and convenient.
- Previous real FINAL.54 highway IC report remains analyzed. Do not silently adjust 2t dimensions, route policy, source quotas, ferry rules, extra IC calls, free tier, DB/schema or AN15.

## 2026-11-12 — owner-approved meaning of monthly visit cycle

- Keep `1ヶ月に1回` EXACT in UI dropdowns, summary, backups, read bridge and persisted records. It is the legacy name for a visit **every four weeks (28 days)**, NOT 30 days nor same calendar date each month.
- The common `CYCLES` constant governs due checks; its monthly value is 28. Honor existing selected weekdays, manual force/skip and rest-day behavior. Do not rewrite previous visit dates or change other cycle lengths. Monthly temporary periods use the same 28-day rule.
- A 28-day cadence can produce roughly 13 visits per 364 days. This is intentional and user-approved.
- Version/cache-busting must remain coherent for truck-routing asset even when release only changes scheduling; keep existing HGV routing policies unchanged, no new API traffic. PR #244, pre-edit safety tag Issue #243 at fb4e0a0; full CI passes. Deploy not yet independently confirmed at this checkpoint.

## 2026-11-12 — FINAL.57 four-week cycle live confirmation

- PR #244 merged `ef048757437ede27300740f38fcccba5c5d0bd0b`; final Browser 43164397997, Truck/Node/API/real Edge 43164397939 PASS. Vercel production READY `dpl_BGnmBAVcwoVQUvVWfQLJkeaeDDWw` exact merge, public front/API version `2026.11.12-FINAL.57` confirmed.
- Preserve the legacy label/value `1ヶ月に1回` for all user-facing UI, backups, read bridge and saved records; internal interval is 28 calendar days (4 weeks), not 30 days and not 1 calendar month. Existing records automatically receive new due-date behavior with no migration; existing last dates, weekday filter, manual override and temporary periods preserved. Other cycles untouched.

## 2026-11-12 — owner-locked independent delivery workflow (FINAL.58 live)

- Deliveries are NOT vending machines, recurring visits, or 24h vending machine orders. A delivery **site** is a separate reusable entity with name, management code unique among delivery sites, optional address/memo and map coordinates. A delivery **request** is created only on explicit customer request, with scheduled date, one or more product name/quantity/unit entries and optional notes. No auto-recurrence.
- Each product has `sellPrice` as free-format reference memo; may be price per bottle or case. **NO** subtotal, total, automatic sale-price calculation, billing or financial assumption. Previous completed delivery items, quantities, units and sale-price notes may be explicitly COPIED into a new request and edited; **never** mutate prior completed history as a result. Historical records persist, separate from the vending-machine work history.
- Pending Today includes overdue dates until completed; Tomorrow includes outstanding deliveries by next-workday; MAP pin is independent 📦 marker, rendered by map filter, registered through current MAP center picker. Truck routing reuses safe HGV policy, and destination arrival must not trigger machine visits. Day-end prompt warns about outstanding deliveries.
- Storage remains local `vendrive2_v7_data` and pre-existing backup/snapshot mechanism using `deliverySites` and `deliveryRequests` arrays, with backward-compatible empty default for older valid records. No DB migration and no cloud sync claim; preserve machine schedule `1ヶ月に1回` = 28 days and AN15 pause.
- Release PR #247 merged `fb7672f3647fef7d625856cb488a9b2b88d6f954`; Browser end-to-end `43182652023`, Truck/Node/API/real Edge `43182651954` PASS; public Pages/backend `2026.11.12-FINAL.58`, Vercel READY `dpl_FKphC7fGkZb3GysfPj6iiLMRCtBo` exact product merge. This owner-scoped phase is COMPLETE.

## 2026-11-13 — owner-locked Today total semantics (FINAL.59 verified)

- Today is a combined vending + delivery WORK counter, **not a vending-machine-only count**. Display `件`, with existing vending Today targets counting one each, plus pending scheduled-today/overdue delivery requests counting one each. Product lines, cases, bottles and sale-price notes do not multiply request count.
- A delivery `status=done` with `completedAt` local date equal to Today remains visible and counted once as done through that day; a past-date completion is not counted today even if originally scheduled today; future pending is not counted until due. No double count of pending and completed records. The total should not fall when an outstanding delivery is completed today.
- Combined progress bar and 未完了/完了 clickable stats must agree with combined count; オーダー remains vending-only. Existing completed delivery history remains unchanged; no data migration, extra provider calls, financial sums, route policy change, AN15 restart or adjustment of `1ヶ月に1回` => 28 days.
- PR #250 merged `503fbb373e3738999308bae4fab9596987302785`, Browser `43345443648`, Truck/Node/API/real Edge `43345443656` PASS, public Pages/backend `2026.11.13-FINAL.59`, Vercel deployment READY `dpl_6ueBSBQ8rD3oHg2ygfW6WSgUDSRc`. COMPLETE.

## 2026-11-13 — overriding owner decision: discontinue in-app routing (FINAL.60)

- New explicit decision supersedes earlier in-app truck routing/ORS preference requirement: **VENDRIVE2 uses external navigation only** from vending machines, delivery sites and offices. No active in-app route calculation, route visuals, highway ON/OFF, truck vehicle settings, turn cue, arrival-route workflow or `/api/route` network calls. No automatic restoration without another user instruction.
- Keep the VENDRIVE map for positioning, markers, searching, current GPS, visual status, full-screen, delivery geolocated sites and weekday/Today planning. Map filter labelled 「すべて」 is a pin filter, **not** route guidance.
- External Google Maps does not inherit 2t/HGV restrictions or axle/weight/height/width; show safety note and respect road signs. **Do not claim truck-specific routing protection.**
- Preserve existing stored `routeVehicle` settings in backup/user data even though the UI no longer edits or consumes them. Archived `truck-routing.js` and backend `/api/route` still exist unused, but the frontend does not load or call them. No destructive user data migration, 28-day cycle, price-as-memo changes, or Today delivery count changes.
- Release evidence: safety tag Issue #253, PR #254 merge `ac23b7a6d9e09ce6aa312735716577d2aee49fae`, Browser regression `43357633388` PASS, real Edge `43357633483` PASS, Vercel READY `dpl_CJAfXg4gmLdr682cqrobY1vvhzra`, public Pages/Vercel both `2026.11.13-FINAL.60`. COMPLETE; previous in-app timeout debugging is no longer active.

## 2026-11-13 — owner-locked one-tap Today navigation (FINAL.61 live)

- **本日の一覧** vending machine cards (not the broader catalog) and Today delivery request cards (pending and completed today) must provide one-tap **外部ナビ** to the same Google Maps destination coordinates-first/address-fallback flow already used in details. It must not open a machine/delivery details modal, complete a visit/delivery, mutate state or require navigating via MAP first. If location/address is absent, display a clear toast, not a guessed destination.
- Preserve existing machine card tap-to-details and right/left swipe skip/complete; nav-button pointerdown cannot begin swipe and button click must stop propagation. Keep all delivery 編集/完了/historical data and optional price notes unchanged; don't add unnecessary shortcuts to Tomorrow or history views.
- Since this shortcut bypasses MAP, show a Today note that external Google Maps does NOT inherit saved 2t vehicle height/width/weight restrictions. Do not restore internal routing, route API, vehicle editor or highway toggle without new owner approval.
- Product PR #258 merged `96c3d89d967011e616926877223fad8cccced09a`; Browser `43360425724`, Real Edge `43360425745` PASS; Pages/Vercel `2026.11.13-FINAL.61`, Vercel deployment READY `dpl_EZRQkdenMuZWQUGwVkeYegm4b5w6`. FINAL.59 mixed Today counts, FINAL.57 月1 28-day cycle, DB/schema4, AN15 pause unchanged. COMPLETE.

## 2026-11-13 — owner-locked retirement of 臨時訪問周期 (FINAL.62 live)

- Remove the **seasonal/temporary recurring visit cycle** functionality, including 臨時期間設定 and 臨時訪問周期 UI/editors; no active seasonal override to the regular cycle in Today, Tomorrow, MAP or next date. Only the machine's normal weekday(s) and cycle schedule apply; 1ヶ月に1回 is still 28 days internally.
- **Do not confuse with** separate one-time **臨時訪問** button (forced current day) or 24h **オーダー** workflow: both remain active. Previously saved period records `temporaryVisitPeriods` and each `machine.temporaryVisitCycles` stay in local state and JSON backups but have NO scheduling effect. Normal machine edits must never clear, rewrite or migrate those inactive archived arrays. No user data purge without explicit approval.
- Preserve existing deliveries, Today mixed work counters, quick external Google Maps navigation, no internal HGV routing, analytics engine AN14B3B5, DB/schema4 and paused AN15. Ignore stale auto-generated Tomorrow map plans, preserve manual plans.
- PR #261 merged `1b46fc5fa3fff6be13bee19449269971a9a7fe7a`, Browser `43366680462`, Real Edge `43366680516` PASS; public Pages/backend `2026.11.13-FINAL.62`, Vercel READY `dpl_5zGCtPp5XWF4LGXHygwKoH9PxUpn`. COMPLETE.

## 2026-11-13 — owner-locked Today mixed card/swipe semantics (FINAL.63 production)

- 本日 shows **ONE combined card list** of normal scheduled vending machines and each due/overdue delivery request, plus deliveries finished today. Do NOT reintroduce a separate Today deliveries section, distinct box or separate Done area. Delivery uses the same `swipeRow/swipeCard` presentation, right-aligned status badge and direct 外部ナビ button as vending; show 📦 to distinguish it, preserve product/quantity and free-text sale price in the card. Card tap opens corresponding delivery-site details, not a vending machine.
- Swipe LEFT on pending delivery completes immediately and durably records history; RIGHT on delivery **does nothing** (never automatically skips/deletes a delivery). Existing vending LEFT complete / RIGHT skip and task-confirmation remain. External nav button cannot start swipe or open card details. Completion retains the delivery in Today as done and moves counts from pending->done without reducing Today total; no double counting, earlier-day completions or future pending in Today.
- Keep delivery management tab's explicit edit, confirm-to-complete, last-completed-copy and immutable price-note history; keep 1ヶ月に1回=28 days, manual one-day 臨時訪問 and 24h orders, previous retired seasonal override with archive retained, in-app HGV routing retired, engine AN14B3B5 DB/schema4, AN15 paused. Align `APP_VERSION` and `version.json` for every release to avoid forced reloads.
- Product PR #264 merged `8ea2ce01165001357a136d18cd2d66d43c3621b7`, Browser `43371125976`, Edge `43371126154` PASS, GitHub Pages and backend `2026.11.13-FINAL.63`, Vercel READY `dpl_5VeTfEMQPjhJysJF1Ws6KYSonnUK`. COMPLETE.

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
