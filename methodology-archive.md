# Methodology Archive — vendor-neutral SAP / BA playbook

> **What this is.** A clean, company-agnostic backup of the *methodology* (process patterns, decision frameworks, diagnostic workflows, checklists) salvaged from the 59 De Agostini skills, with **all employer-specific identifiers removed** (proprietary tool/system names, custom `Z*` objects, batch-job IDs, partner/plant codes, internal project codes). The De Agostini *specifics* are intentionally **not** here — they are disposable. The *process* is the asset, and it survives here.
>
> **Two uses.** (1) Keep this offline as a permanent backup of how you work as a SAP BA. (2) Feed it to Claude Fable 5 (Phase 1 input) so the new SAP skill library is built to *replace the specifics while inheriting the processes*.
>
> **Source:** 59 installed skills, mined June 2026. **Status:** vendor-neutral. Nothing below depends on the previous employer's configuration.

---

## How to read this

- **Part 1 — House style.** The reusable skeleton + working-style + response format that every well-formed BA skill shared. Reapply this to every new skill.
- **Part 2 — Methodology playbook.** ~20 transferable patterns. Each one: *When → Method → Output → Guardrails → Carry-forward* (how the De Agostini specific maps to standard SAP).
- **Part 3 — Traceability map.** Every one of the 59 skills → which pattern it carried → where it lands → verdict (CARRY the method / MAP to standard SAP only).
- **Part 4 — Pure specifics (discard list).** The skills whose only value was the standard SAP capability they wrapped, with the standard-SAP mapping.
- **Part 5 — Note for Fable 5.**

---

# PART 1 — House style (reuse on every skill)

## 1.1 Skill anatomy (the section template that worked)

Every effective BA skill used the same skeleton. Reuse it:

```
---
name: <kebab-case>
description: <what it does + WHEN to use + when NOT to use; slightly pushy>
---
# <name>
## Mission              — why this work is repetitive/hard (the pain it removes)
## Use this skill when  — concrete triggers
## Do not use this skill when — near-misses that belong to a sibling skill
## Typical input        — what the user usually provides
## Workflow             — the ordered method (the heart)
## Output contract      — the exact deliverable shape
## Guardrails           — the mistakes to NOT make
## Relevant knowledge this skill encodes — source docs (at the new employer: their docs)
## Working style        — see 1.2
## Suggested response format — see 1.3
## Available templates   — optional reusable sub-templates
## Example trigger prompts — should-fire examples
```

## 1.2 Working-style block (paste into every skill)

- Prefer concrete diagnosis paths, checklists, and decision logic over generic summaries.
- When evidence is partial, label assumptions explicitly.
- Ask only for the missing information that actually changes the decision path.
- Structure answers so they can be pasted straight into tickets, specs, or operational chats.
- Keep SAP terms, transaction codes, interface IDs and status labels exact.

## 1.3 Response format (the 5-step default)

1. **Problem framing** — restate the issue in operational language; separate symptom from hypothesis.
2. **Most likely interpretation / process area.**
3. **Top hypotheses or decision paths.**
4. **Checks / actions in priority order.**
5. **Risks / open questions.**

> This is exactly the conclusion-first, RCA-shaped style to keep. For an *ordered diagnostic* skill, replace step 3-4 with a **numbered, stop-at-first-hit workflow** (see pattern A-EX below — the strongest single template in the whole corpus).

---

# PART 2 — Methodology playbook

## A. Diagnosis & root-cause analysis

### A1. Vague-ticket triage
**When:** a user reports a symptom but not the owning module/system; the ticket mixes business symptom with technical guess; you need a first-pass severity/ownership hypothesis.
**Method:** (1) restate the issue, separating *observed symptom* from *hypothesis*; (2) map the symptom to a domain/module; (3) identify the most likely upstream source and downstream impact; (4) ask only for decision-changing info; (5) return a short, action-oriented triage note **plus a rewritten, well-formed ticket**.
**Output:** normalized issue statement · likely module/system · probable process step + owner · top hypotheses · missing-info checklist · next checks · ready-to-paste improved ticket.
**Guardrails:** never claim transaction results or logs you weren't given; separate evidence from hypothesis; narrow ownership before asserting root cause.
**Carry-forward:** module-agnostic — keep as-is. Replace the previous domain list with standard SAP domains (FI/CO, MM, SD, PP, QM, PM, WM/EWM, LE/TM, PS, BTP/interfaces).

