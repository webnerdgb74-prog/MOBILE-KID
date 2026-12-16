# M16 — Silos Integration (S5 + S2 + S11)

## S5 — Quaderno entries (read)
**Chiave**: `mk_s5_entries` (shared con M05)
M16 legge le entries per costruire la timeline: photo, drawing, gif, lens_card, diary_page.

## S2 — Bambino (read)
**Chiave**: `mk_s2_children`
M16 legge: `child.name` (header), `child.game_records` (sudoku/puzzle/parole → timeline come "Giochi")

## S11 — Diario (read + write) — NUOVO SILOS
**Chiave**: `mk_s11_diary` (array)
| Campo | Tipo | Descrizione |
|---|---|---|
| `diary_page_id` | string | PK (`dp_YYYY-MM-DD`) |
| `child_id` | string | FK a S2 |
| `day` | string | YYYY-MM-DD |
| `mood` | `happy`\|`calm`\|`excited`\|`tired` | Umore della giornata |
| `activities_done` | array | Codici sezioni (riservato, vuoto per ora) |
| `note_text` | string | Nota libera |
| `created_at` | ISO 8601 | Timestamp |

## Flussi
1. **Load today**: `Silos.getDiaryByDay(today)` → mood + note precompilati
2. **Save**: `Silos.upsertDiary({day, mood, note_text})` → upsert per giorno
3. **Timeline**: `Silos.getEntries()` (S5) + `child.game_records` (S2) → group by day → render
4. **Mood display**: `Silos.getDiaryByDay(day)?.mood` → emoji nel header del giorno
