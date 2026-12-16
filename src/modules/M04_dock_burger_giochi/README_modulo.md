# M04 — Dock, Burger, Giochi

> Home launcher e centro attività per il bambino.
> Interfaccia principale che il bambino vede dopo il boot splash (M00).
> Dock Mac-style filtrato da `S1.enabled_sections`, bacheca trofei che legge `S2.total_score` e `S2.badges_earned`, giochi formativi che scrivono il punteggio in S2.

---

## Consegna (Regola 6)

| File | Descrizione |
|---|---|
| `index.html` | Home launcher standalone (390px mobile-first) con dock, burger, trofei, giochi |
| `assets/silos_integration.md` | Integrazione S1/S2 (lettura enabled_sections, scrittura total_score) |
| `assets/design_system.md` | Design system M04 + componenti dock/fan/trophy |
| `mobile_kid_home_launcher_reference.html` | Schermata UI riferimento (stitch) |
| `mobile_kid_centro_attivit_reference.html` | Schermata UI riferimento (stitch) |
| `README_modulo.md` | Questo file |

---

## Silos toccati

| Silos | Chiave | Operazioni M04 |
|---|---|---|
| **S1** Config | `mk_s1_config` | read: `enabled_sections`, `age_band`, `time_limit_minutes` |
| **S2** Bambino | `mk_s2_children` | read: `name`, `age_band`, `total_score`, `badges_earned`; write: `total_score`, `badges_earned`, `game_records` |

**Dipendenza da M02**: M04 legge `enabled_sections` da S1 (scritto da M02 Pannello Genitore). Se M02 non è stato ancora configurato, M04 usa un DEMO-SEED con tutte le sezioni abilitate.

---

## Dipendenze

- **TailwindCSS CDN** + Google Fonts (Fredoka, Nunito, Source Code Pro) + Material Symbols
- **localStorage** (condiviso con M02: `mk_s1_config`, `mk_s2_children`)
- **Nessun framework JS** (vanilla JavaScript)
- **Nessun asset bloccante**

---

## Architettura

### Header
- Burger menu (apre drawer sinistro con lista sezioni abilitate)
- Nome bambino + fascia età (letti da S2)
- Timer chip (legge `time_limit_minutes` da S1)
- Lock button → link a M02 Pannello Genitore (`../M02_pannello_genitore/index.html`)

### Welcome banner
- Mascotte SVG (bandana #EA580C, cheeks #FB923C, NO PINK)
- Saluto personalizzato con nome bambino
- Score pill (★ totali) + badges pill (conteggio)

### Filter chips
- 5 filtri: Tutte / Giochi / Creatività / Esplora / Premi
- Filtra le sezioni visibili con animazione panel-enter

### Bacheca Trofei (S2.total_score + S2.badges_earned)
- XP bar con livello dinamico (Novellino → Maestro)
- 6 badge sbloccabili per soglia di punteggio:
  - Pittore (60★), Genio (100★), Esploratore (150★), Puzzle Pro (200★), Regista GIF (300★), Super Amico (400★)
- Toast di celebrazione quando si guadagna un nuovo badge
- Persistenza: scrive `total_score` e `badges_earned` in S2

### Giochi Formativi (scrivono S2)
- Sudoku Kids (+40★ per partita)
- Puzzle Animali (+50★ per partita)
- Parole Crociate (+30★ per partita)
- Ogni gioco traccia il record in `S2.game_records`

### Esplora & Scopri grid
- Costruita dinamicamente da `enabled_sections`
- Card: Scopri il Mondo, Crea GIF, Biblioteca, Quaderno

### Mac-style Dock (filtrato da S1.enabled_sections)
- 7 sezioni possibili: Canali, Giochi, Disegno, Scopri, Social, Musica, Libri
- Solo le sezioni abilitate dal genitore in M02 appaiono
- Effetto magnificazione: scale + lift basato su distanza puntatore
- Animazione dock-bounce al tap

### Burger drawer (sinistro)
- Lista sezioni abilitate con icone colorate
- Apertura tramite menu button o swipe
- Chiusura: tap overlay, X button, Escape

### Fan drawer (destro)
- Menu a ventaglio con 5 preferiti
- Animazione fan-open: 5 blade che si dispiegano ad ventaglio
- Swipe right-to-left per aprire, left-to-right per chiudere
- Pivot button per toggle fan

---

## Guardian markers (Regola 9)

23 coppie `PATCH-START` / `PATCH-END M04_dock_burger_giochi:*`:
- `tailwind_config`, `cartoon_styles`, `dock_styles`, `fan_drawer_styles`
- `app_header`, `welcome_banner`, `filter_chips`, `trophy_case`
- `featured_creative`, `giochi_formativi`, `esplora_grid`, `mac_dock`
- `burger_drawer`, `fan_drawer`
- `silos_reader`, `header_render`, `dock_builder`, `explore_grid_builder`
- `trophy_system`, `games_and_activities`, `filter_chips_script`
- `burger_drawer_script`, `fan_drawer_script`

---

## NO PINK (verifica)

- Bandana mascotte: `#EA580C` (amber) ✓
- Guance: `#FB923C` (orange light) ✓
- `#E11D48`: **0 occorrenze** — completamente NO PINK ✓
- Palette dock: amber, emerald, sunny, violet, cobalt, light-primary — nessun rosa

---

## Test scenarios (4)

1. **Dock filtering**: apri M02 → disabilita "musica" in sezioni → salva → apri M04 → il dock non mostra più "Musica". Riabilita → ricompare.
2. **Gioco + punteggio**: clicca "Sudoku Kids" → +40★ → XP bar sale → score pill aggiorna → record aggiornato. Reload → punteggio persistente in S2.
3. **Badge unlock**: gioca fino a 60★ → badge "Pittore" si sblocca → toast celebrazione → badge persistente in S2.badges_earned.
4. **Burger + fan**: tap burger → drawer sinistro apre con sezioni. Swipe destra→sinistra → fan drawer apre con ventaglio. Tap overlay → chiude.

---

## Bug noti

Nessuno al momento del rilascio v1.0.

---

## Prossimo modulo (Regola 4)

Con via libera di Giovanni: **M05 Quaderno** (dipende da S5, localStorage IndexedDB per blob) o **M03 Canali/siti** (BLOCKED A06/A07 link).