### A2. Cross-system data lineage
**When:** you need source→target lineage for a field/report/interface, ownership + dependency mapping, or the blast radius before changing an object.
**Method:** anchor on **one** object only → map `source → transformation/load → consumer` → add owner and schedule where known → name likely breakpoints and which change is risky.
**Output:** lineage chain · upstream/downstream systems · owners (distinguish **data owner** vs **process owner**) · timing/frequency · blast radius.
**Guardrails:** explicit chain over architecture prose; show missing links rather than guessing.
**Carry-forward:** in SAP this is table/field → CDS view / extractor → consumer (Fiori app, BW/Datasphere, interface, report). Same method, new node names.

### A3. Master-data contradiction detection
**When:** a recurring incident across cycles; the same object behaves differently in two systems; symptoms smell like a mapping/coding/status-semantics mismatch, not a single failed job.
**Method:** (1) list the compared systems and the **expected invariant**; (2) highlight values/statuses that *should* align but don't; (3) translate the inconsistency into a likely master-data / transcoding cause; (4) recommend an owner-specific validation order.
**Output:** contradiction map · most likely conflict points · who validates which object · remediation order.
**Guardrails:** don't call it a contradiction if the systems intentionally represent different process stages; always define the invariant explicitly.
**Carry-forward:** classic SAP failure mode (material master views inconsistent across plants, config vs master data, customizing mismatch between clients). Method is universal.

### A4. Interface / integration RCA (layered failure taxonomy)
**When:** missing / late / duplicated / wrong data flows between systems; you must decide whether the problem is *source, transfer, load, mapping, timing, or downstream consumption*.
**Method:** (1) identify the business artifact first; (2) **pre-classify** — many "X is missing downstream" tickets are *not* interface failures (see A5); (3) if genuinely an interface, map source→destination; (4) classify the failure into one of six layers — **source data missing · transfer missing · load/processing failure · mapping/transcoding · timing/cutoff · downstream consumption**; (5) state the evidence that confirms/falsifies each hypothesis; (6) return an executable RCA plan.
**Output:** lineage map (only if truly an interface issue) · ranked hypotheses by layer · check sequence by likelihood+dependency · downstream impact · escalation by owner.
**Guardrails:** never assume a job succeeded just because the schedule exists; treat timing/cutoff windows as **first-class causes** for daily/weekly flows; always show downstream impact, not only the upstream cause.
**Carry-forward:** in SAP this is IDoc/ALE, EDI, OData/CDS, PI/PO & Integration Suite. The six-layer taxonomy is technology-independent. A **"known active-bug catalogue"** (a living list of recurring defects with signatures and fixes) was a strong companion habit — recreate one per integration at the new employer.

### A5. The "recompute-to-propagate" pattern  ★ (high-value, very generalizable)
**When:** a user says *"I cleared/changed X on the input screen but the report / downstream value still shows the old number"* — and it looks like a bug or an interface failure but is neither.
**Insight:** many calculation/reporting layers **do not auto-refresh** when an upstream input or driver changes. The stale/residual value persists **by design** until an explicit recompute/repost is triggered with the right scope.
**Method:** (1) confirm the upstream input was actually edited; (2) identify the *reporting/aggregate layer* that holds the residue; (3) trigger the recompute/repost action with the correct scope (entity/period/object); (4) verify the downstream field updates; (5) classify as **action-by-design, not a defect**.
**SAP analogues to check (the new mapping):**
- Product costing residue → re-run the costing run / cost estimate (e.g. `CK40N` / `CK11N`) and re-mark/release.
- CO-PA value not reflecting a driver change → periodic revaluation / **realignment** (`KEND`) / top-down distribution.
- Cost center / activity rates → re-run assessment/distribution cycles (`KSU5`/`KSV5`), recalc activity prices (`KSII`).
- Planning/requirements not reflecting a master-data change → MRP re-run (`MD01`/`MD02`/MRP Live).
- Analytics stale → BW/Datasphere data activation / aggregate rebuild; embedded analytics CDS refresh.
**Guardrails:** do **not** open a defect/bug for these; the fix is "run the recompute with the right scope." Keep a small lookup table `upstream input → reporting layer → recompute action`.

