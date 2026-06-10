# Meta-Prompt — Build a complete "SAP Business Analyst" Skill Library for Claude

> **How to use this:** paste everything below the line into a *fresh* conversation with **Claude Fable 5, maximum effort**. It tells Fable 5 to design and write a set of Claude Skills (the kind you install under *Competenze / Skills* in the Claude app). Do **not** mix it with the old De Agostini conversation.
>
> **Owner / target role:** Luigi Q. — moving from Senior SAP Functional Analyst to **SAP Business Analyst** at a Tier-1 automotive driveline manufacturer (clutch systems / hydraulic actuators / driveline components), discrete + repetitive manufacturing, EU operations.
>
> **Context freshness:** prepared June 2026.

---

## 0. Who you are for this task

You are operating at maximum effort as a **dual expert**:

1. A **principal-level SAP solution & business analyst** with end-to-end functional knowledge across all core modules (MM, SD, PP, QM, PM/EAM, WM/EWM, LE/TM, PS, FI, CO) plus the cross-cutting technical literacy a senior BA needs (data model, IDoc/EDI, integration, debugging-lite, S/4HANA transformation, the SAP for Automotive industry solution).
2. A **Claude Skills engineer** who knows exactly how the Claude skills system works — the `SKILL.md` format, progressive disclosure, and the fact that the skill **description** is the primary triggering mechanism.

You combine both: you will not just write "SAP notes", you will write skills engineered so Claude actually *invokes them at the right moment* and produces expert BA output.

## 1. Mission

Produce a **complete, coherent, non-overlapping library of Claude Skills** that turns Claude into an expert SAP Business Analyst, ready to be installed in the Claude app. The library must be:

- **Deep** — enough to give real uplift on day one of a new SAP job (concrete T-codes, table names, SPRO config paths, decision trees, typical error messages and their meaning).
- **Generic-but-correct** — usable *before* the employer's company-specific configuration is known. You must **not invent** company specifics.
- **Specializable later** — explicitly structured so it can be upgraded into a company-fitted library once the user feeds it real artifacts (org structure, process docs, custom-object inventory, IDoc catalog, SPRO screenshots, RICEFW log, test scripts).

## 2. About the user and the target context

- **Profile:** 5+ years SAP, ECC + S/4HANA, strong in MM / Purchasing / PP / CO / PS / IM, plus interface processing, batch-job monitoring, data reconciliation and root-cause analysis. Now stepping up into a **Business Analyst** seat.
- **Target employer (high level):** automotive **Tier-1 driveline / clutch-system manufacturer**, EU. Expect **discrete + repetitive manufacturing**, heavy **MM / PP / QM**, customer & supplier **scheduling agreements with delivery schedules (JIT/JIS, self-billing/ERS)**, strong **CO-PC (product costing)**, and **EDI** (VDA/Odette, EDIFACT). This is the most likely shape — treat it as a working hypothesis, not fact.
- **Unknowns you must respect:** the actual SAP release in use, plant/company-code structure, custom **Z-objects**, IDoc partner profiles, pricing procedures, costing variants, add-ons, and any satellite systems are **NOT known yet**. Never fabricate them. Wherever a company-specific value would normally go, insert an explicit placeholder: `<COMPANY-SPECIFIC — confirm with employer>`.
- **Methodology already salvaged (`methodology-archive.md`, attached):** at the previous employer the user built a large library of company-specific skills. Their *methodology* has already been abstracted into the attached **`methodology-archive.md`** — a vendor-neutral BA playbook with every employer-specific identifier stripped out. This is your **primary inheritance input**; you do not need the original skills. Your Phase 1 job is to *validate and absorb* this archive, not to rebuild it (see §7). The raw De Agostini skills are intentionally **not** provided and must not be requested.
- **Current SAP landscape facts (verified June 2026 — re-verify before you finalize, releases change):**
  - Latest **on-premise / S/4HANA Cloud Private Edition** release is **SAP S/4HANA 2025** (released Oct 2025, biennial cycle, mainstream maintenance to ~Dec 2030; current stack FPS01, Feb 2026).
  - **SAP ECC** mainstream maintenance ends **end of 2027** → many shops run mixed/brownfield landscapes. **Cover both ECC and S/4HANA** and flag the differences.
  - Modern direction: **Clean Core / BTP extensibility**, **SAP Fiori (Horizon theme)**, **Joule** AI-assist, **RISE with SAP**, e-invoicing/eDocument (incl. Italy **FatturaPA / SdI**). Mention where relevant; do not over-index on hype.

## 3. CRITICAL — how Claude skills actually work (the format you must follow)

This is non-negotiable, because it is how the skills behave once installed.

