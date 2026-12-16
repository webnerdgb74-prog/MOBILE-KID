# M02 Pannello Genitore — Silos Schema (S1, S2, S4)

> Mappa atomica dei campi dati toccati dal modulo M02.
> Tutti i silos sono in **localStorage** (nessun cloud, nessun Supabase).
> Conforme a Regola 3 (mappa campi/silos/flussi prima del codice).

---

## S1 — Configurazione genitore (singleton)

**Chiave localStorage**: `mk_s1_config`
**Tipo**: oggetto JSON singleton (1 riga per telefono)

| Campo | Tipo | Default | Descrizione |
|---|---|---|---|
| `pin_hash` | string (hex) | — | SHA-256 del PIN + salt (MAI in chiaro) |
| `pin_salt` | string (hex) | — | 16 byte random (esadecimale) |
| `age_band` | `under8` \| `plus8` | `plus8` | Fascia d'età selezionata |
| `time_limit_minutes` | int | `60` | Limite giornaliero schermo (30/45/60/90) |
| `night_pause` | bool | `true` | Pausa notturna 21:00–07:30 |
| `enabled_sections` | array | `["canali","giochi","quaderno","lens","social"]` | Sezioni visibili al bambino |
| `admin.name` | string | — | Nome e cognome tutore |
| `admin.email` | string | — | Email recupero PIN |
| `admin.phone` | string | — | Telefono emergenza |
| `created_at` | ISO 8601 | auto | Timestamp creazione |
| `updated_at` | ISO 8601 | auto | Timestamp ultimo aggiornamento |

**Chi scrive**: M02 Pannello genitore (tab Impostazioni)
**Chi legge**: tutti i moduli futuri (M04 dock filtra su `enabled_sections`, M01 timer legge `time_limit_minutes`)

---

## S2 — Profilo bambino (multi-profilo, gap 17.15)

**Chiave localStorage**: `mk_s2_children`
**Tipo**: array di oggetti (M02 gestisce il primo come profilo attivo)

| Campo | Tipo | Default (DEMO-SEED) | Descrizione |
|---|---|---|---|
| `child_id` | string | `seed_leo` | PK univoco |
| `name` | string | `Leo` | Nome o soprannome |
| `age` | int (3–14) | `9` | Età |
| `age_band` | `under8` \| `plus8` | `plus8` | Derivato da age (>=8 → plus8) |
| `badge_color` | string (Tailwind classes) | `bg-amber-pop text-on-amber-pop` | Colore badge avatar |
| `passions` | array | `["Spazio & Pianeti","Dinosauri"]` | Passioni selezionate |
| `mascotte_config.name` | string | `Leo` | Nome mascotte |
| `mascotte_config.bandana_color` | string | `Arancio` | Colore bandana (label) |
| `mascotte_config.bandana_hex` | string | `#EA580C` | Colore bandana (hex) — NO PINK |
| `mascotte_config.glasses` | bool | `true` | Occhiali da sole |
| `total_score` | int | `0` | Punteggio totale giochi (M04 scrive) |
| `badges_earned` | array | `[]` | Badge guadagnati (M10/M19 scrivono) |
| `created_at` | ISO 8601 | auto | Timestamp creazione |
| `updated_at` | ISO 8601 | auto | Timestamp aggiornamento |

**Chi scrive**: M02 (tab Profilo Bambino + tab Impostazioni mascotte), M04 giochi (punteggio), M19 boutique (badge)
**Chi legge**: dock (U01), burger (U04), giochi, quaderno, diario, boutique, lens

---

## S4 — Rubrica interna (contatti approvati)

**Chiave localStorage**: `mk_s4_contacts`
**Tipo**: array di oggetti

| Campo | Tipo | Default (DEMO-SEED) | Descrizione |
|---|---|---|---|
| `contact_id` | string | `seed_c1` | PK univoco |
| `child_id` | string | `seed_leo` | FK a S2 |
| `name` | string | `Mamma (Elena)` | Nome visualizzato |
| `phone_e164` | string | `+39 340 555 0199` | Telefono o @utente social |
| `avatar_color` | string (Tailwind) | `bg-sunny text-on-sunny` | Colore avatar |
| `relation` | `Mamma`\|`Papà`\|`Zio`\|`Nonna`\|`Amico` | `Mamma` | Relazione |
| `visibility` | `visible`\|`hidden` | `visible` | Visibilità nella rubrica bambino |
| `permissions.can_call` | bool | `true` | Autorizzazione chiamate |
| `permissions.can_video` | bool | `false` | Autorizzazione video |
| `permissions.can_chat` | bool | `true` | Autorizzazione chat Social 8+ |
| `permissions.can_share_gif` | bool | `true` | Autorizzazione invio GIF |
| `time_window` | `always`\|`07:00-21:00`\|custom | `always` | Finestra temporale |
| `created_at` | ISO 8601 | auto | Timestamp creazione |

**Chi scrive**: M02 (tab Contatti), schermata "Aggiungi contatto" (U11)
**Chi legge**: Telefono (M11), Social (M09)

---

## Flussi atomici (M02)

1. **Boot → PIN gate**: se `S1.pin_hash` assente → mode `create`; altrimenti mode `enter`.
2. **PIN create**: hash SHA-256 + salt 16 byte → salva in `S1.pin_hash` + `S1.pin_salt` → seed S2/S4 (DEMO-SEED).
3. **PIN enter**: hash input + `S1.pin_salt` → confronta con `S1.pin_hash` → sblocca pannello.
4. **Tab Profilo → S2**: modifica name/age/badge_color/passions → `Silos.upsertChild(child)`.
5. **Tab Impostazioni → S1 + S2.mascotte_config**: age_band, time_limit, enabled_sections, admin, mascotte → `Silos.saveConfig()` + `Silos.upsertChild()`.
6. **Tab Contatti → S4**: add/remove/toggle permissions → `Silos.upsertContact()` / `Silos.removeContact()`.
7. **Backup export**: `Silos.exportAll()` → JSON download (nessun cloud).
8. **Backup import**: JSON upload → `Silos.importAll()` → reload.

---

## DEMO-SEED (Regola 2: demo dichiarato e isolato)

Il seed iniziale (profilo "Leo" 9 anni + 3 contatti Mamma/Papà/Nonna) è caricato solo al primo avvio, dopo la creazione del PIN. È marcato `DEMO-SEED` nel codice e può essere eliminato dal genitore tramite reset o modificando i dati. Non sono dati finti permanenti: l'utente reale sostituisce Leo con il nome del proprio bambino.
