# Batch 3 — Trigger test prompts

3 prompt should-fire + 3 near-miss per skill. I confini critici di questo batch: 11↔15
(procurement vs scheduling agreement automotive), 12↔18 (IM vs magazzino fisico), 13↔14
(pianificazione vs esecuzione), 14↔22 (esecuzione vs costing). Diversi near-miss puntano a
skill dei batch futuri: finché non installati, l'atteso è il fallback dell'index (risposta da
conoscenza generale + nome dello skill pianificato).

---

## 11 · sap-mm-procurement

**Should-fire**
1. "Il PO resta senza release strategy, l'approvatore non lo vede proprio — cosa controllo nella classificazione? valore 49.800€"
2. "fornitore ricorrente, ordini ogni settimana: contratto quadro o PO singoli? pro/contro e che document type uso"
3. "why does the PO price differ from the info record?? where does the price actually come from, in what order?"

**Near-miss (NON deve attivarsi)**
1. "Le schedule line verso il fornitore sullo scheduling agreement non si generano dall'MRP" → atteso: `sap-auto-supplier-schedules` (B4; fallback finché non installato)
2. "Errore in MIGO al ricevimento del PO: M7 021 deficit di stock" → atteso: `sap-mm-inventory-valuation`
3. "che transazione per vedere tutti i PO aperti di un fornitore?" → atteso: `sap-ops-pathfinder`

---

## 12 · sap-mm-inventory-valuation

**Should-fire**
1. "devo spostare stock tra due magazzini dello stesso plant ma il camion ci mette un giorno: 311 o 313/315? e gli storni?"
2. "GR fatto due volte per sbaglio sullo stesso PO: 102 o 122? che differenza c'è davvero a livello audit"
3. "error 'account determination for entry 1000 GBB ____ VBR not possible' in MIGO — walk me through to the fix"

**Near-miss (NON deve attivarsi)**
1. "il picking con transfer order LT03 fallisce in magazzino" → atteso: `sap-le-warehouse-shipping` (B5; fallback)
2. "lo stock è fermo in QI, il lotto d'ispezione non si sblocca da ieri" → atteso: `sap-qm-quality` (B4; fallback)
3. "perché MRP non vede lo stock di quel magazzino?" → atteso: `sap-pp-mrp-shortage` (sloc MRP indicator)

---

## 13 · sap-pp-mrp-shortage

**Should-fire**
1. "MD04 pieno di eccezioni 10 e 15 dopo il run di stanotte: come le leggo e cosa faccio davvero, in che ordine?"
2. "materiale sotto per la consegna di martedì: expedite dal fornitore, trasferimento da altro plant o rush PO? guidami"
3. "MRP keeps creating a purchase req for this part instead of a planned order, and somehow TWICE. why?"

**Near-miss (NON deve attivarsi)**
1. "l'ordine di produzione non si lascia confermare, status strano in testata" → atteso: `sap-pp-manufacturing-execution`
2. "ok la PR c'è: chi la approva e con che release strategy quando diventa PO?" → atteso: `sap-mm-procurement`
3. "ma il job MRP notturno è girato stanotte sì o no?" → atteso: `sap-ops-batch-job-monitor`

---

## 14 · sap-pp-manufacturing-execution

**Should-fire**
1. "COGI pieno di M7 021 da tre giorni ma la produzione continua a confermare lo stesso — che casino sto guardando e da dove parto?"
2. "linea ad alto volume super stabile: discrete con production order o repetitive con MFBF? argomentami la scelta"
3. "la conferma CO11N registra ore macchina sballate e il work center ha delle formule strane — guidami"

**Near-miss (NON deve attivarsi)**
1. "WIP e varianze dell'ordine non tornano a fine mese, il settlement fa cose strane" → atteso: `sap-co-product-costing` (B6; fallback)
2. "perché MRP ha creato due planned order doppi per lo stesso fabbisogno?" → atteso: `sap-pp-mrp-shortage`
3. "il lotto d'ispezione creato dalla conferma è bloccato e non si fa la UD" → atteso: `sap-qm-quality` (B4; fallback)

---

### Nota di lettura
Il near-miss 12.3 e il 13.1/13.3 testano il confine più sottile del batch (visibilità stock:
parametro MRP vs posting IM). Se vedi attivazioni incrociate lì, la correzione va nelle frasi
"Do NOT use…" delle due description — segnalamelo e le affilo.
