# M15 — Silos S2 Integration

## S2 — mascotte_config (read + write)

**Chiave**: `mk_s2_children` (array, primo elemento = profilo attivo)

### Campi mascotte_config scritti/letti da M15
| Campo | Tipo | Valori | Default |
|---|---|---|---|
| `name` | string | Nome mascotte | `Leo` |
| `bandana_color` | string | Label colore | `Arancio` |
| `bandana_hex` | string | Hex colore | `#EA580C` |
| `glasses` | string | `wayfarer`\|`sport`\|`retro`\|`none` | `wayfarer` |
| `body_color` | string | Hex corpo | `#1D4ED8` |
| `body_label` | string | Label corpo | `Blu Reale` |
| `accessory` | string | `none`\|`star`\|`headphones`\|`cape` | `none` |
| `acc_label` | string | Label accessorio | `Nessuno` |

## Flussi
1. **Load**: `Silos.getActiveChild()` → legge `mascotte_config` → stato iniziale
2. **Change option**: aggiorna `state` → `updatePreview()` (SVG live)
3. **Save**: `child.mascotte_config = state` → `child.name = state.name` → `Silos.upsertChild(child)`
4. **Cross-module**: M04 welcome banner usa la stessa mascotte; M02 parent panel può cambiare bandana

## DEMO-SEED
Se M02 non configurato, usa child Leo con mascotte default (Arancio/Wayfarer/Blu Reale/Nessuno).
