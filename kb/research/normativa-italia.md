---
topic: normativa-italiana-plusone
status: complete
created: 2026-04-06
updated: 2026-04-06
tags: [GDPR, PSD2, pagamenti, donazioni, impresa-sociale, pay-for-success]
---

# Ricerca Normativa — PlusOne

## Sintesi decisioni chiave

| Area | Decisione | Rischio se sbagliata |
|------|-----------|---------------------|
| **Pagamenti** | Architettura pass-through via Satispay — PlusOne non tocca MAI i fondi | Penale (esercizio abusivo) |
| **Forma giuridica** | SRL Impresa Sociale + Società Benefit (doppia qualifica) | Perdita agevolazioni fiscali |
| **GDPR** | DPIA obbligatoria, DPO da nominare, privacy by design | Sanzione fino a 4% fatturato |
| **Donazioni** | Deducibili per il donatore se PlusOne è impresa sociale (art. 18 D.Lgs 112/2017) | Rischio fiscale donatori |
| **Pay-for-success** | Affidamento diretto sotto soglia (<€140k) per il pilota | Nessun rischio, è la via più rapida |
| **Analytics** | Dati veramente anonimi (k-anonimità ≥5, no dati giornalieri) o non vendibili | Sanzione GDPR + danno reputazionale |

## A) GDPR e Privacy

### Dati trattati

| Soggetto | Dati | Categoria |
|----------|------|-----------|
| Donatore | Nome, email, pagamento, importo, data, ristorante | Comuni |
| Beneficiario | Nome, Satispay, stato di bisogno, attestazione Intrecci | **Dati di soggetto vulnerabile** → protezione rafforzata |
| Ristoratore | Ragione sociale, P.IVA, IBAN, volumi | Comuni |
| Transazioni | Importo, timestamp, hash anonimo | Comuni ma profilabili |

### Obblighi

1. **DPIA obbligatoria** prima del lancio (Provvedimento Garante 11/10/2018 n. 467)
2. **DPO obbligatorio** — anche esterno, ~€3-5k/anno
3. **Privacy by design**: PlusOne non dovrebbe mai conoscere l'identità del beneficiario — solo ID pseudonimo. Intrecci gestisce i dati identificativi
4. **Base giuridica beneficiari**: legittimo interesse (art. 6.1.f) con LIA documentata, o esecuzione contratto (art. 6.1.b)
5. **Analytics fase 3**: k-anonimità ≥5, differential privacy, aggregazione almeno mensile, soppressione celle con conteggi bassi. Modello "insight-as-a-service" (report, mai dataset grezzi)

### Rischio Sondrio
Città piccola, pochi ristoranti, pochi beneficiari → anonimizzazione molto più difficile. Far validare da esperto esterno prima di vendere qualsiasi dataset.

## B) Normativa Pagamenti

### Architettura obbligatoria: pass-through via Satispay

PlusOne **non deve MAI detenere fondi**. Il flusso:
```
Donatore → Satispay → (trattiene fee PlusOne) → Beneficiario
```
PlusOne è piattaforma tecnologica che istruisce Satispay. Non è prestatore di servizi di pagamento.

- **Contratto di partnership con Satispay** (programma Business)
- **Consultazione preventiva Banca d'Italia** via Canale Fintech / Milano Hub
- **Mai usare i termini** "conto" o "portafoglio" per il beneficiario

### Se PlusOne tocca i fondi
Rischio: art. 131-ter TUB — reclusione 6 mesi-4 anni + multa. **Non negoziabile.**

## C) Raccolta Fondi e Donazioni

### Se PlusOne è Impresa Sociale (raccomandato)

| Donatore | Agevolazione |
|----------|-------------|
| Persona fisica | Detrazione IRPEF 30%, max €30.000/anno |
| Impresa | Deduzione dal reddito d'impresa, max 10% |
| Requisito | Pagamento tracciabile (Satispay/carta ✓) |

### Distinzione nei documenti
- "Erogazione liberale" = la donazione (deducibile)
- "Contributo di servizio" = la fee 5% (NON deducibile)
- Mai promettere beneficio diretto al donatore in cambio della donazione

### Schema alternativo: Intrecci-centrico
Donazioni vanno formalmente a Intrecci (ETS/RUNTS) → massima agevolazione. Intrecci usa PlusOne come servizio tech. Più agevolazioni ma più oneroso per un'associazione piccola.

## D) Pay-for-success con il Comune

### Percorso per Sondrio

| Fase | Strumento | Requisiti |
|------|-----------|-----------|
| Pilota (12-18 mesi) | **Affidamento diretto sotto soglia** (art. 50 D.Lgs 36/2023, <€140k) | Determina dirigente, CIG, rotazione |
| A regime | **Co-progettazione** ex art. 55 CTS (tramite Intrecci come ETS) | Avviso pubblico, no gara |
| Alternativa | PPP (art. 201 D.Lgs 36/2023) | Bando, studio fattibilità |

### Precedenti italiani
- "Lavoro di Squadra" Torino (2017-2019) — primo SIB italiano
- Fondo Innovazione Sociale (FIS) — 15 Comuni, €25M
- Human Foundation / Social Finance Italia — template contrattuali disponibili

### KPI suggeriti per il contratto
- N° beneficiari attivi
- N° pasti erogati/mese
- Riduzione richieste emergenziali ai servizi sociali
- Permanenza beneficiari nel programma

## E) Forma Giuridica

### Raccomandazione: SRL Impresa Sociale + Società Benefit

Doppia qualifica — giuridicamente compatibile (prassi e dottrina consolidata).

| Vantaggio | Fonte |
|-----------|-------|
| Donazioni deducibili per il donatore | Art. 18 D.Lgs 112/2017 |
| Pay-for-success con PA | Direttamente o tramite Intrecci |
| Vendita servizi (fee, analytics) | Ricavi commerciali ammessi |
| Massima credibilità | Verso donatori, PA, stakeholder |
| Accesso bandi sociali | Pieno |

| Vincolo | Dettaglio |
|---------|-----------|
| Distribuzione utili | Max 50% |
| Bilancio sociale annuale | ~€2-5k/anno |
| Governance partecipativa | Advisory Board con Intrecci, ristoratori, beneficiari |
| Revisione legale | Se supera soglie art. 10 |

### Oggetto sociale suggerito
"Intermediazione solidale per l'accesso ai servizi alimentari e di ristorazione a favore di persone in condizioni di fragilità socio-economica, anche tramite piattaforme digitali"

## Prossimi passi operativi

1. Costituzione SRL Impresa Sociale + Società Benefit
2. Partnership Satispay (flusso pass-through)
3. DPIA privacy
4. Nomina DPO
5. Consultazione Banca d'Italia (Canale Fintech)
6. Affidamento diretto con Comune di Sondrio
7. Commercialista specializzato Terzo Settore
