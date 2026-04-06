---
title: PlusOne — Design Document
date: 2026-04-06
status: approved
council_session: 2026-04-06-brainstorming-generale
---

# PlusOne — Design Document

## Visione
Circuito solidale digitale che trasforma il piatto sospeso in un'infrastruttura scalabile, misurabile e dignitosa. Missione: **nessuno mangia da solo**.

## Principio di design fondamentale
La dignità del beneficiario è il design problem centrale. Se il momento del pagamento genera vergogna, il sistema muore.

---

## 1. Gli attori

| Attore | Ruolo | Cosa vede | Cosa NON vede |
|--------|-------|-----------|---------------|
| **Donatore** | Lascia piatto/somma sospesa al ristorante | Dashboard: pasti generati, zone coperte, storie aggregate | Chi ha ricevuto |
| **Ristoratore** | Nodo fisico. Accetta donazioni, eroga pasti. Custode dignità nel canale locale | Dashboard aggregata: "X pasti solidali questo mese", ripartizione locale/distribuito | Chi sono i beneficiari del canale distribuito |
| **Non profit** | Trust layer umano. Attesta beneficiari, li accompagna, alloca fondi | I propri beneficiari, metriche aggregate di utilizzo | Le transazioni specifiche al ristorante (solo hash anonimi) |
| **Beneficiario** | Riceve fondi e mangia con dignità | Il proprio saldo, i ristoranti convenzionati | Nulla di diverso da un cliente normale |

---

## 2. I due canali

### Canale A — Distribuito (core PlusOne)

```
Donatore ──→ Dona al ristorante (tap, ≤3 click)
                │
                ▼
         Fondi PlusOne ──→ Ripartizione (min 50% distribuito)
                │
                ▼
         Non profit ──→ Attesta beneficiari (li conosce)
                │         Accompagna (offline, relazione umana)
                │         Alloca fondi
                ▼
         Beneficiario ──→ Riceve € su Satispay/carta
                │
                ▼
         Paga al ristorante convenzionato ──→ Come chiunque altro
                │
                ▼
         Tracking backend ──→ Hash anonimo, metriche aggregate
```

**Dignità**: totale. Il ristoratore non sa. Il cameriere non sa. Il tavolo accanto non sa.
**Misurazione**: hash anonimo per transazione → pasti contati, frequenza, importo medio. Zero nomi.
**Cura**: la non profit mantiene la relazione fuori dal sistema di pagamento.

### Canale B — Locale (piatto sospeso digitale)

```
Donatore ──→ Dona al ristorante (tap)
                │
                ▼
         Fondi locali ──→ Restano al ristorante
                │
                ▼
         Ristoratore ──→ Contatore privato pasti sospesi
                │
                ▼
         Beneficiario ──→ Chiede in privato al ristoratore
                │         (come il caffè sospeso a Napoli)
                ▼
         Ristoratore ──→ Eroga il pasto, scala dal contatore
```

**Dignità**: il ristoratore è custode. La richiesta è privata, faccia a faccia.
**Visibilità**: solo il lato donazione è pubblico ("Questo locale ha PlusOne"). Il lato ricezione è invisibile.

### Vincolo di ripartizione

| Regola | Valore |
|--------|--------|
| Minimo al canale distribuito | 50% |
| Ristoratore sceglie | La ripartizione sopra il 50% |
| Default suggerito | 70% distribuito / 30% locale |

---

## 3. Tre strati di visibilità

| Layer | Chi | Cosa vede |
|-------|-----|-----------|
| **Pagamento** | Beneficiario | Nulla di diverso — paga con Satispay |
| **Relazione** | Non profit | Conosce il beneficiario, lo accompagna offline |
| **Misurazione** | PlusOne backend | Hash anonimo, metriche aggregate |

Strati irriducibili. Rimuoverne uno fa collassare il sistema.

---

## 4. Modello economico

### Pre-funding (nessun float)

```
Donazione → Fondi PlusOne → Non profit alloca → € su wallet beneficiario → Spende normalmente
```

Il ristoratore incassa normalmente. Non c'è rimborso. Non c'è float. La riconciliazione è solo di tracking, non di denaro.

### Costi

| Voce | Chi paga |
|------|----------|
| Commissione transazione | PlusOne (dal fondo). Satispay SEPA ~€0.20, negoziabile a scala |
| Onboarding ristoratore | Gratuito |
| Onboarding beneficiario | Gratuito (non profit assiste) |
| Piattaforma | Fase 2: fee % donazioni, co-finanziamento pubblico, sponsor |

