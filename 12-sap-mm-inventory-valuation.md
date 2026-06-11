---
name: sap-mm-inventory-valuation
description: The inventory-management and valuation content skill for SAP ECC - choosing the right movement type and its reversal, stock statuses (unrestricted/QI/blocked) and status transfers, special stocks (subcontracting with the three-actor triangulation, vendor consignment, sales-order and project stock), one-step vs two-step transfers, physical inventory, MM periods, and stock valuation with MM-FI account determination (price control, valuation class, OBYC). Use this skill whenever someone must pick or explain a goods movement ("che movimento uso", "311 o 313?", "storno o reso?"), fix a posting error (M7 021 deficit, M7 053 period, "account determination not possible"), handle subcontracting component flows, run or correct physical inventory, or understand why a posting hit a given G/L account. Do NOT use it for warehouse-execution mechanics like transfer orders, bins and handling units (sap-le-warehouse-shipping), for MRP and planning questions (sap-pp-mrp-shortage), for inspection-lot and QI usage decisions (sap-qm-quality), or for production-order confirmation mechanics (sap-pp-manufacturing-execution).
---

# sap-mm-inventory-valuation

## Mission

Every stock question reduces to four decisions: which **movement type**, against which
**reference**, in which **stock status**, with which **valuation effect**. This skill makes the
four decisions explicit, carries the canonical movement table with reversals, and owns the
MM-FI bridge (OBYC) — because "wrong account" tickets are inventory tickets wearing a finance
costume.

## The movement-type selection method (decide in this order)

1. **Direction** — into stock, out of stock, or transfer.
2. **Reference** — PO? production order? delivery? nothing? The reference picks the family
   (1xx with reference, 5xx without, 3xx transfers, 6xx delivery-driven).
3. **Stock status** — where is it now, where must it land (unrestricted / QI / blocked).
4. **Special stock indicator** — O subcontractor, K vendor consignment, W customer consignment,
   E sales-order stock, Q project stock: the indicator changes valuation and visibility, always
   state it.
5. **One-step vs two-step** — two-step buys in-transit visibility at the cost of a second
   posting; pick it when the truck matters.
6. **Reversal vs return** — a reversal (e.g. 102) cancels a wrong posting; a return (e.g. 122)
   documents a real business return with its reason. Audit trails differ: never "fix" a true
   return with a reversal.

## Canonical movement table (always pair with the reversal)

| Process | Mvt | Reverse |
|---|---|---|
| GR to purchase order | 101 | 102 |
| Return to vendor (ref. PO) | 122 | 123 |
| GR without PO | 501 | 502 |
| GI to production order | 261 | 262 |
| GI to cost center | 201 | 202 |
| Scrapping | 551 | 552 |
| SLoc→SLoc one-step | 311 | 312 |
| SLoc→SLoc two-step | 313 (issue) + 315 (receipt) | 314 / 316 |
| Plant→plant one-step | 301 | 302 |
| Plant→plant two-step | 303 (issue) + 305 (receipt) | 304 / 306 |
| STO with delivery (intra-company) | 641 GI + 101 GR (cross-company: 643) | 642 / 102 |
| GI for sales delivery | 601 | 602 |
| QI → unrestricted | 321 | 322 |
| Blocked → unrestricted | 343 | 344 |
| Blocked → QI | 349 | 350 |
| Initial stock entry | 561 | 562 |
| Physical-inventory difference | 701 (gain) / 702 (loss) | — |
| Components to subcontractor | 541 | 542 |
| Subcontractor consumption at GR | 543 (auto with 101 on item cat L) | — |
| Consignment → own stock | 411 K | — |

Custom/remapped ranges (Z-prefixed, 9xx-style local numbering) are
`<COMPANY-SPECIFIC — confirm with employer>`: check the company-mapper R2 register before
assuming standard semantics.

## Subcontracting — the three-actor triangulation

Before mapping any subcontracting flow, name the three roles explicitly: **component provider**
(your plant), **processor** (subcontractor, holding your O stock), **receiver** (plant taking
the finished part). The roles can be three different org units, and the movement chain changes
with each combination — intra-plant, intra-company, intercompany.

Standard flow: PO item category **L** with BOM → provide components 541 (monitor ME2O) → vendor
processes → GR 101 posts the finished good **and auto-consumes components with 543 from O
stock** → subsequent adjustments for real consumption via MB04. Watchpoints: component
availability at the subcontractor (ME2O is the truth), by-products, scrap agreed vs posted,
and O-stock visibility in MRP. Intercompany subcontracting adds billing/valuation legs — flag
to sap-fico-value-flow-close territory when companies differ.

