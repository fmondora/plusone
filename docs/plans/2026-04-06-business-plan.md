---
title: PlusOne — Business Plan (Business Sociale)
date: 2026-04-06
status: approved
council_session: 2026-04-06-brainstorming-generale
version: 2
---

# PlusOne — Business Plan

## Identità
Business sociale. Si auto-sostiene con margine, ma la missione guida ogni decisione. Il profitto è un mezzo, non il fine.

## Revenue streams

| Stream | Fase 1 | Fase 2 | Fase 3 |
|--------|--------|--------|--------|
| Fee default 5% con opt-down | ✓ | ✓ | ✓ |
| Pay-for-success comunale | | ✓ | ✓ |
| Sponsor locali (badge + report impatto) | | | ✓ |
| Analytics ESG (dati aggregati anonimi) | | | ✓ |

---

## La fee — UX

```
1. Donatore sceglie importo: €10
2. Schermata: "Il tuo piatto sospeso: €10" → DONA
3. Dopo la donazione, seconda schermata:
   "Vuoi dare forza al circuito PlusOne?"
   [€0.50 (5%)] ← default pre-selezionato
   [altro importo]
   [non ora]
4. Due momenti separati. Prima il gesto, poi il sostegno.
```

Fee media effettiva stimata: ~4% (benchmark GoFundMe con default pre-selezionato: ~70% paga).

## Soglia minima donazione

| Regola | Valore | Perché |
|--------|--------|--------|
| Donazione minima | €5 | Sotto €5, costo transazione (€0.35) è >7% |
| Suggerimenti | €5 · €10 · €15 | Tre opzioni, media al centro |
| Custom | Sì, ≥€5 | Libertà con floor |

---

## P&L per fase

### Fase 1 — MVP Sondrio (mesi 1-6)

*Una fonte: fee default 5%*

| Voce | Mese 1-3 | Mese 4-6 |
|------|----------|----------|
| Ristoranti | 5 | 10 |
| Donazioni/mese | 80 | 200 |
| Ticket medio | €10 | €10 |
| Volume donato | €800 | €2.000 |
| Fee (4% effettivo) | €32 | €80 |
| Costi transazione (€0.35×) | -€28 | -€70 |
| Hosting/dominio | -€30 | -€30 |
| **Risultato** | **-€26** | **-€20** |

Quasi break-even. Il tempo del fondatore è investimento, non costo.

### Fase 2 — Scala + Pay-for-success (mesi 7-18)

*Due fonti: fee + pay-for-success comunale*

| Voce | Mese 7-12 | Mese 13-18 |
|------|-----------|------------|
| Ristoranti | 20 | 30 |
| Donazioni/mese | 500 | 800 |
| Volume donato | €5.000 | €8.000 |
| Fee (4%) | €200 | €320 |
| Costi transazione | -€175 | -€280 |
| **Risultato mensile ops** | **+€25** | **+€40** |
| **Bonus annuale pay-for-success** | **+€20.000** (se KPI raggiunti) |

KPI per il Comune:
- 40+ beneficiari attivi
- 500+ pasti/mese
- -20% richieste emergenziali ai servizi sociali

Il pay-for-success non è revenue mensile — è bonus annuale che finanzia lo sviluppo.

### Fase 3 — Multi-città + dati (mese 18+)

*Quattro fonti: fee + pay-for-success + sponsor + analytics*

| Voce | Anno 2 (2 città) | Anno 3 (5 città) |
|------|-------------------|-------------------|
| Ristoranti | 50 | 150 |
| Donazioni/mese | 2.000 | 6.000 |
| Volume donato/mese | €20.000 | €60.000 |
| Fee (4%) | €800 | €2.400 |
| Sponsor (3-6×€500) | €1.500 | €3.000 |
| Analytics ESG (2-10 clienti×€300) | €600 | €3.000 |
| Costi transazione | -€700 | -€2.100 |
| Costi ops (1 persona part-time) | -€1.500 | -€2.500 |
| **Risultato mensile** | **+€700** | **+€3.800** |
| **Pay-for-success annuale** | +€40.000 | +€100.000 |

