# M17 — Silos Integration (S4 + S12)

## S4 — Rubrica (read + write)
**Chiave**: `mk_s4_contacts` (shared con M02/M11)

### Campi scritti da M17
| Campo | Tipo | Valori |
|---|---|---|
| `permissions.can_call` | bool | Chiamate telefoniche |
| `permissions.can_video` | bool | Videochiamate |
| `permissions.can_chat` | bool | Chat social |
| `permissions.can_share_gif` | bool | Invio GIF |
| `time_window` | string | `always` \| `07:00-21:00` \| `15:00-20:00` |

## S12 — Consenso GDPR (write) — NUOVO SILOS
**Chiave**: `mk_s12_consent` (array)

Per ogni cambio permesso (old ≠ new), M17 crea un record:
```
{ consent_id, child_id, contact_id, consent_type, granted, granted_by, policy_version, granted_at, withdrawable }
```

### consent_type mapping
| S4 permission | S12 consent_type |
|---|---|
| can_call | telephone_call |
| can_video | video_call |
| can_chat | social_chat |
| can_share_gif | gif_sharing |

## Flussi
1. **Load contacts**: `Silos.getContacts()` → filter visible → selector
2. **Select**: tap contact → `renderPermissionPanel()` mostra permessi attuali
3. **Toggle**: checkbox change → stato locale
4. **Save**: confronta old vs new → per ogni diff, `Silos.addConsent({...})` → `Silos.upsertContact({...permissions, time_window})`
5. **Audit**: `Silos.getConsentsForContact(cid)` → ultime 10 entry renderizzate
