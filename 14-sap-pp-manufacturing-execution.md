---
name: sap-pp-manufacturing-execution
description: The shop-floor execution content skill for SAP ECC discrete and repetitive manufacturing - production master data (BOM, routing, work centers with their cost-center/activity link, production versions), the production-order lifecycle and statuses (CRTD/REL/PCNF/CNF/DLV/TECO/CLSD) and what each status gates, availability check at release, confirmations (CO11N/CO15, milestone, reversal CO13), the automatic goods movements and the COGI failed-movements queue, backflush, repetitive manufacturing (REM profile, MFBF, product cost collector), Kanban basics and capacity awareness. Use it whenever a production order won't release/confirm/close, COGI fills up, backflush posts wrong or nothing, the discrete-vs-repetitive choice must be argued, or activity postings from confirmations look wrong at the work-center master-data level. Do NOT use it for MRP and planning proposals (sap-pp-mrp-shortage), for order costing analysis - WIP, variances, settlement (sap-co-product-costing), for movement-type semantics outside the order context (sap-mm-inventory-valuation), or for inspection lots generated in production (sap-qm-quality).
---

# sap-pp-manufacturing-execution

## Mission

Execution problems are status problems, master-data problems, or COGI problems — in that order
of frequency. This skill walks the order lifecycle gate by gate, owns the confirmation
mechanics and their automatic goods movements, and treats **COGI as the daily PP–MM bridge it
is**: an unattended COGI queue silently corrupts stock accuracy, WIP and the next MRP run, so
it gets first-class treatment here.

## Master data foundations (where execution behavior is decided)

- **BOM** (CS01–03): usage 1 production, status, validity, alternatives; component scrap %.
- **Routing** (CA01–03): operations with **control keys** — the control key decides whether an
  operation is confirmable, schedulable, costed, milestone-relevant. "Can't confirm operation
  20" is usually its control key, not the user.
- **Work center** (CR01–03): capacity category and formulas, and the **cost center + activity
  types link** — the bridge to CO. Wrong formulas or rates → confirmations post wrong activity
  costs; the master-data side is owned here, the variance analysis by sap-co-product-costing.
- **Production version**: pairs BOM + routing (optional in ECC, mandatory **[S/4]**); REM
  requires it.
- Production/issue storage location: material master MRP2, BOM item or work center — the
  classic root of backflush failures.

## The order lifecycle (status gates)

CRTD (created: no movements, no confirmations) → **REL** (released: availability check runs,
confirmations and goods movements unlocked, papers printable) → PCNF/CNF (partially/finally
confirmed) → DLV (delivered: GR posted) → **TECO** (technically complete: MRP stops considering
open quantities, remaining reservations closed) → CLSD (closed: after settlement →
sap-co-product-costing).

Status troubleshooting, in order: read the status line first (CO03 header) — almost every
"cannot do X" maps to a missing or extra status; then check the user status schema
`<COMPANY-SPECIFIC>`; only then suspect config. TECO is reversible, CLSD is the point of no
return for postings.

## Availability check at release

Checks components per checking rule/scope; a failed check can block release or warn, per
config. The honest reading: availability check is a snapshot, not a reservation of trucks —
release with missing parts is a management decision to make visible, not a system trick to
find.

## Confirmations

- **CO11N** operation-level (yield, scrap, rework, activity quantities, personnel), **CO15**
  order-level; **milestone** confirmations auto-confirm preceding operations (control key).
- Effects per confirmation: status update · **automatic goods movements** (backflush 261 of
  components flagged for it, auto-GR 101 if the control key/order type says so) · activity
  postings to the order (CO leg).
- Reversal: **CO13** — reverses status, movements and activities; partials need care.
- Scrap recorded at confirmation is the *actual* — master-data scrap (assembly/component/
  operation) is the *plan*; the gap becomes a variance (→ sap-co-product-costing).

## COGI — the failed automatic goods movements queue (treat as daily hygiene)