---

## 5. Feedback loops

| Loop | Segnale | Frequenza |
|------|---------|-----------|
| **Donatore** | Pasti generati, zone coperte, storie aggregate anonime | Real-time + report mensile |
| **Ristoratore** | "X pasti solidali questo mese" + badge Locale Solidale + ranking | Report mensile |
| **Non profit** | Metriche per beneficiario (frequenza, utilizzo), alert se non usa più | Continuo |
| **Sistema** | Se utilizzo cala → segnale alla non profit (accompagnamento) | Automatico |

Principio (Capra): **feedback sul flusso, mai sulla persona**.

---

## 6. Governance

| Livello | Chi | Responsabilità |
|---------|-----|----------------|
| **Attestazione** | Non profit | Certifica chi è beneficiario, accompagna |
| **Allocazione** | Non profit | Decide quanto a chi |
| **Audit** | Ente terzo / peer-review tra non profit | Verifica attestazione e allocazione |
| **Dati** | PlusOne (bene comune) | Dati aggregati aperti, dashboard pubblica |
| **Piattaforma** | PlusOne | Open governance, comitato con tutti gli attori |

---

## 7. Misurazione impatto

| Metrica | Cosa misura | Per chi |
|---------|-------------|---------|
| Pasti erogati | Volume | Tutti |
| Beneficiari unici/mese | Reach | Non profit, pubblico |
| Frequenza per beneficiario | Accompagnamento | Non profit |
| Retention donatore | Salute del loop | PlusOne |
| € donati / € spesi | Efficienza circuito | Audit, Comuni |
| Risparmio pubblico stimato | Valore per SIB futuro | Comuni, policy |

---

## 8. MVP — Fase 1

**Scope**: una città, un quartiere, 5-10 ristoranti, 1 non profit.

| Componente | MVP |
|-----------|-----|
| Donatore | Web app. QR al tavolo → pagina donazione → Satispay/carta |
| Ristoratore | Onboarding manuale. QR stampato. Dashboard web minimale |
| Non profit | 1 associazione partner. Pannello semplice per attestazione |
| Beneficiario | Riceve su Satispay. Paga normalmente |
| Canale B | Contatore privato. Gestione manuale |
| Tracking | Riconciliazione manuale o Satispay business API |
| Feedback | Report mensile via email |

### Target di validazione

| Metrica | Target | Soglia "funziona" |
|---------|--------|--------------------|
| Ristoranti | 5-10 | ≥3 attivi dopo 3 mesi |
| Donatori unici | 50-100 | ≥30 che ridonano |
| Beneficiari | 10-20 | ≥5 che usano regolarmente |
| Pasti/settimana per ristorante | 5+ | Sotto 5 = gadget morto |
| Tasso utilizzo fondi | >70% | Se fermi, il loop è rotto |

### Wedge geografico
**Sondrio** — centro città. Mondora è radicata in Valtellina, Francesco ha relazioni dirette con ristoratori. Non profit partner: **Intrecci** (conosce i beneficiari, li accompagna). Città piccola (~22k abitanti) → densità critica raggiungibile in fretta, passaparola efficace. Valida il loop, non la scala — la scala si valida dopo.

---

## 9. Roadmap

### Fase 2 — Scala città
- App nativa donatore
- Dashboard ristoratore completa + badge + ranking
- Onboarding self-service
- Secondo wallet (per beneficiari senza Satispay)
- Co-finanziamento comunale (primo SIB)

### Fase 3 — Rete
- Multi-città
- Ristorante→ristorante (Canale C)
- API aperta per altre non profit
- Dashboard pubblica impatto
- Open governance / statuto

---

## Decisioni chiave del Consiglio

| Decisione | Fonte |
|-----------|-------|
| Il beneficiario paga come chiunque (Satispay/carta) | Francesco + Jacqueline + Lucchini |
| La non profit attesta chi è il beneficiario | Francesco + Lucchini |
| Tre strati di visibilità irriducibili | Elon |
| Feedback sul flusso, mai sulla persona | Capra |
| Pre-funding elimina il float | Dalmasso + Elon |
| Contatore locale privato (solo il ristoratore lo vede) | Jacqueline |
| Minimo 50% al canale distribuito | Capra + Francesco |
| Ristorante→ristorante in roadmap v2 | Dalmasso |
