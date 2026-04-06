# PlusOne

**Nessuno mangia da solo.**

PlusOne è un business sociale che trasforma il piatto sospeso napoletano in un circuito solidale digitale: scalabile, misurabile, e dignitoso per chi riceve.

## Come funziona

```
Donatore → dona al ristorante (tap) → fondi PlusOne → non profit attesta e alloca
→ beneficiario riceve € su Satispay → paga al ristorante come chiunque altro
```

Nessuno al ristorante sa chi è il beneficiario. Nessuno stigma. Dignità totale.

### Due canali

- **Canale A (distribuito)**: i fondi passano dalla non profit, che conosce e accompagna i beneficiari. Il beneficiario riceve sul suo wallet e paga come chiunque.
- **Canale B (locale)**: piatto sospeso digitale tradizionale. Il ristoratore è custode della dignità — chi ha bisogno chiede in privato.

Minimo 50% al canale distribuito. Il ristoratore sceglie la ripartizione.

## Architettura

Tre strati di visibilità irriducibili:

| Layer | Chi | Cosa vede |
|-------|-----|-----------|
| Pagamento | Beneficiario | Nulla di diverso — paga con Satispay |
| Relazione | Non profit | Conosce il beneficiario, lo accompagna offline |
| Misurazione | PlusOne backend | Hash anonimo, metriche aggregate |

## Business model

| Stream | Descrizione |
|--------|-------------|
| Fee default 5% (opt-down) | Separata dalla donazione — "dai forza al circuito" |
| Pay-for-success comunale | Il Comune paga solo se i KPI sono raggiunti |
| Sponsor locali | Badge + report impatto. No governance, no dati |
| Analytics ESG | Dati aggregati anonimi per GDO, Comuni, fondazioni |

## MVP

- **Dove**: Sondrio, centro
- **Non profit**: Intrecci
- **Ristoranti**: 5-10, onboarding di persona
- **Target**: 5+ pasti/settimana per ristorante

## Forma giuridica

SRL Impresa Sociale + Società Benefit (doppia qualifica). Donazioni deducibili per il donatore (30% IRPEF). Flusso fondi pass-through via Satispay — PlusOne non tocca mai i soldi.

## Struttura del repository

```
├── BRIEF.md                    # Visione e principi
├── prototype/                  # Prototipo HTML interattivo (4 flussi)
├── docs/plans/                 # Design document + business plan
└── kb/                         # Knowledge base
    ├── agents/                 # 7 saggi del Consiglio di Second Mind
    │   ├── council/            # Orchestratore
    │   ├── alberto-dalmasso/   # Fintech, cold-start, UX
    │   ├── elon-musk/          # Scala, first principles
    │   ├── mariana-mazzucato/  # Missione, policy
    │   ├── ronald-cohen/       # Impact investing
    │   ├── marco-lucchini/     # Ultimo miglio, non profit
    │   ├── jacqueline-novogratz/ # Dignità, accompagnamento
    │   └── fritjof-capra/      # Pensiero sistemico
    ├── decisions/              # Decision journal (YAML)
    ├── people/                 # Persone e organizzazioni
    ├── wiki/                   # Concetti chiave
    ├── research/               # Ricerche (normativa, benchmark)
    ├── council-sessions/       # Sessioni del consiglio
    └── raw/                    # Appunti grezzi
```

## Il Consiglio di Second Mind

7 alter ego che esplorano PlusOne da angolazioni diverse, lanciati in parallelo per produrre diversità reale di pensiero.

| Team | Saggio | Lente |
|------|--------|-------|
| Pioneers | **DALMASSO** | Fintech, cold-start, unit economics |
| | **ELON** | Scala 10x, first principles |
| Architects | **MAZZUCATO** | Missione pubblica, policy |
| | **COHEN** | Impact investing, misurazione |
| Custodians | **LUCCHINI** | Ultimo miglio, territorio |
| | **JACQUELINE** | Dignità, moral imagination |
| Roots | **CAPRA** | Pensiero sistemico, feedback loops |

## Prototipo

```bash
open prototype/index.html
```

4 flussi interattivi: donatore, ristoratore, non profit (Intrecci), dashboard donatore.

## Principio di design #1

> La dignità del beneficiario è il vincolo di design fondamentale. Ogni decisione passa il "Jacqueline test": il beneficiario ha più dignità?
