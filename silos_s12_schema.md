# M18 — Silos S12 Schema (GDPR Consent)

## S12 — Consenso GDPR (read + write)

**Chiave**: `mk_s12_consent` (array, shared con M17)

### Schema completo
| Campo | Tipo | Descrizione |
|---|---|---|
| `consent_id` | string | PK (`cs_<timestamp>_<random>`) |
| `child_id` | string | FK a S2 |
| `contact_id` | string\|null | FK a S4 (solo per permessi contatto da M17) |
| `consent_type` | string | Uno degli 8 tipi |
| `granted` | bool | true=concesso, false=revocato |
| `granted_by` | `parent`\|`child_witnessed` | Chi ha dato il consenso |
| `policy_version` | string | `1.0` |
| `granted_at` | ISO 8601 | Timestamp |
| `withdrawable` | bool | Se revocabile |
| `withdrawn_at` | ISO 8601\|null | Timestamp revoca |

### 8 consent_type
1. `data_processing` — base, required, not withdrawable
2. `camera` — fotocamera
3. `mic` — microfono
4. `social_internal` — bacheca chiusa
5. `external_social_yt` — YouTube Kids
6. `external_social_ig` — Instagram Teen
7. `external_social_tt` — TikTok Teen
8. `backup_export` — export JSON

### Cross-module con M17
M17 scrive in S12 quando si cambiano permessi contatto:
- `consent_type`: `telephone_call` | `video_call` | `social_chat` | `gif_sharing`
- `contact_id`: il contatto modificato

M18 legge tutti i record S12 (sia propri che di M17) nell'audit log.

## Flussi
1. **Load**: `getLatestByType(type, child_id)` per ogni tipo → stato toggle
2. **Toggle on**: `addConsent({granted:true, ...})` → nuovo record
3. **Toggle off**: `addConsent({granted:false, withdrawn_at:now, ...})` → nuovo record
4. **Required**: `data_processing` non revocabile (toggle disabled quando checked)
5. **Export**: `getConsents()` → JSON download
