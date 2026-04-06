---
name: PlusOne Knowledge Base
updated: 2026-04-06
---

# PlusOne — Knowledge Base

## Struttura

```
kb/
├── agents/                  # I 7 saggi + council-agent
│   ├── council/             # Meta-agente orchestratore
│   ├── alberto-dalmasso/    # Fintech, cold-start, UX
│   ├── elon-musk/           # Scala, first principles
│   ├── mariana-mazzucato/   # Missione, policy
│   ├── ronald-cohen/        # Impact investing
│   ├── marco-lucchini/      # Ultimo miglio, non profit
│   ├── jacqueline-novogratz/ # Dignità, accompagnamento
│   └── fritjof-capra/       # Pensiero sistemico
│
├── decisions/               # Decision journal (YAML)
├── people/                  # Persone coinvolte nel progetto
├── wiki/                    # Concetti, modelli, riferimenti
├── research/                # Ricerche tematiche approfondite
├── council-sessions/        # Sessioni del Consiglio salvate
└── raw/                     # Appunti grezzi, clippings
```

## Come usare la KB

### Decisioni (`decisions/`)
Ogni decisione significativa viene registrata in YAML con contesto, opzioni, scelta, ragionamento. Template: `decisions/_template.yaml`.

### Persone (`people/`)
Chiunque sia coinvolto in PlusOne — ristoratori, responsabili non profit, advisor, potenziali partner. Log cronologico delle interazioni.

### Wiki (`wiki/`)
Concetti chiave per PlusOne — piatto sospeso, suspended coffees, cold-start problem, social impact bonds, GDPR per circuiti solidali, etc.

### Research (`research/`)
Ricerche strutturate su temi specifici — benchmark internazionali, normativa, modelli di business, tecnologie di pagamento.

### Council Sessions (`council-sessions/`)
Trascrizioni delle sessioni del Consiglio, con convergenze, tensioni e decisioni emerse. Formato: `YYYY-MM-DD-<topic>.md`.

### Raw (`raw/`)
Appunti grezzi, link, screenshot, articoli — da processare e spostare nelle sezioni appropriate.