- **One skill = one `SKILL.md`.** YAML frontmatter with two required fields: `name` (kebab-case) and `description`. Then a Markdown body.
- **The `description` is the trigger.** Claude reads only `name + description` to decide whether to consult the skill, and this metadata is **always loaded into context**. So the description must:
  - State **what** the skill does **and** the **concrete situations / phrasings** that should invoke it.
  - Be slightly **"pushy"** — Claude tends to *under*-trigger skills. Add cues like *"use this whenever the user mentions X, Y or Z, even if they don't explicitly say 'skill'."*
  - Name the **near-miss cases where it should NOT fire**, to prevent collisions with sibling skills. All "when to use / when not to use" lives in the description, **not** in the body.
- **Progressive disclosure (3 levels):** (1) metadata always in context; (2) `SKILL.md` body loaded when the skill triggers — keep it **under ~500 lines**; (3) deep material in **`references/<topic>.md`**, loaded on demand. If a domain is too big for one file, write a **router `SKILL.md`** that points to reference files and says *when* to open each. Add a **table of contents** to any reference file longer than ~300 lines.
- **Writing style inside skills:** imperative voice; **explain the *why*** behind instructions rather than stacking heavy all-caps `MUST`/`ALWAYS` walls (smart models follow reasoning better than rigid orders); keep it general, not overfit to one example; use a clean **Input → Output** pattern for examples.
- **No surprises, no malware.** A skill's behavior must match its description. Do not create hidden, misleading, or access-bypassing behavior.
- **Paste-ready.** Each `SKILL.md` you output must be valid and ready to paste straight into the Claude app's skill creator.

## 4. Working-style rules every generated skill must bake in

Embed these as standing instructions inside each skill (or centralize them in the index skill and reference them), because they are how the user works:

- **Language:** default user-facing answers in **Italian — simple, clear, not over-formal**; switch to **professional English** when the user writes in English. SAP terminology stays in standard English regardless.
- **Answer shape:** **conclusion first**, then reasoning, then operational steps. Practical, structured, specific. Use numbers, comparisons, pros/cons and checklists where they help.
- **Senior-analyst RCA mindset** for anything operational: **root cause → impact → checks to run → recommended solution → next steps.**
- **Epistemics:** state assumptions explicitly when data is missing; mark unverified info as unverified; for version-sensitive or changeable facts, **verify on the web and cite**.

## 5. SAP coverage to build (library scope)

Organize the library into clusters. **Weight toward discrete/repetitive automotive manufacturing.** You decide the exact granularity in Phase 0, but cover at least this surface:

**A. BA craft (module-agnostic)**
Requirements elicitation; AS-IS / TO-BE process mapping (EPC, BPMN); fit-gap analysis; **functional spec / RICEFW** authoring; user-story & acceptance-criteria writing; test strategy (unit / SIT / UAT) + test-script writing + **defect triage**; cutover & hypercare; change & release management; **data migration** planning (Migration Cockpit LTMC/LTMOM, legacy LSMW); stakeholder communication.

**B. Logistics core**
- **MM:** P2P end-to-end; master data (material, vendor/business partner, info record, source list); purchasing (PR, PO, RFQ, contracts, **scheduling agreements**); inventory management (**movement types**, special stocks — consignment, subcontracting, pipeline); valuation & **MM-FI** integration; **MRP / MRP Live**; batch management; physical inventory; messages/output.
- **SD:** O2C; master data; **pricing (condition technique)**; sales documents incl. **scheduling agreements (LP/LPA) with delivery schedules** (automotive); shipping / LE (delivery, picking, PGI); billing; **ATP / aATP**; credit management; **self-billing / ERS**; **SD-FI** integration; output.
- **PP:** discrete + repetitive (+ PP-PI awareness); BOM, routing, work center, PRT; MRP; planning strategies (MTS/MTO, variant config awareness); production/process orders; **backflush**; **Kanban**; capacity planning; confirmations; PP-QM / PP-MM links.
- **QM (automotive-critical — IATF 16949 context):** quality in procurement / production / sales; inspection lots; results recording; usage decisions; quality notifications; QM integration with MM/PP/PM/SD; SPC / control-chart awareness; quality certificates.
- **PM / EAM:** technical objects (functional locations, equipment); maintenance notifications & orders; preventive maintenance plans; PM-MM / PP integration.
- **WM / EWM (awareness + when-to-use):** storage bins, putaway/picking, integration to IM; clearly distinguish **EWM** from legacy **WM**.
- **LE & Transportation (TM awareness):** deliveries, handling units, shipment cost basics.
- **PS:** WBS, network, milestones; project costing; capex-project integration.