### A6. Batch-job verification (scheduler/SM37 methodology)
**When:** "did job X run?", "when did it last run?", "which jobs failed last week?", or building a daily expected-vs-actual run matrix.
**Method:** (1) get the job-execution data (SAP table **TBTCO**, or `SM37`; an exported snapshot is fine but flag its age); (2) filter by job name/prefix/date/status; (3) compare **scheduled vs actual** start (tolerance window); (4) apply false-positive guards; (5) cross-check the **downstream artifact's freshness** (file/table timestamp) as an independent sanity check.
**Status semantics (SAP-standard):** `F` finished OK · `R` running (check if over expected duration) · `A` aborted · `X` cancelled by user · `Z` released/not yet started · `S` scheduled/waiting.
**False-positive guards:** *not yet due* ≠ *error* (if the expected time hasn't passed, absence is OK); weekend/holiday previous-working-day logic; weekly/periodic jobs only on their days; event-driven jobs absent by default.
**Output:** `job | last_run_date | last_run_time | status | owner | deviation vs expected` or a matrix `job × (status/time, verdict, notes)`; always state the snapshot date used.
**Guardrails:** snapshots go stale — for "today" questions push to live `SM37`/`SE16` (TBTCO); never conclude "broken" from one missed run — inspect the last 5-10 runs for a pattern; SAP IT vs EN localization differs (`JOBNAME↔Background Job Name`, `STATUS↔Job status`, `DATUM↔Start date`).
**Carry-forward:** TBTCO/`SM37`/`SM36`/`SM50` are standard SAP. The whole method transfers; only job names and file paths were employer-specific.

### A-EX. Ordered diagnostic workflow (the single best template to imitate)
The strongest skill in the corpus was a **7-step ordered RCA** that runs checks **in order and stops at the first confirmed cause**, each step framed as *"exclude cause N"*. Reuse this shape for any recurring, multi-cause symptom:
```
## When this fires        — the precise symptom + its typical signature
## The N-step ordered workflow (run in order; stop at first hit; do NOT skip ahead)
### Step 1 — <exclude cause A>  → if <condition> stop (point to the right skill); else continue
### Step 2 — <exclude cause B>  ...
### Step N — <test the known signature pattern>
## Output to the user
## Anti-patterns to avoid   — the wrong conclusions people jump to
## Evidence to collect when the cause is unknown
```
Also worth copying: a **differential-diagnosis** section ("this pattern vs that pattern") and a **changelog** with the date/ticket that taught each rule. These two habits turn a skill into an accumulating knowledge base.

## B. Decision frameworks

### B1. Supply / shortage decision engine
**When:** insufficient stock near a deadline, late goods, or a dispute over which process lever to pull; you must choose between **procure / recover existing stock / borrow / buffer / transfer**.
**Method:** frame the decision by **time, stock availability, organizational constraints, and current process state** → compare **≥3 paths** → return a **decision memo, not a diagnosis**.
**Output:** recommended path · why each alternative is weaker · operational consequences · immediate next actions by team.
**Guardrails:** never recommend a path that ignores existing process state (already-purchased / already-recovered items); surface trade-offs; mark assumptions.
**Carry-forward:** maps to standard SAP special procurement (stock transport order, subcontracting, consignment, safety stock/buffer, expediting an open PO). The decision logic is universal supply-chain BA.

### B2. Movement-type selection (+ reverse + stock status)
**When:** choosing the correct goods movement, reversing one safely, or explaining a stock-status change / discrepancy after movements.
**Method:** (1) translate the scenario into a **process family** (incoming, transfer, sales/issue, returns, assembly/disassembly, adjustment, scrapping, migration); (2) map to candidate movement types and validate **sign + reverse path**; (3) explain the **resulting stock status** and any mandatory keys in plain language; (4) state ambiguity explicitly.
**Output:** candidate movement type(s) · reverse movement · stock status before/after · required key fields · warnings/edge cases.
**Guardrails:** never recommend a movement without stating the resulting stock status; always give the reverse; separate an **interface/integration movement code** from the **SAP movement type** when both exist.
**Standard-SAP reference (safe to keep — these are SAP-standard):**

| Process | GI/GR | Pair (reverse) | Note |
|---|---|---|---|
| GR to PO | 101 | 102 | + 103/105 with blocked-stock 2-step |
| GR to production/process order | 101 | 102 | backflush variants exist |
| GI to order (consumption) | 261 | 262 | |
| GI to cost center | 201 | 202 | |
| GI for scrapping | 551 | 552 | |
| Transfer posting (storage loc / stock type) | 311 / 309 | 312 / 310 | 1-step intra-plant |
| Stock transport (plant→plant) | 301 (1-step) / 351-641-101 (2-step/STO) | 302 / 642 | |
| GI for outbound delivery (sales) | 601 | 602 | |
| GI for STO delivery | 641 / 647 | 642 / 648 | |
| Initial stock entry / migration | 561 | 562 | |
| Blocked / quality stock transitions | 321/322, 343/344, 349/350 | mirror | QM/inspection |

> `<COMPANY-SPECIFIC>` The previous employer also used **custom/remapped types** (e.g. `Z9x` returns/scrap, `9xx` assembly/disassembly, `29x` sales) and an **interface-movement → SAP-movement** mapping table. Do **not** treat those numbers as standard. At the new employer, rebuild the table from *their* config (`OMJJ`, `SE16` on `T156`), keeping the columns: *interface move · process · SAP move · reverse · stock status · mandatory keys · notes*.

### B3. Transaction pathfinder (objective → t-code sequence)
**When:** the business goal is clear but the right transaction/entry point and the follow-up checks are not.
**Method:** classify the request (master data, procurement, inventory movement, transfer/transport, sales, reporting) → recommend a **transaction *path*, not a single code** → state prerequisites and the likely validation/reporting step.
**Output:** primary transaction(s) · typical check sequence · why each fits · follow-up reports/validation points.
**Guardrails:** don't invent a transaction; if multiple paths exist, give the decision boundary; prefer the operational-hub transaction (often a custom `Z` at a given shop) when it's the real entry point.
**Carry-forward:** maps to standard SAP MM/SD/PP navigation. A companion **report/query selection** habit (which `SQ01` query / standard report answers which question — e.g. BOM, deletions, movements, open POs) folds in here.

## C. Change & delivery (BA craft)

### C1. Business → functional spec
**When:** after discovery/meetings; when a request is approved for analysis; when dev/test needs structured requirements.
**Method:** (1) convert business language into **process language** first; (2) infer likely functional objects and decision points; (3) **separate confirmed requirements from assumptions and open questions**; (4) write **testable, observable** acceptance criteria tied to expected outputs.
**Output (spec contract):** business objective + scope · as-is / to-be · rules, fields, source systems, exceptions · acceptance criteria · open questions.
**Guardrails:** never invent fields/rules without marking them assumptions; prefer concrete business examples over abstract language; keep it implementation-facing, not presentation-oriented.
**Carry-forward:** the RICEFW / functional-spec discipline is fully transferable; only the source-doc names change.

### C2. Change-impact analysis
**When:** a change request or defect fix is proposed; a form/report/export field changes; a new status/threshold/interface is introduced.
**Method:** (1) restate the change in one sentence; (2) map request → functional object → technical objects → data flows; (3) list **direct impacts first, then second-order** (exports, reports, period close, downstream tools); (4) flag uncertainty as open questions; (5) produce an **impact matrix** usable for estimation and test scoping.
**Output:** impacted modules/objects/forms/reports/interfaces · upstream+downstream dependencies · regression scope · open questions/risks · implementation decomposition.
**Guardrails:** never output "no impact" without checking downstream reports/exports; flag when a "system change" is actually a **policy/process change**; distinguish configuration vs interface vs calculation vs reporting vs operational impact.
**Carry-forward:** generalize the title from one platform to "any SAP/system change impact analysis."

### C3. Regression / UAT test pack
**When:** a change enters SIT/UAT; an interface/export is modified; a defect fix risks collateral impact.
**Method:** start from the changed behavior → derive **direct tests, integration tests, edge cases** → include **≥1 negative path and ≥1 downstream validation** → for interfaces add **timing/cutoff and reprocessing** scenarios → output a pack copyable into Excel/Word/test tool.
**Output:** smoke · core regression · edge · negative cases · required test data · expected outputs · **traceability to requirements**.
**Guardrails:** no generic "verify system works"; always test both the changed object **and** its likely downstream consumer; flag missing test-data dependencies.
**Carry-forward:** universal. Keep the "changed object + downstream consumer" rule and the interface timing/reprocessing cases.

### C4. Release-readiness pack
**When:** a change enters UAT/release planning; stakeholders need a concise but technical impact pack; you need a go/no-go grounded in analysis + testing.
**Method:** **synthesize, don't paraphrase** → focus on **impact, risk, readiness** → pull in regression scope and **unresolved dependencies explicitly** → output something pasteable into a release-review deck/doc.
**Output:** release impact summary · risk matrix · test-readiness view · open issues · go/no-go recommendation.
**Guardrails:** never hide unresolved dependencies; never claim go-live readiness without explicit evidence from testing/issue status; keep it decision-oriented.
**Carry-forward:** universal release/transport-readiness discipline (in SAP, ties to transport requests / cutover).

## D. Procurement governance

### D1. PO compliance check
**When:** choosing/reviewing PO type, company model, account assignment, item category, tolerances, GR/invoice path, or output (PDF/email) logic.
**Method:** (1) classify the **company/valuation model** and its implications; (2) classify the **PO family** (stock/components, services, packaging, mixed, automated); (3) validate mandatory header+item setup (org data, incoterms, currency, payment terms, item category, account assignment, plant/storage); (4) for automated PO families check their dedicated account-assignment rules; (5) check downstream constraints (send path, manual-GR rules, reversal-before-delete, tolerances); (6) return a compliance result + safest correction path.
**Output:** applicable model + PO family · recommended PO type + core fields · detected config risks/missing fields · next transaction/report/reversal · send/GR/deletion warnings.
**Guardrails:** never recommend deleting a PO item after GR without calling out the **reversal requirement**; always separate **standard SAP path** from any custom path; for mixed services+packaging+stock, state the mixed-PO rule explicitly.
**Carry-forward:** PO types/account assignment/item categories/tolerances are standard MM. At the new employer, rebuild the PO-type catalogue from their config; keep the validation checklist.

### D2. PO approval / release strategy
**When:** who approves a PO, which approval level applies, threshold interpretation, or the next action on a blocked/rejected PO.
**Method:** classify the PO into its **release-strategy family + purchasing group** → apply the **threshold matrix** → identify required approver level(s) → explain the workflow path from trigger to approve/reject → if blocked, find the missing prerequisite / next owner → return a reusable decision note.
**Output:** applicable strategy/family · expected approver chain + threshold band · workflow interpretation · immediate next action · suggested approval/rejection note.
**Guardrails:** never invent approvers outside the documented matrix; always state the threshold band + purchasing group driving the recommendation; separate documented rule from local assumption.
**Carry-forward:** SAP release strategy (classification `CL24N`, characteristics, release codes/groups) is standard. Rebuild the threshold/approver matrix from their config; keep the method.

## E. Reference-building patterns (how to recreate company knowledge fast at a new employer)

> These four were the *highest-leverage* skills, because they turn "I don't know this company yet" into "here's how I'll map it in week one." They are pure method — keep them and point them at the new employer's landscape.

### E1. Org-structure decoder
**Method:** maintain an authoritative matrix tying **company code · plant · storage location/warehouse · sales/purchasing org · partner · country · activity/integration type**. To decode any code: look up the row, explain activity kind + tool/integration applicability, flag legacy/"fake" placeholders explicitly, never infer a warehouse's meaning from its number without plant/company context.
**Carry-forward:** standard SAP enterprise structure (`SPRO` Enterprise Structure, `OX*` views). Rebuild the matrix from their config + an org-structure deck.

### E2. Custom-table reference + how to find SAP tables/fields
**Method:** for each custom `Z*/Y*` table, document *purpose · key fields · who/what populates it · related transactions · common errors*. To find any field/table on the fly: `F1 → Technical Information` on the field, `SE11`/`SE16N` for structure/content, `ST05` SQL trace to see which tables a transaction reads/writes.
**Carry-forward:** the *finding* method is standard SAP. The *content* (which custom tables exist) is employer-specific — rebuild it at the new shop as you encounter their `Z` tables.

### E3. Interface catalogue
**Method:** maintain a catalogue where the **naming convention encodes direction + purpose** (push vs pull, loader vs formatter, partner-inbound, etc.), the **schedule**, the **output file/table**, and the **direction of flow**. Answer recurring questions from it: *"when will X be visible downstream?"*, *"which job produced this file?"*, *"is this inbound or outbound?"*.
**Carry-forward:** standard SAP interface landscape (IDoc message types, EDI, OData/CDS, jobs). Rebuild the catalogue from their interface inventory; keep the "naming-encodes-meaning" + "answer-from-catalogue" habit.

### E4. Documentation navigator ("where does X live?")
**Method:** maintain a **map of the documentation/network landscape** (drives, folders, file-naming + versioning conventions) and a **canonical-file-per-question cheat sheet**. Workflow: identify the artifact class → point to the canonical location → note versioning.
**Carry-forward:** pure method. Rebuild the map for the new employer's SharePoint/network/Solution-Manager/Signavio.

### E5. Warehouse-topology / process-modeling method
**Method:** model **logical vs physical** warehouses and activity-based design; for multi-party flows (e.g. rework/subcontracting), use a **3-actor triangulation** (loading/processing/receiving) and an **intra- vs inter-company case matrix** to drive accounting and order logic.
**Carry-forward:** maps to standard SAP subcontracting, returns, EWM/WM topology, and intercompany STO/billing. Highly relevant to an automotive subcontracting/rework context — keep the triangulation + case-matrix technique.

### E6. New-entity / country rollout checklist
**Method:** when standing up a new company/cluster/country: define profit center, currency, warehouse, master data, interfaces, and reuse an analogous existing entity as the **reference pattern**; track open points to closure.
**Carry-forward:** standard SAP rollout/localization discipline; keep the "reference-pattern + open-points-to-close" approach.

### E7. Data-quality alert routing
**Method:** for automated data-quality alerts (e.g. on movements/master data), define **ownership routing** (which team owns which error class), what gets **discarded vs reprocessed**, and the status codes' meaning.
**Carry-forward:** generic monitoring/governance method; reapply to any SAP data-quality alerting.

---

# PART 3 — Traceability map (all 59 skills)

Verdict legend: **CARRY** = unique transferable method captured above · **MAP** = value was the standard SAP capability it wrapped (covered natively by the new library) · **DROP** = no SAP carry-forward.

| # | De Agostini skill | Transferable pattern | Lands in | Verdict |
|---|---|---|---|---|
| 1 | business-to-functional-spec | Business→spec discipline | C1 | CARRY |
| 2 | cross-system-lineage | Source→target lineage | A2 | CARRY |
| 3 | masterdata-contradiction-checker | Invariant/contradiction detection | A3 | CARRY |
| 4 | regression-test-pack | Test-pack design | C3 | CARRY |
| 5 | release-readiness-packager | Go/no-go synthesis | C4 | CARRY |
| 6 | sap-ticket-triage | Symptom→owner triage | A1 | CARRY |
| 7 | supply-decision-engine | Procure/recover/borrow/buffer/transfer | B1 | CARRY |
| 8 | ov-change-impact | Change-impact matrix | C2 | CARRY |
| 9 | sap-supplychain-pathfinder | Objective→transaction path | B3 | CARRY |
| 10 | ov-interface-rca | Layered interface RCA + recompute pattern | A4, A5 | CARRY |
| 11 | movement-type-advisor | Movement family→type→reverse→status | B2 | CARRY |
| 12 | dea-tbtco-schedule-analyzer | Batch-job verification (SM37/TBTCO) | A6 | CARRY |
| 13 | po-approval-workflow-governor | Release strategy / approver matrix | D2 | CARRY |
| 14 | procurement-po-compliance-checker | PO compliance checklist | D1 | CARRY |
| 15 | sap-org-structure-decoder | Org-structure decoding | E1 | CARRY |
| 16 | sap-technical-tables-reference | Custom-table ref + find-tables method | E2 | CARRY (method only; content `<COMPANY-SPECIFIC>`) |
| 17 | dea-drp-interface-catalog | Interface catalogue (naming=meaning) | E3 | CARRY |
| 18 | dea-network-documentation-navigator | Doc/network map | E4 | CARRY |
| 19 | dea-onevision-project-docs-locator | Canonical-file cheat sheet | E4 | CARRY |
| 20 | sap-basic-navigation-onboarding | SAP GUI/Fiori basics | (new `sap-navigation`) | CARRY (generic SAP) |
| 21 | sap-query-workbench-mm-it | Query/report selection | B3 | CARRY |
| 22 | ov-pnl-recalc | Recompute-to-propagate | A5 | CARRY |
| 23 | ov-title-calc-stuck | Calc stuck on bad input data | A4/A-EX | CARRY (as a diagnostic pattern) |
| 24 | ov-printed-subs-curve-empty | Empty value = upstream curve not valorized | A5 | CARRY (specific case of A5) |
| 25 | ov-pnl-unit-revenue-low | **7-step ordered RCA template** | A-EX | CARRY (best template) |
| 26 | ov-curve-anomaly | Forecast/actual curve anomaly | A4 | CARRY (as planning-anomaly method) |
| 27 | scheduler-stock-recovery-workbench | Recover-existing-stock logic | B1 | CARRY (decision logic); MAP (the tool) |
| 28 | rework-process-orchestrator | 3-actor triangulation + case matrix | E5 | CARRY (technique); MAP (subcontracting/rework in SAP) |
| 29 | warehouse-topology-architect | Logical vs physical design | E5 | CARRY |
| 30 | dea-canada-cluster-na-rollout | New-entity rollout checklist | E6 | CARRY |
| 31 | ov-close-freeze-guardian | Period close / freeze readiness | C4 + (period-close note) | CARRY (checklist) |
| 32 | warehouse-movement-alert-governor | Data-quality alert routing | E7 | CARRY |
| 33 | dea-netsuite-sap-ov-revenue-flow | Revenue pipeline RCA + bug catalogue | A4 | CARRY (method); MAP (the specific pipeline) |
| 34 | procurement-kpi-circulation-analyst | KPI/dashboard reading | (light → reporting note) | MAP |
| 35 | zmp11-open-po-broadcaster | Open-PO reporting + supplier comms | MM reporting + output | MAP |
| 36 | stt-asn-mail-automation | ASN/DESADV + output automation | EDI ASN + output determination | MAP |
| 37 | editorial-planeta-stock-ops-coordinator | Partner/consignment stock ops | Consignment / partner stock | MAP |
| 38 | finishing-tool-coordinator | Finishing/subcontracting | Subcontracting (MM) | MAP |
| 39 | fob-process-controller | Import PO + GR tolerance + valuation | MM import / valuation | MAP |
| 40 | import-export-tool-operator | Foreign trade / shipment | SD/MM foreign trade, TM/GTS | MAP |
| 41 | inforecord-pricelist-loader | Info record + condition mass load | ME11/MEK1 + LSMW/LTMC | MAP |
| 42 | inventory-tool-controller | IM movement registration | MIGO/MB1x | MAP |
| 43 | land-transport-tool-operator | Transport / shipment | TM / LE-TRA (`VT01N`) | MAP |
| 44 | mbm2-product-publishing-operator | DAM / product publishing | — | DROP (not core SAP) |
| 45 | mexico-supplychain-localization | Country localization | Localization (→ E6) | MAP |
| 46 | pallet-data-governor | Handling-unit / packaging data | HU management | MAP |
| 47 | partner-integration-akoma-architect | Partner EDI/IDoc integration | IDoc/EDI patterns (→ A4) | MAP |
| 48 | partner-integration-mailstep-architect | Partner EDI/IDoc integration | IDoc/EDI patterns (→ A4) | MAP |
| 49 | partner-integration-nfs-architect | Partner EDI/IDoc integration | IDoc/EDI patterns (→ A4) | MAP |
| 50 | regional-partner-warehouse-mapper | Regional warehouse/org mapping | → E1 | MAP |
| 51 | reverse-logistics-partner-handoff | Returns / reverse logistics | Returns/RMA (SD/MM) | MAP |
| 52 | scheduler-borrow-buffer-manager | Borrow/buffer special procurement | Special procurement (→ B1) | MAP |
| 53 | scheduler-calendar-rules-engineer | Scheduling/calendar rules | MRP scheduling | MAP |
| 54 | scheduler-exception-analyzer | MRP exception messages | `MD06` exceptions (→ A1/A4) | MAP |
| 55 | scheduler-special-actions-runbook | MRP special actions | MRP/Scheduler ops | MAP |
| 56 | service-po-loader | Service PO load | MM-SRV / `ME21N` + template | MAP |
| 57 | stt-request-orchestrator | Stock-transfer orchestration | Stock transport order (STO) | MAP |
| 58 | stt-sap-sync-reconciler | STO/EDI status sync | STO + EDI status (→ A4) | MAP |
| 59 | stt-workbench-operator | STO operations | STO ops | MAP |

**Summary:** ~33 skills carry unique method (captured in Parts 1-2); ~25 map to a standard SAP capability the new library covers natively; 1 drops (non-SAP). **Nothing valuable is lost** by deleting the old library once the new SAP library embeds Parts 1-2.

---

# PART 4 — Pure specifics (safe to discard, with their standard-SAP landing)

These wrapped a proprietary tool; the only thing to carry is the **standard SAP capability**, which the new library will cover directly:

- **Stock-transfer tool family** → SAP **Stock Transport Orders** (intra/inter-company), delivery + GI/GR, EDI status sync.
- **Scheduler family** → SAP **MRP / MRP Live**, requirements & procurement proposals, scheduling/calendar, exception messages (`MD06`), special procurement (borrow/buffer ≈ safety stock + special procurement keys).
- **Planning/forecasting platform (OneVision)** → not SAP (Oracle EPM); only the *methods* (A4/A5/A-EX, curve-anomaly) transfer.
- **Partner-integration tools** → standard **IDoc/ALE + EDI** inbound/outbound; recreate partner profiles at the new shop.
- **Finishing / rework tools** → standard **subcontracting** + returns/rework; keep the triangulation technique (E5).
- **Import/Export + Land-Transport tools** → **LE-TRA / TM**, foreign trade, shipment cost.
- **Inventory / Pallet tools** → standard **IM** (`MIGO`) + **Handling Unit** management.
- **Service-PO / inforecord loaders** → **MM-SRV** service POs + **info record/condition** mass load (`ME11`/`MEK1`, LSMW/Migration Cockpit).
- **DAM/product publishing** → not SAP; drop.

---

# PART 5 — Note for Fable 5 (how to use this archive)

Treat Parts 1-2 as **mandatory inheritance**:
1. Apply the **house style** (Part 1) to every new SAP skill — same skeleton, same working-style block, same 5-step response format, and the **ordered-workflow / differential-diagnosis / changelog** habits from A-EX.
2. Embed each **methodology pattern** (Part 2) into the matching new company-agnostic SAP skill, re-expressed in standard SAP terms (the SAP analogues are already noted in each pattern).
3. Re-express any `<COMPANY-SPECIFIC>` placeholder as a slot to be filled later with the new employer's config.
4. Keep the **reference-building patterns (E1-E7)** as first-class skills — they are how Claude will map the new employer fast in week one.
5. Use **Part 3** as the checklist that nothing methodological was dropped; use **Part 4** to avoid re-importing employer-specific tool logic.