**Revenue annuale Anno 3**: ~€146k (€46k ricorrente + €100k pay-for-success)

---

## Revenue mix a regime (Anno 3)

| Stream | % | €/anno |
|--------|---|--------|
| Fee donatori (4%) | 28% | ~€29k |
| Pay-for-success | 38% | ~€100k (bonus annuale, non garantito) |
| Sponsor | 12% | ~€36k |
| Analytics ESG | 22% | ~€36k |

Revenue ricorrente garantito (fee + sponsor + analytics): ~€101k/anno
Revenue outcome-based (pay-for-success): ~€100k/anno se KPI raggiunti

---

## Prodotto dati (Analytics ESG)

Il grafo aggregato e anonimizzato di PlusOne come asset:

| Dato | Buyer | Valore |
|------|-------|--------|
| Mappa insicurezza alimentare per quartiere | Comuni, ASL | Policy, allocazione risorse |
| Flussi donazioni per zona/periodo | GDO, catene ristorazione | CSR reporting |
| Efficacia interventi solidali (prima/dopo) | Fondazioni, enti di ricerca | Impact evaluation |
| Benchmark costo per pasto sociale | Regioni, UE | Bandi, policy |

Pricing: €200-500/mese per report trimestrale. Dashboard self-service in fase 3+.

Vincolo etico: mai dati individuali. Mai dati che identifichino beneficiari. Solo aggregati, solo anonimi. Governance aperta su quali dati si vendono.

---

## Pay-for-success — meccanismo

Il Comune non anticipa fondi. Paga a risultato.

| Elemento | Dettaglio |
|----------|-----------|
| KPI concordati ex ante | Beneficiari attivi, pasti/mese, riduzione richieste emergenziali |
| Valutatore indipendente | Ente terzo certifica i KPI |
| Pagamento | Annuale, solo se KPI raggiunti |
| Clausola sunset | Legata ad autosufficienza (revenue autonomo copre 70%) non a scadenza temporale |
| Risparmio pubblico stimato | €25-30k/anno per Comune (buoni cartacei, sportelli, mense) |
| ROI sociale | 1.7-2x |

---

## Sponsor — meccanismo

| Regola | Valore |
|--------|--------|
| Contributo | Fisso, €500/mese |
| Cosa riceve | Badge "Sostenuto da X" + report impatto trimestrale aggregato |
| Cosa NON riceve | Mai governance. Mai dati beneficiari. Mai voce nelle decisioni |
| Uscita | Se cattura valore o viola i vincoli, esce |

---

## Narrativa per attore

| Attore | Narrativa |
|--------|-----------|
| Donatore | "Lasci un piatto sospeso. Se vuoi, dai forza al circuito." |
| Ristoratore | "Il tuo locale nutre la comunità. Ecco quanto conta." |
| Comune | "Risparmiate sui servizi sociali. Pagate solo se funziona." |
| Sponsor | "Il vostro nome accanto all'impatto. Report trimestrale." |
| Buyer dati | "La mappa della solidarietà alimentare. Anonima, aggregata, azionabile." |
| Beneficiario | **Nulla. Non sa che esiste un business plan. Paga come chiunque.** |

---

## Decisioni chiave

| Decisione | Fonte |
|-----------|-------|
| Fee default 5% con opt-down, non opzionale | Elon + Mazzucato |
| Donazione minima €5 | Dalmasso |
| Pay-for-success al posto di matching fund | Cohen |
| Fee separata dalla donazione (due momenti) | Jacqueline |
| Dati come prodotto B2B | Elon |
| Vincolo etico sui dati: solo aggregati e anonimi | Mazzucato |
| Resilienza = densità relazioni, non solo revenue | Capra |
| Il break-even dipende dalla generosità, mai dalla fame | Jacqueline |
