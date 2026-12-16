# M05 — Quaderno

> Archivio locale delle creazioni del bambino: foto, disegni, GIF, schede Lens e note.
> Usa **IndexedDB** per i blob (immagini) e **localStorage** per i metadati (S5).
> Nessun cloud — tutti i dati restano sul telefono.

---

## Consegna (Regola 6)

| File | Descrizione |
|---|---|
| `index.html` | Gallery quaderno standalone (390px) con IndexedDB + localStorage |
| `assets/silos_s5_schema.md` | Schema S5 + IndexedDB blob store |
| `assets/design_system.md` | Design system M05 |
| `README_modulo.md` | Questo file |

---

## Silos toccati

| Silos | Chiave | Tipo | Operazioni M05 |
|---|---|---|---|
| **S5** Quaderno | `mk_s5_entries` (localStorage) | array | read/write/delete entry metadata |
| **S5 blobs** | `mk_quaderno_db` (IndexedDB) | object store | read/write/delete image blobs |
| **S2** Bambino | `mk_s2_children` (localStorage) | array | read: `child_id` per FK |

### Schema entry S5
```
{ entry_id, child_id, type, blob_path, thumbnail_data_url,
  title, tags[], lens_data, drawing_history[], note_text,
  created_at, updated_at }
```

- `type`: `photo` | `drawing` | `gif` | `lens_card` | `diary_page`
- `blob_path`: chiave IndexedDB per il blob originale (null per drawing bozze e note)
- `thumbnail_data_url`: data URL JPEG 200px max (canvas resize)

---

## Dipendenze

- TailwindCSS CDN + Google Fonts + Material Symbols
- **IndexedDB API** (blob storage, `mk_quaderno_db` → `blobs` store)
- **localStorage** (S5 metadata, condiviso con M02/M04)
- **FileReader + Canvas** (thumbnail generation)
- Nessun framework JS, nessun asset bloccante

---

## Architettura

### Gallery grid
- Grid 2 colonne con card per ogni entry
- Thumbnail (immagine o icona per tipo) + type badge + titolo + tags
- Click → apre detail modal

### Stats banner
- 4 counter cards: Foto, Disegni, GIF, Lens (conteggi dinamici da S5)
- Header subtitle con totale elementi

### Filter chips
- 6 filtri: Tutte / Foto / Disegni / GIF / Lens / Note

### Add modal (bottom sheet)
- 3 tipi: Foto (file upload), Disegno (bozza + tags), Nota (title + text)
- **Foto**: FileReader → Canvas thumbnail 200px → blob originale in IndexedDB → entry in localStorage
- **Disegno**: title + tag chips (bozza, M06 Lavagna riempirà il blob)
- **Nota**: title + textarea → diary_page entry

### Detail modal
- Full image o testo nota
- Type badge + data creazione
- Tags
- Delete button (rimuove entry da localStorage + blob da IndexedDB)

### FAB (Floating Action Button)
- Pulsante fisso in basso destra con animazione fab-pulse
- Apre l'add modal

### Empty state
- Messaggio amichevole quando il quaderno è vuoto
- CTA "Aggiungi il primo elemento"

---

## Guardian markers (Regola 9)

16 coppie `PATCH-START` / `PATCH-END M05_quaderno:*`:
- `tailwind_config`, `cartoon_styles`
- `app_header`, `stats_banner`, `type_stats`, `filter_chips`, `gallery_grid`
- `fab_add`, `add_modal`, `detail_modal`
- `storage_layer`, `gallery_render`, `filter_script`, `add_modal_script`, `detail_modal_script`, `init`

---

## NO PINK
- `#E11D48`: **0 occorrenze** ✓
- Palette: amber, sunny, sky, emerald, violet, cobalt — nessun rosa

---

## Test scenarios (4)

1. **Add photo**: tap FAB → Foto → scegli immagine → titolo → Salva → entry appare in gallery con thumbnail. Reload → persistente.
2. **Add drawing**: tap FAB → Disegno → titolo "Dino" → tag Animali+Spazio → Salva → bozza appare in gallery con icona brush.
3. **Add note**: tap FAB → Nota → titolo + testo → Salva → entry appare in gallery. Tap entry → detail mostra il testo.
4. **Delete**: tap entry → detail → Elimina → conferma → entry rimossa. Filter per tipo → conteggi aggiornati.

---

## Bug noti
Nessuno al rilascio v1.0.

---

## Prossimo modulo
**M06 Lavagna** (BLOCKED A11 libreria grafica) o **M11 Telefono** (dipende S4, già popolato da M02).
