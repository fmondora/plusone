---
concept: cold-start-problem
aliases: [chicken-and-egg, bootstrap problem]
related: [wiki/piatto-sospeso, wiki/network-effects]
created: 2026-04-06
---

# Cold-start problem

## Definizione
In un marketplace multi-lato, il valore per ogni lato dipende dalla presenza degli altri lati. Senza ristoranti, nessun donatore dona. Senza donazioni, nessun beneficiario si iscrive. Senza beneficiari, nessuna non profit partecipa.

## Il caso PlusOne — 3 lati + 1 nodo
| Lato | Ha bisogno di... | Per... |
|------|------------------|--------|
| Donatore | Ristoranti dove donare | Sentire il gesto possibile e visibile |
| Beneficiario | Ristoranti dove usare il codice | Mangiare con dignità |
| Non profit | Donazioni da allocare | Giustificare il processo di selezione |
| Ristoratore (nodo) | Entrambi i flussi | Rendere visibile il circuito |

## Strategie classiche
1. **Single-player mode**: il prodotto ha valore anche senza rete (es. OpenTable: prenoti anche con 1 ristorante)
2. **Subsidize one side**: paga un lato per stare (es. Uber pagava i driver)
3. **Seed the marketplace**: simula la domanda iniziale (es. Reddit creava post fake)
4. **Narrow the wedge**: parti da un quartiere, una città, un segmento

## Domande aperte per PlusOne
- Da quale lato parti? (Dalmasso direbbe: dal ristoratore)
- Qual è il single-player value? (Il ristoratore ha un beneficio anche senza donatori?)
- Quale wedge geografico? (Una città? Un quartiere? Una catena?)
