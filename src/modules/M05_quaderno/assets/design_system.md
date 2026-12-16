# M05 — Design System

## Palette (NO PINK: 0 #E11D48)

| Token | Hex | Uso |
|---|---|---|
| ink | #090D16 | Bordi, ombre |
| sunny | #FACC15 | CTA Salva, filter attivo, drawing badge |
| amber-pop | #EA580C | Foto badge, FAB |
| sky-pop | #38BDF8 | Stats banner |
| emerald-pop | #059669 | Lens badge, Nota type |
| violet-pop | #7E22CE | GIF badge |
| cobalt-pop | #2563EB | diary_page badge |
| light-primary | #0037B0 | Lock button |

## Componenti
- **Gallery card**: `aspect-square` thumbnail + type badge + title + tags
- **FAB**: `fixed bottom-24 right-4 w-14 h-14 rounded-full` con `fab-pulse` animation
- **Add modal**: bottom sheet `translate-y-full` ↔ `translate-y-0` (260ms)
- **Detail modal**: centered `modal-in` animation (scale + translateY)
- **Type badge**: `px-gutter-xs rounded-full border` con colore per tipo
- **Empty state**: dashed border card con icona inbox + CTA

## Typography
Fredoka (headline/label), Nunito (body/title), Source Code Pro (mono/timestamps).
