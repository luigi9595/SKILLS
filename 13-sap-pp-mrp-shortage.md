---
name: sap-pp-mrp-shortage
description: The material-planning content skill for SAP ECC - how MRP really works (net requirements, lot sizing, scheduling, NETCH/NEUPL), the master-data parameters that drive it (MRP type, lot size key, procurement and special procurement keys, planning strategies MTS/MTO, safety stock, planned delivery time), reading MD04/MD05/MD06/MD07 and the exception messages, diagnosing "why did MRP propose this / propose nothing / propose it twice", and the shortage decision engine: when material is short for a date, choosing between expediting, internal stock recovery, plant transfer/borrowing, substitution, rush procurement or a structural buffer fix. Use it for any "MRP did something weird" or "materiale sotto per la data, che leva uso" question. Do NOT use it for production-order execution and confirmations (sap-pp-manufacturing-execution), for converting and governing purchase documents (sap-mm-procurement), for scheduling-agreement delivery schedules toward suppliers (sap-auto-supplier-schedules), or to verify whether the MRP batch job ran (sap-ops-batch-job-monitor).
---

# sap-pp-mrp-shortage

## Mission

Two jobs, one skill. **Explain MRP**: every "weird" proposal is the deterministic product of a
handful of master-data parameters — find the parameter, and the mystery dies. **Decide on
shortages**: when material is short for a date, walk an ordered set of levers from cheapest to
most expensive, and distinguish the one-off (expedite) from the structural (fix the parameter)
— because solving a structural shortage with a third rush PO just books the fourth.

## How MRP computes (the 5 mechanical steps)

1. **Net requirements**: stock + firmed receipts − requirements, checked against safety stock.
2. **Lot sizing**: the lot-size key shapes the proposal quantity.
3. **Proposal type**: planned order / purchase requisition / scheduling-agreement schedule line
   (the last one only with source-list MRP indicator = 2 → that path belongs to
   sap-auto-supplier-schedules).
4. **Scheduling**: backward from the requirement date using planned delivery time + GR
   processing time (external) or in-house production time (internal), inside the scheduling
   margin key floats.
5. **Exception creation**: anything inconsistent becomes an exception message — MRP never
   reschedules firmed elements itself, it *asks you to* via exceptions.

Run scope: MD02 single material (with explicit processing key: **NETCH** net change · **NETPL**
net change in planning horizon · **NEUPL** regenerative), MD01 plant, MDBT in batch.
**[S/4]** MRP Live (MD01N) changes the engine, not the logic of this skill.

## The parameter lookup ("why did it do that")

| Behavior | Parameter to check (material master MRP views) |
|---|---|
| No proposal at all | MRP type ND? requirement not MRP-relevant? sloc excluded (sloc MRP indicator)? strategy consuming forecast? |
| Proposal but wrong quantity | lot size key (EX lot-for-lot, FX fixed, WB weekly…), rounding value, min/max lot |
| PR instead of planned order (or vice versa) | procurement type E/F/X + conversion settings of the run |
| Subcontracting PR (item cat L) | special procurement 30 |
| Stock-transfer PR from another plant | special procurement 40 |
| Dates in the past (exceptions 06/07) | unrealistic planned delivery time / in-house time / margin key |
| Vendor auto-assigned (or not) | source list + MRP indicator, quota arrangement |
| Requirements appear/vanish with sales orders | strategy group (10 net MTS · 40 planning with final assembly · 20 MTO · 50 planning w/o final assembly) and consumption parameters |
| Proposals doubled | old firmed element + new proposal coexisting — check firming, don't delete blindly |

## Reading the boards

- **MD04** single material: the truth. Elements (IndReq, DepReq, PldOrd, PurRqs, POitem, SA
  lines), rescheduling dates, exceptions per line. Pegging via MD09 (order report): *who*
  consumes this receipt — mandatory before touching anything shared.
- **MD05**: the MRP list = photo at last run; MD04 = live. Divergence between them just means
  "things happened since the run".
- **MD06/MD07**: exception worklists (collective). Most frequent groups:

