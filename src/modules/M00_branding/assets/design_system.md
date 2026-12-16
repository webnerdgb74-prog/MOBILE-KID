# Asset: design_system.md

## Tipo
Markdown — design system reference completo per Mobile Kid.

## Sorgente
- Originale stitch: `ui_ref/stitch_animated_ui_app_experience/mobile_kid_design_system.md`
- Copia di lavoro: `src/styles/mobile_kid_design_system.md` + `src/modules/M00_branding/assets/design_system.md`

## Contenuto
- **Nome stile**: "Mobile Kid — Cartoon Playful"
- **Descrizione**: Tactile 3D cartoon design system, bold ink outlines, sunny high-contrast surfaces, bouncy micro-interactions

## Sezioni
1. **Colors**: palette completa YAML (light + dark mode)
   - Primary: Royal Blue `#0037B0` / Mascot Blue `#1D4ED8`
   - Accents: Sunny Yellow `#FACC15`, Sky Pop `#38BDF8`, Berry Pink `#E11D48` (DA VERIFICARE vs direttiva NO PINK), Emerald `#059669`, Violet `#7E22CE`
   - Ink: `#090D16` per borders e shadows
2. **Typography**: Fredoka (display/headline), Nunito (body/title/label), Source Code Pro (mono per PIN/timer)
3. **Layout & Spacing**: mobile-first 390px, 8px grid, touch target min 44×44px
4. **Elevation & Depth**: cartoon shadows `0 4px 0 #090D16` (button) / `0 6px 0 #090D16` (card)
5. **Shapes**: pill/cushion radii, zero sharp corners
6. **Motion**: press 120ms, dock-lift 180ms cubic-bezier(0.34, 1.56, 0.64, 1), drawer-enter 260ms
7. **Voice & Content**: italiano, "Ciao Leo!", "Scegli cosa fare", "Bravissimo!"
8. **Components**: Button, Card, Chip, Modal (in `components/` folder)

## Discrepanze da risolvere
1. **Berry Pink `#E11D48`** nel design system vs **direttiva utente "NO PINK"**: il design system elenca il rosa tra i colori playful, ma l'utente ha esplicitamente vietato il rosa nel logo. Da chiarire con Giovanni se:
   - Il rosa è vietato ovunque (anche in accenti di sezioni)
   - Solo vietato nel logo / mascotte
   - Sostituire con altro (es. Amber Pop `#EA580C`)
2. **Source Code Pro** non linkato in `logo_animato.html`: il design system lo richiede per mono-md (PIN/timer). Da integrare nel `index.html` root del progetto o nel layout condiviso.

## Uso
- Tutti i moduli M00-M20 devono referenziare questo design system
- Le configurazioni Tailwind di ogni schermata stitch sono allineate a questo documento
- Per build production Android Capacitor: compilare Tailwind da config YAML (richiede `tailwind.config.js`)

## Stato
- **Versione**: 1.0 (bozza stitch)
- **Production-ready**: PARZIALE — discrepanza Berry Pink da chiarire
