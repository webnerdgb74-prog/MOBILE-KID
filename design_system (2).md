# M02 Pannello Genitore — Design System Reference

> Design system applicato al modulo M02, derivato da `src/styles/mobile_kid_design_system.md`.
> Conforme alla direttiva **NO PINK**: il Berry Pink `#E11D48` del design system reference NON è usato nell'UI reale.

---

## Palette colori (usata in M02)

| Token Tailwind | Hex | Uso in M02 |
|---|---|---|
| `ink` | `#090D16` | Bordi 2-3px, ombre hard-offset, testo ad alto contrasto |
| `sunny` | `#FACC15` | Primary CTA (Salva), tab attivo, badge contatti |
| `amber-pop` | `#EA580C` | Bandana mascotte, icone timer, badge avatar default |
| `sky-pop` | `#38BDF8` | Header profilo bambino, avatar Papà |
| `cobalt-pop` | `#2563EB` | Toggle Social attivo, opzioni bandana Blu |
| `emerald-pop` | `#059669` | Toggle Telefono attivo, export backup, pausa notturna |
| `violet-pop` | `#7E22CE` | Opzione bandana Viola, icona Lens |
| `light-primary` | `#0037B0` | Time limit attivo (60m), link testuali |
| `light-background` | `#F0F7FF` | Sfondo pagina |
| `light-surface` | `#FFFFFF` | Card, input fields |
| `light-surface-container` | `#E0F2FE` | Input sfondo, righe contatti |
| `light-error` | `#BA1A1A` | Rimuovi contatto, disinstalla (non in M02) |

## Colori PROIBITI (NO PINK)

| Hex | Nome | Motivo divieto |
|---|---|---|
| `#E11D48` | Berry Pink | Direttiva NO PINK — bandana deve essere amber `#EA580C`, guance `#FB923C` |
| `#FB7185` | Rose 400 | Variante rosa — non usare |
| `#F472B6` | Pink 400 | Non usare |

L'unica menzione di `#E11D48` in M02 è nella label UI: "Rosa (#E11D48) non consentito — direttiva NO PINK" come promemoria visivo per il genitore.

---

## Tipografia

| Token | Font | Pesi | Uso |
|---|---|---|---|
| `font-headline` | Fredoka | 600, 700 | Titoli, label, badge letterali |
| `font-title` | Nunito | 800 | Titoli righe, nomi contatti |
| `font-body` | Nunito | 600, 700 | Body copy, descrizioni |
| `font-label` | Fredoka | 700 | Label, pulsanti |
| `font-mono` | Source Code Pro | 700 | PIN, numeri telefono, timer |

Caricamento: Google Fonts CDN (`Fredoka:wght@600;700`, `Nunito:wght@600;700;800`, `Source+Code+Pro:wght@700`).

---

## Componenti usati

- **cartoon-shadow / cartoon-shadow-lg**: hard-offset `0 4px 0 #090D16` / `0 6px 0 #090D16`
- **cartoon-btn**: press feedback `translateY(2px)` + collapse shadow (120ms)
- **btn-3d-dome**: pulsante 3D con radial gradient highlight + outline giallo se `.is-selected`
- **pin-keypad-btn**: 64×64px, border 3px ink, ombra 4px, font mono 26px
- **pin-dot**: 16px circle, fill `#FACC15` quando riempito
- **tab-btn / tab-panel**: navigazione a 3 tab (Profilo / Impostazioni / Contatti)
- **interest-chip**: chip passioni, toggle `bg-sunny` attivo / `bg-light-surface` inattivo
- **perm-toggle**: toggle Tel/Social, emerald (phone) / cobalt (social)

---

## Layout

- **Mobile-first 390px**: `max-w-md mx-auto`
- **Spacing grid 8px**: gutter-xs(4) / gutter-sm(8) / gutter-md(12) / gutter-lg(16) / gutter-xl(24) / section(28) / page-margin(16)
- **Border radius**: sm(10) / DEFAULT(16) / md(20) / lg(24) / xl(28) / full(9999)
- **Touch target min 44×44px**: pulsanti header 44px, keypad 64px, chip ~36px height
- **Sticky header**: `sticky top-0 z-20`

---

## Mascotte (mini SVG nel PIN gate)

Ripresa dal M00 branding:
- Corpo telefono: gradiente `#38BDF8 → #1D4ED8 → #0037B0`
- Schermo: gradiente `#FEF9C3 → #FDE047`
- **Bandana**: `#EA580C` (amber) — NO PINK
- **Guance**: `#FB923C` (orange light) — NO PINK
- Occhiali: gradiente `#1E293B → #090D16`
- Bordo: `#090D16` stroke-width 5-6.5

---

## Accessibilità

- `role="dialog"` + `aria-modal="true"` sul PIN gate
- `role="tablist"` / `role="tab"` / `role="tabpanel"` sui tab
- `aria-pressed` su toggle (bandana, permessi, età)
- `aria-label` su pulsanti icona
- Supporto tastiera: digits 0-9 + Backspace sul PIN gate
- `prefers-reduced-motion`: disabilita `panel-enter` e `pin-shake`