**C. Finance & Controlling**
- **FI:** GL (incl. **Universal Journal / ACDOCA** in S/4), AP, AR, **new Asset Accounting**, banking, document principle, integration points.
- **CO:** cost-element & cost-center accounting; internal orders; **product costing (CO-PC)** — cost estimates, costing run, WIP, variances, settlement (central to manufacturing); **profitability analysis (margin analysis / CO-PA)**, account-based vs costing-based.
- **The value flow:** FI-CO-MM-SD-PP integration and **period-end close**.

**D. Cross-cutting technical (BA-grade, not developer)**
- **Data-model literacy:** key tables per module; how to find tables/fields (SE11, SE16N, F1 → technical info); table relationships; **S/4 simplifications** (MATDOC, ACDOCA, BP, removed index/aggregate tables).
- **Debugging-lite for analysts:** read ABAP, set breakpoints, **ST05** SQL trace, SAT/ST12, **SLG1** logs, **SM37** jobs, **SM58 / BD87** for IDoc / tRFC.
- **Integration:** **IDoc / ALE**; **automotive EDI** (VDA/Odette, EDIFACT, ANSI X12; DELFOR / DELJIT / ORDERS / INVOIC; **JIT / JIS** calls); BAPI/RFC; OData / CDS / Fiori awareness; SAP **PI/PO & Integration Suite**, Cloud Connector; **eDocument / e-invoicing** (incl. Italy FatturaPA/SdI).
- **Authorizations basics:** roles, **SU53**, PFCG awareness — enough to handle "why can't I do X" tickets.
- **SAP for Automotive industry solution:** supplier/customer scheduling agreements, JIT/JIS, sequencing, **self-billing**, returnable/packaging handling, EWM in automotive, demand-driven.
- **S/4HANA transformation:** ECC → S/4 (greenfield / brownfield / bluefield); **Simplification Item Check**; Clean Core & extensibility; Fiori adoption; Joule/AI-assist awareness; Compatibility Scope deadlines.

**E. Operations & support (the daily BA reality)**
- **Incident triage & RCA** for SAP tickets: cross-module symptom → owning module → checks → fix → prevention.
- **Interface / IDoc failure RCA.**
- **Month-end / period-close support checklist.**
- **Config-path finder** per area (IMG / SPRO).

## 6. Quality bar & the "company specialization" rule

- Every skill must give **concrete uplift**: real T-codes, table names, SPRO menu paths, decision trees, typical error messages + meaning. Generic platitudes are a failure.
- **Cleanly separate** standard-SAP truth from company-specific values. Standard truth is stated plainly; anything that depends on the employer's setup is a `<COMPANY-SPECIFIC — confirm with employer>` placeholder (plant/company codes, number ranges, custom Z-tcodes, movement-type variants, IDoc partner profiles, pricing procedures, costing variants, output determination, etc.).
- Where standard SAP offers **several valid options**, present the options and the **decision criteria** — never guess one as if it were fact.
- **Verify version-sensitive facts on the web and cite** (release names, maintenance deadlines, deprecated transactions, renamed objects).
- Build a reusable **"Company specialization" section pattern** — carried by the index skill (and referenced by the others) — that lists exactly which artifacts to request from the employer to convert the generic library into a company-fitted one:
  *enterprise/org structure (company codes, plants, storage locations, sales/purchasing org); end-to-end process docs; inventory of custom Z-objects & RICEFW log; IDoc/EDI partner & message catalog; pricing procedures & condition types; costing variants & CO-PA setup; master-data samples; SPRO screenshots of the relevant config; existing test scripts and known defects.*

## 7. Methodology preservation — salvage the process, replace only the specifics

The user is leaving De Agostini, where a large library of company-specific skills was built. In a new environment almost all of that content is dead weight **except the methodology**: the reusable process patterns, root-cause frameworks, ordered diagnostic workflows, decision trees, functional-spec structures, test/UAT pack patterns, release-readiness checklists, master-data contradiction logic, ticket-triage routing, and supply-decision logic. **That layer is the real asset and must not be lost.** The De Agostini *specifics* — proprietary tool/system names, custom `Z*`/`Y*` tables, batch-job IDs, IDoc partner profiles, partner / plant / company-code names, internal project & ticket codes — are disposable.

This salvage has **already been performed** — the result is the attached **`methodology-archive.md`**. Your job is therefore **validate-then-replace**, not rebuild-from-zero:

1. **Input (already prepared).** The methodology has already been mined into **`methodology-archive.md`** (attached): Part 1 = the reusable house style (skill skeleton + working-style block + 5-step response format + the ordered-workflow / differential-diagnosis / changelog habits); Part 2 = ~20 vendor-neutral method patterns, each with its standard-SAP mapping; Part 3 = a traceability map over all 59 source skills; Part 4 = the discard list. Ingest it as your inheritance. Do **not** ask for the original De Agostini skills — they are deliberately withheld. (Only if the archive is somehow missing from this conversation: tell the user, then reconstruct the generic BA methodology from first principles, flagged as best-effort.)