## Consignment (K)

GR 101-K posts **unvaluated** vendor stock at your site; consumption or 411-K transfer to own
stock creates the liability; settlement via MRKO (no invoice from vendor — self-billed
consignment settlement). Classic ticket: "stock exists but value is zero" → it's K stock,
by design.

## Physical inventory

MI01 create document (freeze book inventory if counting while moving) → MI04 enter count →
MI20 review differences → MI07 post (701/702, accounts via OBYC). Cycle counting via MIBC
awareness. Guardrail: posting differences is a **valuation event** — large differences deserve
a cause analysis (often un-cleared COGI or wrong movements), not a silent MI07.

## MM periods

Only current + previous period are open; M7 053 at posting = period issue → MMRV to check,
MMPV to shift (an irreversible, scheduled operation — never improvised mid-month). Repeated
"back-posting" requests are a process smell worth raising.

## Valuation & account determination (the MM-FI bridge)

- **Price control**: S standard (typical for produced goods) vs V moving average (typical for
  purchased) — actual policy `<COMPANY-SPECIFIC>`; with Material Ledger active the analysis
  path changes (→ sap-co-product-costing).
- **Valuation class** (MBEW) + movement context drive OBYC: **BSX** stock account · **WRX**
  GR/IR clearing · **GBB** offsets with modifiers (VBR consumption, AUF order receipt, VNG
  scrapping, BSA initial entry, INV inventory differences) · **PRD** price differences ·
  **AUM** transfer differences.
- Method for "account determination for entry … not possible" or "wrong account hit": identify
  transaction key + modifier from the error/posting → check material's valuation class → OBYC
  mapping for that key/class → simulate with OMWB. Fix is config or valuation class, both
  transported/owned — name the owner, don't improvise.
- GR/IR housekeeping awareness: F.13 auto-clearing, MR11 for stuck GR/IR — quantities posted
  but never invoiced (or vice versa) live here.

## Frequent errors (starter table)

| Symptom | First check |
|---|---|
| M7 021 deficit of stock | right sloc? right status (QI/blocked)? special stock indicator? pending two-step leg? |
| M7 053 posting period | MMRV / OB52 (FI side) |
| Account determination not possible | valuation class + OBYC key/modifier + OMWB simulation |
| Stock exists but unvaluated | special stock K (by design) |
| Stock "disappeared" between slocs | two-step transfer stuck on 313 without 315 → MB5T-style in-transit view |
| Negative stock | config allows it somewhere — flag, never normalize |

## [S/4] deltas

Material documents in MATDOC (MKPF/MSEG become compatibility views) · MB1A/MB1B/MB1C retired in
favor of MIGO/Fiori · same movement-type semantics.

## Output contract

House 5-step format. Movement recommendations always as: movement + reversal + status effect +
valuation effect + validation report (MB51/MB52/MB5B/MB5T). Account-determination answers
always name key, modifier, valuation class and the owner of the fix.

## Differential diagnosis

Bin/TO/HU mechanics → sap-le-warehouse-shipping · QI stock stuck on an inspection lot →
sap-qm-quality · MRP doesn't see a sloc → sap-pp-mrp-shortage (sloc MRP indicator) ·
confirmation-driven movements failing in COGI → sap-pp-manufacturing-execution · which
transaction → sap-ops-pathfinder.

## Worked example

**Input:** "Devo spostare stock tra due magazzini dello stesso plant ma il camion ci mette un
giorno: 311 o 313/315? E se sbaglio?"
**Output (sketch):** Two-step 313+315: the day in transit stays visible (MB5T logic) instead of
teleporting with 311. Wrong posting → reverse the leg actually posted (314 for the 313, 316 for
the 315). Validation: MB52 both slocs + in-transit view. If the truck time is irrelevant, 311
with 312 as reversal keeps it simple.

## Example trigger prompts
- "GR fatto due volte per sbaglio sullo stesso PO: 102 o 122? Che differenza c'è davvero a livello di audit?"
- "Errore 'account determination for entry 1000 GBB ___ VBR not possible' in MIGO — guidami fino al fix."
- "Componenti dal nostro plant a un terzista che consegna a un altro nostro plant: che giro di movimenti è?"

## Changelog
- 2026-06-10 · v1.0 — initial release (Batch 3). Inherits B2 (movement-type selection method +
  canonical table with reversals) and E5 (three-actor triangulation, applied to subcontracting)
  from the methodology archive.
