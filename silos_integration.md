# M04 — Silos Integration (S1, S2)

> M04 legge S1 (enabled_sections) per filtrare il dock e legge/scrive S2 (total_score, badges_earned, game_records).
> Condivide le chiavi localStorage con M02 Pannello Genitore.

---

## S1 — Configurazione genitore (lettura)

**Chiave**: `mk_s1_config`

| Campo | Uso M04 |
|---|---|
| `enabled_sections` | Filtra il dock: solo le sezioni abilitate appaiono. Default DEMO: tutte. |
| `age_band` | Header label ("Fascia 8+ anni" / "Fascia < 8 anni") |
| `time_limit_minutes` | Timer chip nell'header (display only) |

**Chi scrive S1**: M02 Pannello Genitore. M04 è read-only su S1.

---

## S2 — Profilo bambino (lettura + scrittura)

**Chiave**: `mk_s2_children` (array, M04 usa il primo come profilo attivo)

| Campo | Uso M04 | Lettura/Scrittura |
|---|---|---|
| `child_id` | PK per upsert | read |
| `name` | Header "Ciao {name}!", welcome banner | read |
| `age_band` | Header label | read |
| `total_score` | XP bar, score pill, badge unlock thresholds | read + **write** |
| `badges_earned` | Trophy case (badge unlocked list) | read + **write** |
| `game_records` | Record per gioco (sudoku, puzzle, parole) | read + **write** |
| `mascotte_config` | Non usato direttamente (M02 gestisce) | — |

### Scritture M04 → S2
1. **Gioco completato**: `total_score += pts`, `game_records[game] += pts`, check badge unlock → `Silos.upsertChild(child)`
2. **Badge sbloccato**: `badges_earned.push(badgeId)` → `Silos.upsertChild(child)`

---

## DEMO-SEED fallback

Se M02 non è stato configurato (nessun `mk_s1_config` in localStorage), M04 usa:
- Config: tutte le 7 sezioni abilitate, time_limit 60min, age_band plus8
- Child: Leo 9 anni, 0★, 0 badges

Questo permette di testare M04 standalone senza passare da M02.

---

## Flussi atomici M04

1. **Boot M04 → S1.read(enabled_sections) → build dock** (solo sezioni abilitate)
2. **Boot M04 → S2.read(child) → render header + trophy + score**
3. **Tap gioco → S2.write(total_score + game_records) → check badge unlock → S2.write(badges_earned)**
4. **Tap activity → +10★ → same flow**
5. **Tap lock → naviga a M02** (`../M02_pannello_genitore/index.html`)
