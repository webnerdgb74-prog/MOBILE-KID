# M16 — Diario

> Diario attività del bambino: umore giornaliero, note, e timeline delle attività fatte (giochi, foto, disegni, note).
> Combina S5 (entries dal Quaderno), S2 (game records) e S11 (diary pages: mood + note).

## Consegna (Regola 6)
| File | Descrizione |
|---|---|
| `index.html` | Diario bambino (390px) con mood, note, timeline |
| `assets/silos_integration.md` | S5+S2+S11 integration |
| `assets/design_system.md` | Design system M16 |
| `README_modulo.md` | Questo file |
| `mobile_kid_diario_attivit_reference.html` | UI riferimento (stitch) |

## Silos toccati
| Silos | Chiave | Operazioni |
|---|---|---|
| **S5** Quaderno | `mk_s5_entries` | read: entries per timeline |
| **S2** Bambino | `mk_s2_children` | read: child name + game_records per timeline |
| **S11** Diario | `mk_s11_diary` (NUOVO) | read+write: mood, note_text per giorno |

### S11 Schema
```
{ diary_page_id, child_id, day (YYYY-MM-DD), mood (happy|calm|excited|tired),
  activities_done[], note_text, created_at }
```

## Dipendenze
TailwindCSS CDN + Google Fonts + Material Symbols · localStorage (shared con M02/M04/M05) · Nessun asset bloccante

## Architettura
- **Summary banner**: data di oggi + nome bambino
- **Mood selector**: 4 emoji (Felice/Calmo/Festoso/Stanco) con opt-selected
- **Daily note**: textarea + save button → S11.upsertDiary
- **Filter chips**: Tutte/Giochi/Creatività/Foto/Note
- **Timeline**: raggruppata per giorno (Oggi/Ieri/data), con:
  - Dot colorato per tipo attività
  - Icona + titolo + descrizione + timestamp
  - Mood emoji nel header del giorno
  - Nota del giorno (se presente in S11)
- **Empty state**: messaggio quando nessuna attività

## Guardian markers
11 coppie PATCH-START/PATCH-END M16_diario:*

## NO PINK
`#E11D48`: **0 occorrenze** ✓

## Test scenarios
1. **Set mood**: tap "Felice" → outline giallo → Salva Diario → S11 salvato
2. **Write note**: digita "Oggi ho giocato a Sudoku" → Salva → reload → nota persistente
3. **Timeline**: scatta foto in M05 → apri M16 → foto appare in timeline sotto "Oggi"
4. **Filter**: tap "Giochi" → mostra solo record giochi; tap "Foto" → solo foto
5. **Previous days**: attività di giorni passati raggruppate sotto "Ieri" / data
