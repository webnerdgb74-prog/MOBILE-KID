# M00 — Branding

## Stato
- **Sviluppo**: COMPLETATO (v1.0 bozza, in attesa di A09 SVG ufficiale)
- **Asset A09 (SVG/PNG trasparente ufficiale)**: BLOCCATO — bozza HTML usata come placeholder
- **Auto-deploy**: triggera deploy Vercel su push main

## consegna Regola 6
- ✓ `index.html` standalone (boot splash + logo animato interattivo)
- ✓ `assets/` cartella con markdown per ciascun asset:
  - `assets/logo_animato.md`
  - `assets/logo_3d.md`
  - `assets/mascotte_base.md`
  - `assets/design_system.md`
- ✓ `README_modulo.md` (questo file)
- N/A key folder: M00 non gestisce segreti (nessun token API)

## File del modulo
```
src/modules/M00_branding/
├── index.html                                      # boot splash standalone
├── README_modulo.md                                # questo file
├── assets/
│   ├── logo_animato.html                           # SVG mascotte animata
│   ├── logo_animato.md                             # markdown descrittivo
│   ├── logo_3d.html                                # logo 3D cartoonesco
│   ├── logo_3d.md
│   ├── mascotte_base.png                           # mascotte PNG (bozza)
│   ├── mascotte_base.md
│   ├── design_system.md                            # design system reference
│   └── (Tailwind config inline in index.html)
├── mobile_kid_logo_animato_reference.html          # reference stitch originale
└── mobile_kid_sviluppatore_contatti_reference.html # reference schermata About
```

## Funzioni del modulo
1. **Boot splash**: overlay di caricamento a tutto schermo con spinner + progress bar + status text che attraversa gli stadi di inizializzazione (S1, S2, S3, S8). Si dissolve dopo ~3s.
2. **Logo animato interattivo**: mascotte SVG con bandana arancione `#EA580C` + occhiali wayfarer + braccia che salutano + speech bubble rotante tra 5 frasi (`COOL!`, `CIAO!`, `GIOCA!`, `SUPER!`, `BOING!`).
3. **Mode switch**: 4 pulsanti cartoon (Festa / Ballo / Rimbalzo / Salta!) che cambiano l'animazione del mascotte.
4. **Tap interaction**: tap sull'area mascotte triggera jump + cambio frase bubble.
5. **Reduced-motion support**: `@media (prefers-reduced-motion: reduce)` disabilita tutte le animazioni.

## Silos toccati
M00 Branding **non legge né scrive** silos dati utente. È un modulo puramente presentazionale.
- **Indiretto**: il boot sequence script mostra messaggi di stato che menzionano i silos S1, S2, S3, S8 a scopo narrativo, ma NON accede davvero ai dati. L'accesso reale ai silos avviene nei moduli M01-M14.

## Dipendenze
- **Tailwind CSS** via CDN (`https://cdn.tailwindcss.com?plugins=forms,container-queries`) — per production Android Capacitor va compilato (TODO in M01)
- **Google Fonts**: Fredoka (600, 700), Nunito (700, 800), Source Code Pro (700) — per Android offline va scaricato localmente
- **Nessuna dipendenza JS esterna**: vanilla JavaScript con pattern IIFE

## Guardian (Regola 0)
Marker `<!-- PATCH-START M00_branding:<sezione> -->` / `<!-- PATCH-END M00_branding:<sezione> -->` presenti sulle sezioni critiche:
1. `tailwind_config` — configurazione Tailwind inline
2. `cartoon_styles` — stili cartoon base (shadow, press)
3. `logo_animato_animations` — tutte le keyframes + selettori animazione
4. `boot_overlay` — CSS overlay di boot
5. `boot_overlay_markup` — markup overlay di boot
6. `logo_interactions_script` — JS interazioni mascotte + mode switch
7. `boot_sequence_script` — JS sequenza di boot con progress bar

## Direttive di design rispettate
- ✓ **NO PINK**: nessun rosa nel logo. Bandana `#EA580C`, cheeks `#FB923C`, decorations `#FACC15` + `#38BDF8`.
- ✓ **Cartoon ink outlines**: `#090D16` per borders e shadows (2.5–6.5px stroke-width).
- ✓ **Hard-offset shadows**: `0 5px 0 #090D16` per stage, `0 3px 0 #090D16` per buttons.
- ✓ **Pill/cushion radii**: zero sharp corners, radius `10px`–`28px` + `9999px` full.
- ✓ **Press feedback**: `.cartoon-btn:active` translateY(2px) + shadow collapse.
- ✓ **Touch target min 44×44px**: pulsanti `px-3 py-1.5` + label-lg → >44px.
- ✓ **Mobile-first 390px**: layout `max-w-md mx-auto` con padding `p-4`.
- ✓ **Italian voice**: tutti i label in italiano ("Festa", "Balto", "Rimbalzo", "Salta!", "Caricamento in corso…").

## Asset A09 — cosa manca
L'SVG/PNG trasparente ufficiale della mascotte non è ancora stato fornito da Giovanni. Quando arriverà:
1. Sostituire l'SVG inline in `index.html` con il riferimento `<img src="assets/mascotte_ufficiale.svg">` (se SVG ottimizzato) oppure mantenere inline (se SVG ha animazioni interne).
2. Aggiornare `assets/mascotte_ufficiale.md` con licenza + varianti (colori, accessori).
3. Aggiornare `mascotte_base.md` deprecando la bozza PNG.
4. Esportare varianti: favicon 32×32, app icon 512×512, splash 1024×1024.

## Moduli collegati
- **M01 Involucro Capacitor**: il boot splash sarà la prima schermata caricata dal WebView Android. M01 deve configurare Capacitor per puntare a `src/modules/M00_branding/index.html` come entrypoint iniziale (oppure usare il routing del progetto root).
- **M02 Pannello genitore**: dopo il boot splash, il flusso reindirizza a M02 (se primo avvio) o a M04 home launcher (se configurazione esiste). Il redirect è attualmente disabilitato (placeholder) — si implementa in M02.
- **M04 Dock/burger/giochi**: il logo brand può comparire anche nell'header dell'home launcher.
- **Tutti i moduli**: il design system `assets/design_system.md` è il reference condiviso.

## Test da eseguire
1. **Dry test browser**: aprire `index.html` in browser Chrome/Safari/Firefox mobile viewport 390×844.
   - Verificare boot overlay si dissolve dopo ~3s
   - Verificare logo animato in mode-party di default
   - Verificare click su mascotte → jump + cambio frase
   - Verificare click su "Ballo" → mode-dance
   - Verificare click su "Rimbalzo" → mode-bounce
   - Verificare click su "Salta!" → jump
2. **Test reduced-motion**: attivare `prefers-reduced-motion` in DevTools → tutte le animazioni devono fermarsi.
3. **Test Capacitor WebView** (quando M01 sarà pronto): caricare in Android Emulator, verificare Tailwind+fonts caricano, animazioni fluide.
4. **Test offline**: disabilitare rete → CDN Tailwind non carica. Per Android offline va compilato (TODO M01).

## Bug noti
- Nessuno al momento.
- Discrepanza da chiarire: design system elenca `Berry Pink #E11D48` tra i colori playful, ma la direttiva utente vieta il rosa nel logo. Da chiarire con Giovanni se il rosa è vietato ovunque o solo nel logo.

## Via libera prossimo modulo
In attesa di "via" di Giovanni per **M02 Pannello genitore** (prossimo modulo nell'ordine di dipendenza).
