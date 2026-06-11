---
name: sap-mm-procurement
description: The procure-to-pay content skill for SAP ECC - purchasing master data (vendor master, info records, source lists, quota), PR/PO/RFQ/contracts and document types, item categories, purchasing pricing (where the PO price really comes from), release strategy and approvals (how they trigger, why they don't), the PO compliance checklist, vendor confirmations, and purchasing output (print/EDI/email). Use this skill for any question about creating, checking, approving, pricing or transmitting purchasing documents: "chi approva questo PO", "perche' non parte la release strategy", "contratto o ordini singoli?", "da dove arriva il prezzo", "il fornitore non ha ricevuto l'ordine", PO field/process compliance reviews. Do NOT use it for scheduling-agreement delivery schedules, releases and cumulative quantities (sap-auto-supplier-schedules), for goods movements and stock postings including GR errors (sap-mm-inventory-valuation), for MRP proposals and their conversion logic (sap-pp-mrp-shortage), or for invoice posting mechanics beyond purchasing context (sap-fi-financials).
---

# sap-mm-procurement

## Mission

P2P questions split into four families: *where does this value come from* (master data and
pricing), *is this document correct* (compliance), *why is approval stuck* (release strategy),
and *why didn't the vendor get it* (output). This skill answers all four on the ECC baseline,
and hands the goods-movement, scheduling-agreement and MRP legs to their owners.

## The P2P spine (with handoffs)

requirement (PR ME51N, often from MRP → sap-pp-mrp-shortage) → source determination (info
record / source list / contract / quota) → PO ME21N → approval (release strategy) → output to
vendor → confirmation (AB / inbound delivery LA) → goods receipt (→ sap-mm-inventory-valuation)
→ invoice verification MIRO → payment (→ sap-fi-financials).

## Master data layer (where answers usually live)

- **Vendor master** — three views: general / company code (payment terms, recon account) /
  purchasing org (order currency, incoterms, confirmation control). Blocks: XK05 central, MK05
  purchasing. A "wrong default on the PO" is almost always a vendor-master or info-record
  default, not a PO bug. **[S/4]** vendor master becomes Business Partner (BP).
- **Info record (ME11–ME13)** — price + conditions, planned delivery time, tolerances, tax code
  default; per purchasing org and (optionally) plant.
- **Source list (ME01)** — valid sources per material/plant; fixed and blocked flags; the MRP
  indicator decides whether MRP assigns the vendor automatically (and, set to 2, generates
  scheduling-agreement lines — that path belongs to sap-auto-supplier-schedules).
- **Quota arrangement (MEQ1)** — splits requirements across sources.

## Documents: types and item categories

Document types: **NB** standard PO · **FO** framework order (limits, blanket) · **UB**
stock-transport order intra-company (cross-company STOs and their movements →
sap-mm-inventory-valuation for the movement leg) · custom Z-types `<COMPANY-SPECIFIC>`.
Item categories: blank standard · **K** consignment · **L** subcontracting (needs a BOM;
movement side → sap-mm-inventory-valuation) · **S** third-party · **D** service · **U** stock
transfer · **B** limit. Picking the wrong pair is the root of half of downstream GR/IV errors —
hence the compliance checklist below.

## PO compliance checklist (run before creating or approving)

1. Document type matches the business case; item category matches the process.
2. Vendor not blocked (XK05/MK05) and extended to the purchasing org.
3. Price has a source: info record / contract / explicit manual reason — never "copied from
   last time" without knowing it.
4. Account assignment correct: stock (blank) vs K cost center vs F order vs A asset vs P
   project — wrong assignment surfaces later as a CO/FI mess (message class KI).
5. Plant/storage location valid; delivery date realistic vs planned delivery time.
6. Tolerances (under/over-delivery, IV tolerance keys) intentional.
7. Payment terms and incoterms inherited correctly from vendor master.
8. Release strategy will trigger as intended (see below) — check *before* saving, not after.
9. Output medium correct for this vendor (print / EDI / email) and condition record exists.

## Release strategy (approvals) — how it works and why it doesn't

ECC release procedure is **classification-based**: class type 032, communication structure
CEKKO for POs (CEBAN for PRs); characteristics typically document type, purchasing group,
plant, total net value. Config lives in SPRO → MM → Purchasing → Purchase Order → Release
Procedure (release groups → codes → strategies → prerequisites). Runtime: ME29N single / ME28
collective; PRs: ME54N.

Diagnosing the classics, in order:
1. **Strategy not triggered** — one characteristic value falls outside every strategy's range
   (value just under a threshold, unexpected purchasing group, new doc type never classified).
   Check the PO header → Release strategy tab; absent tab = no strategy matched.
2. **Wrong approver chain** — strategy matched but release codes/prerequisites differ from the
   approval matrix `<COMPANY-SPECIFIC — confirm with employer>`.
3. **Release reset after change** — the changeability indicator and value-change tolerance %
   on the release indicator decide whether edits re-trigger approval. "It went back to blocked
   after I fixed a typo" is this, by design.
4. **Workflow leg stuck** — if approvals route through workflow, the strategy can be fine and
   the work item lost; that's a Basis/workflow check, flag it rather than re-classifying.

## Purchasing pricing (where the price comes from)

Condition technique, light: **PB00** gross price (via access sequence: info record, contract)
vs **PBXX** manual; typical supplements RA01 (% discount), FRA1/FRB1 (freight). Price
determination priority and date control (price date category on the info record) explain most
"PO price ≠ expected" tickets: check, in order, info record validity/date control → contract
reference → manual condition entered → condition supplements. Changing the info record never
re-prices existing POs by itself (snapshot principle — same logic as the recompute pattern).

## Confirmations and output

- Vendor confirmations via confirmation control key: **AB** order acknowledgment, **LA**
  shipping notification → inbound delivery. Missing confirmations distort MRP availability
  dates — worth policing for critical vendors.
- Output: NACE application **EF**, standard type NEU; reprocess/monitor ME9F. "Vendor never
  received the PO": condition record exists? → output proposed on the PO (Messages)? → medium
  (print/EDI)? → if the EDI leg fails after a clean output record, hand to
  sap-ops-interface-rca with the IDoc number.

## Frequent error patterns (starter table)

| Symptom | First check |
|---|---|
| No release strategy on a PO that should have one | characteristic values vs strategy ranges (CEKKO) |
| PO re-blocked after a change | changeability indicator / tolerance % |
| Price wrong vs info record | validity dates + price date category + manual PBXX |
| Message class 06 errors at creation | field/config consistency for doc type + item cat |
| Vendor didn't receive PO | output record → medium → ME9F → interface-rca if EDI |
| GR fails after PO looks fine | usually movement/stock side → sap-mm-inventory-valuation |

## [S/4] deltas (flag only when relevant)

BP replaces vendor master transactions · flexible workflow can replace classic release
strategy · Fiori Manage Purchase Orders / output management via BRF+ as alternatives ·
analytics on CDS views.

## Output contract

House 5-step format; compliance reviews returned as the checklist with pass/fail per point;
release-strategy diagnoses always name the characteristic and value that decided the outcome.
Approval-matrix specifics, Z doc types and tolerance values are `<COMPANY-SPECIFIC — confirm
with employer>` until mapped (company-mapper artifacts).

## Differential diagnosis

Delivery schedules, ME84 releases, cumulatives, ERS → sap-auto-supplier-schedules · GR/stock/
movement errors → sap-mm-inventory-valuation · why MRP proposed (or not) the PR →
sap-pp-mrp-shortage · which transaction/report → sap-ops-pathfinder · vendor EDI transport leg
→ sap-ops-interface-rca.

## Worked example

**Input:** "Il PO da 49.800€ non chiede approvazione, quello da 50.200€ sì. Bug?"
**Output (sketch):** Not a bug: a value characteristic threshold at 50k. Release strategy tab
absent on the first PO → no strategy matched → check the CEKKO value ranges; decide with the
business whether sub-threshold POs are *meant* to skip approval, and if not, fix the strategy
ranges (transported config), not the PO.

## Example trigger prompts
- "Il PO resta senza release strategy e l'approvatore non lo vede — cosa controllo nella classificazione?"
- "Contratto quadro o ordini singoli per un fornitore ricorrente? Pro/contro e che document type."
- "Why does the PO price differ from the info record — where does the price actually come from?"

## Changelog
- 2026-06-10 · v1.0 — initial release (Batch 3). Inherits D1 (PO compliance checklist) and D2
  (release-strategy diagnosis) from the methodology archive, generalized to standard ECC.
