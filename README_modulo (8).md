# M15 — Personalizza Mascotte

> Interfaccia bambino per personalizzare la mascotte: bandana, occhiali, colore telefono, accessorio.
> Live preview SVG che si aggiorna in tempo reale. Persistenza in S2.mascotte_config.

---

## Consegna (Regola 6)
| File | Descrizione |
|---|---|
| `index.html` | Customizer mascotte (390px) con live SVG preview |
| `assets/silos_integration.md` | Integrazione S2.mascotte_config |
| `assets/design_system.md` | Design system M15 |
| `README_modulo.md` | Questo file |
| `mobile_kid_personalizza_mascotte_reference.html` | UI riferimento (stitch) |

## Silos toccati
| Silos | Chiave | Operazioni |
|---|---|---|
| **S2** Bambino | `mk_s2_children` | read+write `mascotte_config` |

**Condivisione con M02**: M02 (parent) e M15 (child) scrivono entrambi `S2.mascotte_config`. Se il genitore cambia bandana in M02, il bambino lo vede in M15 e viceversa.

## Dipendenze
TailwindCSS CDN + Google Fonts + Material Symbols · localStorage (shared con M02/M04) · Nessun asset bloccante

## Architettura
- **Live preview SVG**: mascot phone con mascot-float + tail-wave animation
- **Nome input**: testo libero (max 20 char)
- **Bandana**: 5 colori NO PINK (Arancio #EA580C, Giallo #FACC15, Blu #2563EB, Verde #059669, Viola #7E22CE)
- **Occhiali**: 4 stili (Wayfarer nero, Sport azzurro, Sole giallo, Senza)
- **Corpo telefono**: 3 colori (Blu Reale, Verde Pop, Arancione)
- **Accessorio**: 4 opzioni (Nessuno, Stella, Cuffie, Mantello) — SVG inline dinamico
- **Random button**: stile casuale
- **Save**: scrive `mascotte_config` + `name` in S2

## Guardian markers
13 coppie PATCH-START/PATCH-END M15_mascotte:*

## NO PINK
`#E11D48`: **0 occorrenze** ✓ · Bandana amber `#EA580C` ✓ · Guance `#FB923C` ✓

## Test scenarios
1. **Change bandana**: tap Verde → bandana SVG diventa verde immediatamente → summary aggiorna
2. **Glasses**: tap "Senza Occhiali" → glasses group scompare → tap "Sole Giallo" → lens diventano arancioni
3. **Accessory**: tap Stella → stella gialla appare sopra la mascotte → tap Mantello → mantello viola
4. **Save + persist**: cambia tutto → Salva → toast → apri M04 → welcome banner mostra la mascotte aggiornata
5. **Random**: tap casino → tutte le opzioni cambiano casualmente
