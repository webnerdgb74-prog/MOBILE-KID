# M11 — Telefono

> Interfaccia telefono per il bambino: rubrica sicura con solo contatti approvati dal genitore (S4).
> Chiamate tramite `tel:` URL (apre il dialer Android via Capacitor).
> Chat sociale rimanda a M09 (bloccato).

---

## Consegna (Regola 6)

| File | Descrizione |
|---|---|
| `index.html` | Rubrica telefono bambino (390px) con call modal |
| `assets/silos_s4_integration.md` | Integrazione S4 (lettura contatti da M02) |
| `assets/design_system.md` | Design system M11 |
| `README_modulo.md` | Questo file |
| `mobile_kid_rubrica_contatti_reference.html` | UI riferimento (stitch) |
| `mobile_kid_i_miei_contatti_reference.html` | UI riferimento (stitch) |
| `mobile_kid_aggiungi_contatto_reference.html` | UI riferimento (stitch) |

---

## Silos toccati

| Silos | Chiave | Operazioni M11 |
|---|---|---|
| **S4** Rubrica | `mk_s4_contacts` (localStorage) | read only: filtra per visibility + permissions |
| **S2** Bambino | `mk_s2_children` | read: child name per banner |

**Dipendenza da M02**: M11 legge S4 popolato da M02 Pannello Genitore. Se M02 non è configurato, usa DEMO-SEED (4 contatti).

---

## Dipendenze

- TailwindCSS CDN + Google Fonts + Material Symbols
- localStorage (shared con M02: `mk_s4_contacts`, `mk_s2_children`)
- `tel:` URL scheme (Android dialer via Capacitor)
- Nessun framework JS, nessun asset bloccante

---

## Architettura

### Header
- Back → M04 Home Launcher
- Title "Telefono" + subtitle con conteggio attivi
- Lock → M02 Area Genitori

### Safe banner
- "Cerchia Sicura di {childName}" — solo contatti approvati
- Icona verified_user

### Search + Filter
- Search bar (filtra per nome o telefono)
- 5 filter chips: Tutti / Famiglia / Amici / Chiamate / Chat

### Contacts list (da S4)
- Filtra: `visibility === 'visible'` AND (`can_call` OR `can_chat`)
- Card per contatto: avatar (initial + color), name, relation, call/chat buttons (solo se abilitati)
- Permissions chips: telefono (attivo/disattivato), chat (attivo/disattivata)

### Call modal
- Avatar grande + nome + telefono + relation
- call-pulse animation sul pulsante verde
- Conferma → `window.location.href = 'tel:+39...'` (apre dialer Android)
- Cancel → chiude modal

### Chat button
- Rimanda a M09 Social (bloccato) con toast informativo

---

## Guardian markers (Regola 9)

10 coppie `PATCH-START` / `PATCH-END M11_telefono:*`:
- `tailwind_config`, `styles`, `header`, `safe_banner`, `search_and_filter`
- `contacts_list`, `call_modal`, `storage_layer`, `render_script`, `interactions_script`

---

## NO PINK
- `#E11D48`: **0 occorrenze** ✓
- Palette: amber, cobalt, sunny, violet, emerald, sky — nessun rosa

---

## Test scenarios (4)

1. **View contacts**: apri M11 → vede Mamma, Papà, Nonna, Samuele (da S4 o DEMO-SEED). Solo contatti visible con permessi.
2. **Search**: digita "mam" → filtra a Mamma. Digita "+39" → filtra per telefono.
3. **Filter**: tap "Famiglia" → mostra Mamma/Papà/Nonna. Tap "Chat" → mostra solo contatti con can_chat.
4. **Call**: tap call button su Mamma → modal apre con info → tap verde → `tel:+393405550199` (dialer). Cancel → chiude.

---

## Bug noti
Nessuno al rilascio v1.0. Chat button mostra toast "M09 bloccato" — non è un bug, è atteso.