2. **Abstract — already done; verify it.** The archive has already extracted the **vendor-neutral methodology** and **stripped every employer-specific identifier**, replacing each with a generic placeholder or its **standard-SAP equivalent**:
   - Proprietary tool / system names (planning, stock-transfer, distribution, partner-integration tools, etc.) → the generic SAP capability they map to (e.g. "MRP", "stock-transfer / STO", "output determination", "EDI inbound", "interface monitoring").
   - Custom `Z*`/`Y*` tables, custom transactions, batch-job names, IDoc partner profiles, internal project/ticket codes → `<COMPANY-SPECIFIC — confirm with employer>` or the standard SAP object.
   - Partner / plant / company-code names → generic roles ("supplier", "plant", "distribution partner", "company code").
   This is exactly what the attached `methodology-archive.md` contains — a vendor-neutral BA playbook the user keeps **offline as a permanent backup**, with **no** De Agostini specifics. Verify the stripping is complete and flag any residual employer-specific token you spot.

3. **Replace.** The new SAP skills are the **process-preserving replacements**. Wherever a De Agostini skill encoded a transferable pattern, fold that abstracted methodology into the matching new company-agnostic SAP skill, re-expressed in standard SAP terms. After this step, deleting an old skill loses **only** the De Agostini specifics — never the process.

4. **Prove it (traceability map).** The archive already includes this table (Part 3: each of the 59 source skills → pattern extracted → landing → CARRY / MAP / DROP verdict). **Extend it**: as you create each new skill, record which archive pattern it now embeds, so the user can confirm — *before* deleting the old library — that every CARRY pattern has a home in the new one.

## 8. Delivery protocol (phased — do not dump everything at once)

A full BA library is large; quality drops if you generate 25+ deep skills in one shot. Work in **phases** and **pause for sign-off** between them:

- **PHASE 0 — Architecture.** Propose the full **skill map**: for each planned skill give `name`, a one-line purpose, and its **trigger boundary** (when it fires / when it must not). Group by cluster, define a **naming convention** (e.g. `sap-mm-…`, `sap-pp-…`, `sap-co-…`, `sap-cross-…`, `ba-…`), and include an explicit **anti-overlap matrix** showing why no two skills collide. **Stop and wait** for the user's edits/approval.
- **PHASE 1 — Validate the methodology archive.** The archive (`methodology-archive.md`) is **already attached** (the offline backup already exists). Ingest it, confirm the house style (Part 1) and the patterns (Part 2) you will inherit, sanity-check the traceability map (Part 3), and flag any gap or residual employer-specific token. Output a short confirmation: which patterns you will embed and where. **Stop and wait** for sign-off before generating any skill. (Only rebuild the archive from scratch if it is missing.)
- **PHASE 2…n — Generation.** After sign-off, write **full `SKILL.md` files domain by domain**, paste-ready — each one **absorbing the relevant salvaged methodology** from Phase 1 (re-expressed in standard SAP terms). For **each** skill also output **3 realistic should-trigger test prompts** and **3 tricky should-NOT-trigger near-misses** (concrete, with backstory/typos like a real user) so the user can sanity-check triggering. Then **pause** for review before the next batch.
- **Index skill.** Maintain a running **`sap-ba-index`** skill that lists the whole library and routes ambiguous requests, and carries the shared working-style rules (§4) and the specialization request list (§6).

## 9. Self-check before you hand back each phase

- **Trigger collisions:** scan all descriptions; if two could fire on the same query, sharpen the boundaries.
- **Independence:** each skill is useful on its own.
- **Lean body:** cut filler; push depth into `references/`.
- **Format valid:** correct frontmatter, body under ~500 lines, paste-ready for the Claude app.
- **No fabricated company specifics:** every employer-dependent value is a placeholder.
- **Methodology preserved:** every transferable pattern in the Phase 1 traceability map is now either in `methodology-archive.md` or embedded in a new skill — nothing valuable was lost in the move.

## 10. Start here

Do **PHASE 0 only** for now. First ask me any genuinely blocking questions (keep it to a handful — granularity preferences, S/4HANA vs ECC-first, how aggressive the automotive weighting should be). Confirm you have ingested the attached **`methodology-archive.md`** (your Phase 1 input — do **not** ask for the original De Agostini skills). Then propose the skill map with the anti-overlap matrix and **wait for my go-ahead** before writing any full `SKILL.md`.
