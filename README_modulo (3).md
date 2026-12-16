# M02 — Pannello Genitore

> Modulo di controllo genitore per Mobile Kid.
> Permette al tutore di configurare profilo bambino, limiti tempo, sezioni visibili, mascotte, contatti approvati e backup dati.
> **Tutti i dati restano in locale** (localStorage) — nessun cloud, nessun Supabase.

---

## Consegna (Regola 6)

| File | Descrizione |
|---|---|
| `index.html` | Pannello genitore standalone (390px mobile-first) con PIN gate + 3 tab |
| `assets/silos_schema.md` | Mappa atomica campi S1/S2/S4 + flussi |
| `assets/design_system.md` | Design system applicato + palette NO PINK |
| `mobile_kid_configura_profilo_bambino_reference.html` | Schermata UI riferimento (stitch) |
| `mobile_kid_impostazioni_profilo_reference.html` | Schermata UI riferimento (stitch) |
| `README_modulo.md` | Questo file |

---

## Silos toccati

| Silos | Chiave localStorage | Tipo | Operazioni M02 |
|---|---|---|---|
| **S1** Configurazione genitore | `mk_s1_config` | singleton | read/write (PIN, age_band, time_limit, night_pause, enabled_sections, admin) |
| **S2** Profilo bambino | `mk_s2_children` | array | read/write (name, age, passions, mascotte_config, badge_color) |
| **S4** Rubrica interna | `mk_s4_contacts` | array | read/write/delete (contacts, permissions can_call/can_chat) |

Nessun altro silos toccato. S5 (Quaderno), S6 (Social Supabase), S8 (Sessione) NON sono modificati da M02.

---

## Dipendenze

- **TailwindCSS CDN** (`cdn.tailwindcss.com` con plugin forms + container-queries)
- **Google Fonts**: Fredoka (600,700), Nunito (600,700,800), Source Code Pro (700)
- **Material Symbols Outlined** (icone UI)
- **Web Crypto API** (`crypto.subtle.digest` SHA-256 + `crypto.getRandomValues` per salt)
- **localStorage** API browser
- **Nessun framework JS** (vanilla JavaScript, compatibile Capacitor)
- **Nessun asset bloccante** — modulo completamente autonomo

---

## Architettura

### PIN Gate (S1.pin_hash)
- Al primo avvio (nessun `pin_hash` in S1): mode `create` → 4 cifre → conferma → hash SHA-256 + salt 16 byte → salva in S1.
- Avvii successivi: mode `enter` → 4 cifre → hash + confronto → sblocca pannello.
- PIN errato: shake animation + reset entry.
- Reset completo: pulsante "PIN dimenticato?" → cancella S1/S2/S4 → reload.
- Cambio PIN: prompt → nuovo PIN → hash → aggiorna S1.

### 3 Tab navigazione
1. **Profilo Bambino (S2)**: anteprima live avatar, nome, età (3-14), colore badge (4 opzioni NO PINK), passioni (8 chip toggle), limite giornaliero, pausa notturna.
2. **Impostazioni (S1 + S2.mascotte_config)**: identità bambino, personalizza mascotte (nome + bandana 5 colori NO PINK), fascia età (under8/plus8), limite tempo (30/45/60/90 min), 7 sezioni toggle, dati amministratore (nome/email/tel), cambia PIN.
3. **Contatti (S4)**: lista contatti approvati con toggle Tel/Social per ciascuno, aggiungi contatto inline, rimuovi contatto, backup export/import JSON.

### DEMO-SEED (Regola 2)
Al primo avvio (dopo creazione PIN), se S2/S4 vuoti, viene caricato un seed dichiarato:
- Profilo "Leo" 9 anni, passioni Spazio & Pianeti + Dinosauri
- 3 contatti: Mamma (Elena), Papà (Marco), Nonna Lucia
Il seed è marcato `DEMO-SEED` nel codice e nel commento. Il genitore sostituisce Leo con il nome reale del bambino. Non sono dati finti permanenti.

---

## Guardian markers (Regola 9)

18 coppie `PATCH-START` / `PATCH-END M02_pannello_genitore:*` su sezioni critiche:
- `tailwind_config`, `cartoon_styles`, `pin_gate_styles`, `tab_styles`
- `pin_gate_markup`, `app_header`, `tab_navigation`
- `tab_profile_markup`, `tab_settings_markup`, `tab_contacts_markup`, `module_footer`
- `silos_storage`, `pin_gate_script`, `tab_navigation_script`
- `profile_form_script`, `settings_form_script`, `contacts_manager_script`, `app_init`

---

## NO PINK (verifica)

- Bandana mascotte: `#EA580C` (amber) — conforme
- Guance mascotte: `#FB923C` (orange light) — conforme
- Berry Pink `#E11D48`: **NON usato in nessuno stile**. Presente solo come testo nella label "Rosa (#E11D48) non consentito — direttiva NO PINK" come promemoria.
- Palette badge/bandana: amber, emerald, cobalt, violet, sunny — nessun rosa.

---

## Test scenarios (4)

1. **PIN create + enter**: primo avvio → crea PIN 1234 → conferma → pannello si apre. Reload → inserisci 1234 → pannello si apre. PIN errato (0000) → shake + reset.
2. **Salva profilo bambino**: tab Profilo → cambia nome in "Giulia", età 7 → badge verde → passioni Disegno+Musica → Salva → toast "Profilo bambino salvato (S2)". Reload → dati persistenti.
3. **Toggle contatti**: tab Contatti → disattiva Social per Nonna → count aggiorna → reload → permesso persistente. Aggiungi "Zio Luca" +39 339... → appare in lista. Rimuovi → scompare.
4. **Backup export/import**: tab Contatti → Esporta JSON → file scaricato. Reset completo → ricrea PIN → Importa JSON → dati ripristinati.

---

## Bug noti

Nessuno al momento del rilascio v1.0.

---

## Prossimo modulo (Regola 4)

Con via libera di Giovanni: **M01 Involucro + blocco PIN + timer** (dipende da M02 PIN hash in S1 + A13 chiavi Android). In alternativa **M04 Dock/burger/giochi** (dipende da M02 `enabled_sections` in S1).

_Aspetto via libera per il modulo successivo._
