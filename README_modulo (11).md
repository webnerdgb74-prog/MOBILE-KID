# M18 — Consenso GDPR

> Gestione consensi GDPR per minori (obbligatorio). 8 tipi di consenso, revocabili, con audit trail completo.
> Policy v1.0. Export log in JSON per compliance.

## Consegna (Regola 6)
| File | Descrizione |
|---|---|
| `index.html` | GDPR consent manager (390px) con 8 tipi + audit + export |
| `assets/silos_s12_schema.md` | Schema S12 completo |
| `assets/design_system.md` | Design system M18 |
| `README_modulo.md` | Questo file |
| `mobile_kid_privacy_consenso_reference.html` | UI riferimento (stitch) |

## Silos toccati
| Silos | Chiave | Operazioni |
|---|---|---|
| **S12** Consenso GDPR | `mk_s12_consent` (shared con M17) | read+write: 8 consent types + audit log |
| **S2** Bambino | `mk_s2_children` | read: child_id per FK |

### 8 Consent Types
| Type | Label | Required | Withdrawable |
|---|---|---|---|
| data_processing | Elaborazione Dati | ✓ (obbligatoria) | ✗ |
| camera | Fotocamera | ✗ | ✓ |
| mic | Microfono | ✗ | ✓ |
| social_internal | Social Interno | ✗ | ✓ |
| external_social_yt | YouTube Supervisionato | ✗ | ✓ |
| external_social_ig | Instagram Teen | ✗ | ✓ |
| external_social_tt | TikTok Teen | ✗ | ✓ |
| backup_export | Backup & Esportazione | ✗ | ✓ |

## Dipendenze
TailwindCSS CDN + Google Fonts + Material Symbols · localStorage (shared con M17) · Nessun asset bloccante

## Architettura
- **Info banner**: "Obbligatorio per minori" + shield_lock icon
- **Consent list**: 8 card con icona + label + desc + toggle checkbox + status badge + timestamp
- **data_processing**: obbligatorio, toggle disabled quando concesso
- **Header badge**: conteggio granted/8 (emerald quando ≥1, amber quando 0)
- **Audit log**: ultime 30 modifiche con label + data + policy version + Concesso/Revocato
- **Export JSON**: download completo log consenso con policy_version + child_id + timestamp

## Guardian markers
9 coppie PATCH-START/PATCH-END M18_consenso_gdpr:*

## NO PINK
`#E11D48`: **0 occorrenze** ✓

## Test scenarios
1. **Grant camera**: toggle Fotocamera → Concesso → toast → audit log mostra entry
2. **Required lock**: prova a revocare Elaborazione Dati → toast "obbligatoria" → toggle resta checked
3. **Revoke**: toggle Social Interno off → Revocato → audit log mostra revoca con timestamp
4. **Export**: tap Esporta → file JSON con tutti i record consenso scaricato
5. **Cross-module**: M17 logga in S12 quando si cambiano permessi contatto → visibili in M18 audit log
