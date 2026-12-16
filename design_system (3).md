# M04 — Design System Reference

> Design system applicato al modulo M04, derivato da `src/styles/mobile_kid_design_system.md`.
> Conforme alla direttiva **NO PINK**: zero occorrenze di `#E11D48`.

---

## Palette (usata in M04)

| Token | Hex | Uso |
|---|---|---|
| `ink` | `#090D16` | Bordi, ombre, testo |
| `sunny` | `#FACC15` | CTA, filter chip attivo, score pill |
| `amber-pop` | `#EA580C` | Bandana, dock Canali, explore Crea GIF |
| `sky-pop` | `#38BDF8` | Welcome banner, dock Disegno, badge Pittore |
| `cobalt-pop` | `#2563EB` | Dock Social, badge Super Amico |
| `emerald-pop` | `#059669` | Dock Giochi, explore Quaderno, toast celebrazione |
| `violet-pop` | `#7E22CE` | Dock Musica/Scopri, badge Regista GIF |
| `light-primary` | `#0037B0` | Lock button, dock Libri, XP label |

## NO PINK
- `#E11D48`: **0 occorrenze** ✓
- `#FB7185`, `#F472B6`: 0 occorrenze ✓

---

## Componenti M04

### Mac-style Dock
- `position: fixed; bottom: 12px; max-width: md`
- Items: `w-12 h-12 rounded-md` con colori sezione
- Magnificazione: `scale(1 → 1.32)` basato su distanza puntatore (150px range)
- Lift: `translateY(0 → -28px)` proporzionale a scale
- Animazione tap: `dock-bounce` 300ms

### Burger drawer (sinistro)
- `position: fixed; left: 0; width: 18rem (w-72)`
- Slide: `-translate-x-full` ↔ `translate-x-0` (260ms cubic-bezier)
- Overlay: `bg-ink/50` con fade

### Fan drawer (destro)
- 5 fan-blade posizionati `absolute right-0 bottom-0`
- Transform-origin: `bottom right`
- Fan-open: 5 blade dispiegati ad ventaglio (0° → 72°, step 18°)
- Pivot button: `w-14 h-14 rounded-full` in basso a destra

### Trophy badge
- Grid 3 colonne
- Sbloccato: `bg-{color} text-{on-color} border-2 border-ink`
- Bloccato: `bg-light-surface-container text-light-on-surface-variant border-dashed`
- Icona cerchio `w-11 h-11 rounded-full`

### XP bar
- `h-3.5 rounded-full bg-light-surface-container border-2 border-ink`
- Fill: `bg-sunny border-r-2 border-ink` width dinamica

---

## Layout

- **Mobile-first 390px**: `max-w-md mx-auto`
- **Sticky header** + **scrollable main** + **fixed dock**
- Padding bottom `pb-28` per non coprire contenuto con il dock
- Spacing grid 8px (gutter-xs/sm/md/lg/xl, page-margin, section)

---

## Accessibilità

- `role="tablist"` implicito sui filter chips
- `aria-label` su burger, fan pivot, dock items
- Swipe gestures con fallback a button tap
- `prefers-reduced-motion`: disabilita dock magnification animation, panel-enter, fan transition
- Keyboard: Escape chiude i drawer