When a confirmation's automatic movement fails, the confirmation **succeeds anyway** and the
movement parks in COGI. Consequences of a stale queue: book stock ≠ physical, components never
consumed (WIP inflated), MRP planning on phantom stock.

Ordered handling:
1. Group COGI by error: **M7 021 deficit** (wrong sloc? stock in QI/blocked? two-step pending?
   → sap-mm-inventory-valuation logic) · **sloc missing** (production storage location not
   maintained — fix master data, not the single entry) · **M7 053 period** (MMRV/MMPV) ·
   locking conflicts (retry).
2. Fix the cause, then reprocess from COGI — reprocessing first just refails.
3. Recurring same-material entries = structural master-data gap → fix at the source and note it
   (sap-ops-masterdata-consistency method if it spans plants).
Rule of thumb worth instilling: **COGI to zero daily**, before period-end makes it forensic.

## Repetitive manufacturing (REM) — the automotive-relevant alternative

When production is stable, high-volume, line-based (typical tier-1 flows): REM profile on the
material + production version + **product cost collector** (KKF6N awareness — costs by period,
not by lot) → backflush with **MFBF** (GR + component backflush + activities in one posting;
reporting points for WIP granularity), document log MF12. Decision boundary discrete vs REM:
order-level traceability and per-lot costing → discrete; rate-based flow with periodic costing
→ REM. State the trade-off, let manufacturing+controlling decide together.

## Kanban (awareness level)

Control cycles (PKMC), board PK13N, statuses empty/full driving replenishment (in-house,
external procurement, stock transfer). Kanban replaces the *trigger*, not the postings — the
movements underneath remain the standard ones.

## Capacity (awareness level)

CM01 load per work center; finite scheduling and dispatching exist but most ECC shops plan
infinite + manual leveling. Park deep capacity topics explicitly rather than improvising.

## Frequent errors (starter table)

| Symptom | First check |
|---|---|
| Cannot confirm | order status (REL?), operation control key, confirmation parameters |
| Confirmation OK but stock didn't move | COGI |
| Backflush posts nothing for a component | backflush flag (material/work center) + production sloc |
| Auto-GR missing | control key of last operation / order type settings |
| Wrong activity values posted | work-center formulas + standard values in routing |
| Cannot TECO | open reprocessing records (COGI), pending confirmations |

## [S/4] deltas

Production version mandatory · MRP Live interplay · Fiori "Monitor Production Orders/
Operations" replace COOIS habits — same lifecycle logic.

## Output contract

House 5-step format. Status diagnoses always quote the status line read and the gate it
implies. COGI answers always: error groups found → cause per group → fix → reprocess →
prevention. Discrete-vs-REM answers always end with the named trade-off, not a verdict imposed
on the business.

## Differential diagnosis

Why MRP created/dated the order → sap-pp-mrp-shortage · WIP, variances, settlement →
sap-co-product-costing · movement semantics outside orders → sap-mm-inventory-valuation ·
inspection lot from production stuck → sap-qm-quality · "did the confirmation job/interface
run" → sap-ops-batch-job-monitor / sap-ops-interface-rca.

## Worked example

**Input:** "COGI pieno di M7 021 da tre giorni ma la produzione continua a confermare. Da dove
parto?"
**Output (sketch):** Group by material+error: 80% one component, M7 021, sloc 0001 — stock sits
in 0002 (two-step transfer never completed). Fix: complete the 315 leg, reprocess COGI, then
the structural fix: production sloc on the material corrected. Flag: three days of backflush
gap means stock and WIP need a sanity pass before close.

## Example trigger prompts
- "L'ordine è confermato ma lo stock non si è mosso e COGI è pieno — che sta succedendo davvero?"
- "Linea ad alto volume stabile: discrete con production order o repetitive con MFBF? Argomentami la scelta."
- "La conferma CO11N registra ore macchina sballate e il work center ha formule strane — guidami."

## Changelog
- 2026-06-10 · v1.0 — initial release (Batch 3). Discrete + repetitive execution on the ECC
  baseline; COGI elevated to first-class daily workflow; CO boundary delegated to
  sap-co-product-costing per the approved architecture.
