# M05 — Silos S5 Schema + IndexedDB

## S5 — Quaderno (localStorage metadata)

**Chiave**: `mk_s5_entries` · **Tipo**: array

| Campo | Tipo | Descrizione |
|---|---|---|
| `entry_id` | string | PK (`e_<timestamp>`) |
| `child_id` | string | FK a S2 |
| `type` | `photo`\|`drawing`\|`gif`\|`lens_card`\|`diary_page` | Tipo di contenuto |
| `blob_path` | string\|null | Chiave IndexedDB (null per note e bozze disegno) |
| `thumbnail_data_url` | string\|null | Data URL JPEG 200px (null per note) |
| `title` | string | Titolo |
| `tags` | array | Tag (es. Animali, Spazio) |
| `lens_data` | object\|null | Solo per lens_card: {object_name, category, facts} |
| `drawing_history` | array\|null | Solo per drawing: versioni |
| `note_text` | string\|null | Solo per diary_page |
| `created_at` | ISO 8601 | Timestamp |
| `updated_at` | ISO 8601 | Timestamp |

## IndexedDB — Blob storage

**Database**: `mk_quaderno_db` (version 1)
**Object store**: `blobs` (key-value, key = `blob_path`)

| Operazione | Metodo |
|---|---|
| Put blob | `BlobDB.put(key, blob)` |
| Get blob | `BlobDB.get(key)` → Blob |
| Delete blob | `BlobDB.delete(key)` |

Il blob originale (File) viene salvato in IndexedDB; solo il thumbnail (data URL 200px) va in localStorage per rendering rapido della gallery.

## Flussi
1. Add photo → `makeThumbnail(file)` → `BlobDB.put(blob_path, file)` + `Silos.upsertEntry({...})`
2. Add drawing → `Silos.upsertEntry({type:'drawing', blob_path:null, ...})` (bozza, M06 riempie)
3. Add note → `Silos.upsertEntry({type:'diary_page', note_text:...})`
4. Delete → `BlobDB.delete(blob_path)` + `Silos.removeEntry(entry_id)`
5. Render gallery → `Silos.getEntries()` → filter → grid con thumbnail_data_url
