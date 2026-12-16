# M17 — Permessi Contatto

> Gestione granulare permessi per contatto: chiamate, video, chat, GIF + fascia oraria.
> Audit trail GDPR in S12 (consenso concesso/revocato con timestamp).

## Consegna (Regola 6)
| File | Descrizione |
|---|---|
| `index.html` | Permessi granulari (390px) con contact selector + audit log |
| `assets/silos_integration.md` | S4 + S12 integration |
| `assets/design_system.md` | Design system M17 |
| `README_modulo.md` | Questo file |
| `mobile_kid_permessi_contatto_reference.html` | UI riferimento (stitch) |

## Silos toccati
| Silos | Chiave | Operazioni |
|---|---|---|
| **S4** Rubrica | `mk_s4_contacts` | read+write: permissions (can_call/video/chat/share_gif) + time_window |
| **S12** Consenso GDPR | `mk_s12_consent` (NUOVO) | write: audit log per ogni cambio permesso |

### S12 Schema
```
{ consent_id, child_id, contact_id, consent_type, granted (bool),
  granted_by ("parent"), policy_version, granted_at, withdrawable, withdrawn_at }
```

## Dipendenze
TailwindCSS CDN + Google Fonts + Material Symbols · localStorage (shared con M02) · Nessun asset bloccante

## Architettura
- **Contact selector**: scrollable orizzontale con avatar + nome breve, opt-selected
- **Permission panel** (per contatto selezionato):
  - Header con avatar + nome + telefono
  - 4 toggle: Chiamate (emerald), Videochiamate (cobalt), Chat Social (cobalt), Invio GIF (amber)
  - Fascia oraria: Sempre / Giorno 07-21 / Pomeriggio 15-20
  - Salva → scrive S4.permissions + S4.time_window + logga cambi in S12
- **Consent audit log**: ultime 10 modifiche con tipo permesso + data + Concesso/Revocato

## Guardian markers
8 coppie PATCH-START/PATCH-END M17_permessi_contatto:*

## NO PINK
`#E11D48`: **0 occorrenze** ✓

## Test scenarios
1. **Select contact**: tap Mamma → panel mostra permessi attuali
2. **Toggle video**: attiva Videochiamate per Mamma → Salva → S12 logga "video_call Concesso"
3. **Change window**: tap "Pomeriggio 15-20" per Samuele → Salva → time_window salvato in S4
4. **Audit log**: dopo 2-3 cambi → storico mostra entry con timestamp + stato
5. **Cross-module**: apri M11 Telefono → permessi aggiornati (chat button appare/scompare)
