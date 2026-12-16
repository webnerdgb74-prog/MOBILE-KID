# M11 — Silos S4 Integration

## S4 — Rubrica (read only)

**Chiave**: `mk_s4_contacts` (condivisa con M02)
**Tipo**: array di oggetti

M11 è **read-only** su S4. La scrittura (add/remove/toggle permissions) è gestita da M02 Pannello Genitore.

### Filtri applicati da M11
1. `visibility === 'visible'` — solo contatti visibili al bambino
2. `permissions.can_call === true` OR `permissions.can_chat === true` — almeno un permesso attivo

### Campi usati
| Campo | Uso M11 |
|---|---|
| `contact_id` | PK per bind bottoni |
| `name` | Display + search |
| `phone_e164` | Display + `tel:` URL per chiamata |
| `avatar_color` | Tailwind classes per avatar |
| `relation` | Filter (Famiglia/Amici) + label |
| `visibility` | Filter (solo 'visible') |
| `permissions.can_call` | Mostra/nascondi call button |
| `permissions.can_chat` | Mostra/nascondi chat button |

## Call flow
1. Tap call button → `openCallModal(contact_id)`
2. Modal mostra avatar + nome + telefono + relation
3. Tap confirm → `window.location.href = 'tel:' + phone.replace(/\s/g,'')`
4. Android (Capacitor) apre il dialer con il numero precompilato
5. La web app non effettua la chiamata directly — apre il tastierino

## DEMO-SEED
Se `mk_s4_contacts` è vuoto (M02 non configurato), M11 usa 4 contatti demo:
- Mamma (Elena) +39 340 555 0199 — call + chat
- Papà (Marco) +39 347 882 1140 — call + chat
- Nonna Lucia +39 333 901 4421 — call only
- Samuele @samu_kid8 — chat only (no phone)