| Exc. | Meaning | Typical action |
|---|---|---|
| 06 / 07 | start / finish date in the past | fix lead times or expedite |
| 10 | bring process forward (reschedule in) | expedite the existing receipt |
| 15 | postpone process | push the receipt out (or let excess ride) |
| 20 | cancel process | receipt no longer needed — verify pegging first |
| 25 | excess stock | lot size / safety stock review |
| 30 | plan process according to schedule | scheduling inconsistency on the element |
| 52 | no BOM exists / not valid | master data gap |
| 96 | stock below safety level | replenish or revisit the safety value |

Triage habit: work exceptions by **business impact** (pegged to which orders/customers), not by
count.

## The shortage decision engine (material short for date D — run in order)

0. **Verify it's real.** Fresh MD04 after a current run; receipts unconfirmed by the vendor?
   calendar/timezone illusion? sloc visibility? A fake shortage solved is a real mess created.
1. **Expedite an existing receipt** (the exception-10 lever): call vendor / production to pull
   the date in. Cheapest, fastest, no new commitments.
2. **Internal stock recovery**: stock elsewhere in QI or blocked that quality can release
   (321 / UD via sap-qm-quality), or in another sloc the process can legitimately use.
3. **Borrow / transfer from another plant**: STO (special procurement 40 logic / UB order) or
   direct 301-family move — with an explicit return-or-replenish agreement if it's a loan, or
   the lending plant inherits the shortage.
4. **Substitute**: alternative material / alternative BOM item — engineering sign-off required,
   never a planner-only decision.
5. **Rush procurement**: new PO with premium price/freight or spot subcontracting — record the
   extra cost; it is the evidence for step 6.
6. **Structural fix if recurring** (3+ occurrences): correct the lying parameter — planned
   delivery time, safety stock/safety time, lot size, source — instead of buying the same fire
   extinguisher again. Log the change.

Decision factors at every step: time-to-availability vs date D · cost · quality status · MOQ ·
pegging (MD09) — who exactly suffers if D slips.

## Frequent diagnostics (starter table)

| Symptom | Likely cause |
|---|---|
| MRP "ignores" a storage location | sloc MRP indicator excludes it |
| SA schedule lines not generated | source-list MRP indicator ≠ 2 → sap-auto-supplier-schedules |
| Everything reschedules after a calendar upload | factory calendar change — expected, review exceptions in bulk |
| Proposals vanish when a sales order is deleted | MTO / consumption logic, by design |
| MRP runs but results look stale | wrong processing key (NETCH missed the change) or run failed → sap-ops-batch-job-monitor |

## Output contract

House 5-step format. MRP explanations always end on the **named parameter** and its current
value. Shortage answers always show the levers considered in order, the chosen one with its
time/cost trade-off, the pegging impact, and (if recurring) the structural fix proposed.
Plant-specific parameter policies are `<COMPANY-SPECIFIC — confirm with employer>`.

## Differential diagnosis

Order won't confirm / COGI → sap-pp-manufacturing-execution · PR→PO conversion and approvals →
sap-mm-procurement · supplier schedule lines, releases, cumulatives →
sap-auto-supplier-schedules · "did the MRP job run" → sap-ops-batch-job-monitor · movement to
physically transfer the stock → sap-mm-inventory-valuation.

## Worked example

**Input:** "MRP non propone niente per il codice X anche se MD04 mostra fabbisogno scoperto."
**Output (sketch):** Parameter walk: MRP type (PD? or ND/VB) → strategy group consuming the
requirement? → requirement type actually MRP-relevant? → sloc of the demand excluded? → material
status blocking procurement? In nine cases out of ten the answer is one row of the lookup
table; name it, show the current value, state who owns the change.

## Example trigger prompts
- "MD04 pieno di eccezioni 10 e 15 dopo il run di stanotte: come le leggo e cosa faccio davvero?"
- "Materiale sotto per la consegna di martedì: expedite, trasferimento da altro plant o rush PO? Guidami nella scelta."
- "Why does MRP create a purchase req for this part instead of a planned order, and twice at that?"

## Changelog
- 2026-06-10 · v1.0 — initial release (Batch 3). Inherits B1 (supply/shortage decision engine ★)
  from the methodology archive, re-grounded on standard ECC MRP mechanics and exceptions.
