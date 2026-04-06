---
date: 2026-04-06
topic: Brainstorming generale — come dovrebbe funzionare PlusOne
type: consiglio completo
rounds: 3
sages: [DALMASSO, ELON, MAZZUCATO, COHEN, LUCCHINI, JACQUELINE, CAPRA]
outcome: design approvato
---

# Sessione del Consiglio — 2026-04-06

## Questione
Come dovrebbe funzionare PlusOne? Brainstorming generale su flusso, meccanica, UX, modello, primi passi.

## Round 1 — Esplorazione aperta
Tutti e 7 i saggi convocati in parallelo.

### Convergenza
Tutti convergono su: la dignità del beneficiario è il design problem centrale.

### Tensioni emerse
1. Intermediario: ELON (elimina non profit) vs LUCCHINI/JACQUELINE (è accompagnamento)
2. Trasparenza vs dignità: COHEN (misura tutto) vs JACQUELINE (tracciabilità = nemico dignità)
3. Startup vs infrastruttura: DALMASSO (MVP, QR) vs MAZZUCATO (governance pubblica)
4. Segnale vs privacy: CAPRA (loop donatore) vs JACQUELINE (non esporre beneficiario)

### Domande chiave
1. Come chiudere loop donatore→impatto senza violare dignità?
2. Non profit: layer da eliminare o cuore del sistema?
3. Come rendere pagamento solidale indistinguibile da qualsiasi altro?

## Round 2 — Francesco propone: beneficiario paga con Satispay
Francesco: il beneficiario riceve i soldi sul suo Satispay e paga come chiunque. La non profit attesta chi è il beneficiario.

### Reazioni
- DALMASSO: approva, ma chiede pre-funding vs rimborso
- ELON: il float è il costo nascosto
- MAZZUCATO: chi governa la riconciliazione? Infrastruttura pubblica
- COHEN: dignità vs verificabilità — puoi avere entrambe?
- LUCCHINI: trasparenza verso ristoratore è altrettanto dignità
- JACQUELINE: "questo cambia tutto" — ma dove mettete la cura se togliete lo sguardo?
- CAPRA: feedback sul flusso, mai sulla persona

### Nuove tensioni
- Float finanziario (risolto poi con pre-funding)
- Dignità vs verificabilità (risolto con hash anonimi + metriche aggregate)
- Anonimato vs cura (risolto: cura è offline, nella relazione non profit)
- Ristoratore cieco vs partecipe (risolto con dashboard aggregata + badge)

## Round 3 — Pasti sospesi locali + ristorante→ristorante
Francesco propone: il ristorante dichiara pasti sospesi, parte locali parte distribuiti. E ristorante→ristorante.

### Decisioni
- DALMASSO: pasti locali nel MVP, ristorante→ristorante in v2
- CAPRA: locale e distribuito competono per stessa risorsa → serve vincolo
- JACQUELINE: contatore visibile solo al ristoratore, mai pubblico

## Outcome
Design approvato con Approccio A (Satispay solidale) + Canale B locale + vincolo 50% minimo distribuito. Ristorante→ristorante parcheggiato in v2.

Design doc: `docs/plans/2026-04-06-plusone-design.md`
