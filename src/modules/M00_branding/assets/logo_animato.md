# Asset: logo_animato.html

## Tipo
HTML standalone — logo vettoriale SVG animato della mascotte Mobile Kid.

## Sorgente
- Originale stitch: `ui_ref/stitch_animated_ui_app_experience/mobile_kid_logo_animato/code.html`
- Copia di lavoro: `src/assets/loghi/logo_animato.html` + `src/modules/M00_branding/assets/logo_animato.html`

## Specifiche tecniche
- **Dimensioni**: 413 righe, ~21KB
- **SVG viewBox**: `0 0 360 320`
- **Linguaggio**: HTML5 + SVG inline + Tailwind CDN + CSS3 animations
- **Font**: Fredoka (display), Nunito (body) — caricati via Google Fonts
- **Nessun framework JS**: vanilla JavaScript, IIFE pattern

## Componenti SVG
- **Phone chassis**: rettangolo arrotondato con gradiente blu (`#38BDF8` → `#1D4ED8` → `#0037B0`)
- **Screen**: giallo sunny (`#FEF9C3` → `#FDE047`) con riflesso diagonale
- **Bandana**: arancione `#EA580C` con knot + fluttering tails + 3 pallini bianchi
- **Occhiali wayfarer**: lens gradiente nero (`#1E293B` → `#090D16`) con riflessi ciano
- **Braccia che salutano**: animazione `arm-wave-left/right` 0.7s ease-in-out infinite
- **Guance arancioni**: `#FB923C` con bordo `#C2410C`
- **Sorriso cartoonesco**: `#991B1B` + `#FB923C`
- **Speech bubble**: giallo sunny con testo "COOL!" rotante tra 5 frasi

## Animazioni
| Nome | Durata | Funzione | Trigger |
|---|---|---|---|
| `mascot-party` | 1.1s | ease-in-out infinite | default mode |
| `mascot-dance` | 0.85s | ease-in-out infinite | button "Ballo" |
| `mascot-bounce` | 0.72s | cubic-bezier(0.34, 1.56, 0.64, 1) infinite | button "Rimbalzo" |
| `arm-wave-left/right` | 0.7s | ease-in-out infinite | sempre attivo |
| `bandana-flutter` | 0.9s | ease-in-out infinite | sempre attivo |
| `bubble-float` | 2.2s | ease-in-out infinite | sempre attivo |
| `glint-slide` | 3.2s | ease-in-out infinite | occhiali |
| `star-twinkle` | 1.8s | ease-in-out infinite | decorazioni |
| `jump-now` | 240ms | cubic-bezier | tap / button "Salta!" |

## Interazioni
- **Tap area mascotte**: triggerJump() → cambia frase bubble + animazione jump
- **Button "Festa"**: mode-party (default)
- **Button "Ballo"**: mode-dance
- **Button "Rimbalzo"**: mode-bounce
- **Button "Salta!"**: triggerJump()

## Frasi bubble (rotazione)
`['COOL!', 'CIAO!', 'GIOCA!', 'SUPER!', 'BOING!']`

## Direttive di design rispettate
- **NO PINK**: dichiarato nei commenti alle righe 233, 258, 303, 338
- Bandana `#EA580C` (Bright Orange-Red)
- Cheeks `#FB923C` (Warm Orange)
- Decorazioni `#FACC15` (sunny) e `#38BDF8` (sky-pop)

## Guardian
Marker `<!-- PATCH-START M00_branding:logo_animato -->` e `<!-- PATCH-END M00_branding:logo_animato -->` da aggiungere in `index.html` del modulo quando si incorpora.

## Dipendenze
- Tailwind CDN (`https://cdn.tailwindcss.com`) — per produzione Android Capacitor va compilato
- Google Fonts (Fredoka, Nunito) — per Android offline va scaricato localmente
- **MANCA Source Code Pro** nel link Google Fonts — il design system lo richiede per PIN/timer. Da integrare in M01 Involucro.

## Asset collegato
- **A09 Logo + mascotte ufficiali in SVG/PNG trasparente**: ANCORA BLOCCATO. Questo HTML è una bozza di riferimento. Quando Giovanni fornirà l'SVG/PNG ufficiale trasparente, sostituirà l'SVG inline in questo file.

## Stato
- **Versione**: 1.0 (bozza stitch)
- **Conforme design system**: SÌ (colori, font, animations)
- **Conforme direttive utente**: SÌ (NO PINK rispettato)
- **Production-ready**: PARZIALE — dipendenze CDN/Google Fonts da rendere offline per Android
