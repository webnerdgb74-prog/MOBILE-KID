# Mobile Kid - Stato del progetto

Data ultimo aggiornamento: 2026-12-16

## Asset ricevuti
- A02 FreeLLMAPI endpoint + provider keys (PARZIALE - manca unified key)
- A04 URL repo GitHub + PAT (SBLOCCATO)
- A05 Vercel team + project + CLI token (SBLOCCATO)

## Moduli sviluppati
- M00 Branding v1.0 (DONE) - boot splash + animated mascot
  - URL pubblico: https://mobile-kwfdj644z-gb-faef.vercel.app/src/modules/M00_branding/index.html
- M02 Pannello Genitore v1.0 (DONE) - PIN gate (SHA-256) + 3-tab config + localStorage silos (S1/S2/S4)
  - URL pubblico: https://mobile-kwfdj644z-gb-faef.vercel.app/src/modules/M02_pannello_genitore/index.html
  - Silos: S1 (config genitore), S2 (profilo bambino), S4 (rubrica contatti)
  - Funzioni: PIN create/enter/change/reset, profilo bambino, mascotte, limiti tempo, sezioni toggle, contatti Tel/Social, backup JSON export/import
  - NO PINK verificato, 18 guardian markers, DEMO-SEED dichiarato
- M04 Dock/Burger/Giochi v1.0 (DONE) - home launcher + activity center
  - URL pubblico: https://mobile-kwfdj644z-gb-faef.vercel.app/src/modules/M04_dock_burger_giochi/index.html
  - Silos: S1 (read enabled_sections), S2 (read+write total_score/badges_earned/game_records)
  - Funzioni: Mac-style dock filtrato, burger drawer, fan drawer, bacheca trofei (6 badge), 3 giochi formativi, filter chips
  - NO PINK verificato (0 #E11D48), 23 guardian markers, DEMO-SEED fallback
- M05 Quaderno v1.0 (DONE) - archivio locale con IndexedDB + localStorage
  - URL pubblico: https://mobile-kwfdj644z-gb-faef.vercel.app/src/modules/M05_quaderno/index.html
  - Silos: S5 (entries localStorage + blobs IndexedDB), S2 (read child_id)
  - Funzioni: gallery grid, filter per tipo, add photo/drawing/note, detail modal, delete, FAB, type stats
  - NO PINK verificato (0 #E11D48), 16 guardian markers
- M11 Telefono v1.0 (DONE) - rubrica sicura bambino con chiamate tel:
  - URL pubblico: https://mobile-kwfdj644z-gb-faef.vercel.app/src/modules/M11_telefono/index.html
  - Silos: S4 (read contacts da M02), S2 (read child name)
  - Funzioni: search, filter per relation, call modal con tel: URL, chat button (rimanda a M09)
  - NO PINK verificato (0 #E11D48), 10 guardian markers, DEMO-SEED fallback
- M15 Mascotte v1.0 (DONE) - customizer mascotte con live SVG preview
  - URL pubblico: https://mobile-kwfdj644z-gb-faef.vercel.app/src/modules/M15_mascotte/index.html
  - Silos: S2 (read+write mascotte_config: name, bandana, glasses, body, accessory)
  - Funzioni: 5 bandana NO PINK, 4 occhiali, 3 colori corpo, 4 accessori, random look, live SVG
  - NO PINK verificato (0 #E11D48), 13 guardian markers
- M16 Diario v1.0 (DONE) - diario attività con mood + timeline
  - URL pubblico: https://mobile-kwfdj644z-gb-faef.vercel.app/src/modules/M16_diario/index.html
  - Silos: S5 (read entries), S2 (read game_records), S11 (read+write mood+note — NUOVO)
  - Funzioni: 4 mood emoji, daily note, timeline raggruppata per giorno, filter chips, empty state
  - NO PINK verificato (0 #E11D48), 11 guardian markers
- M17 Permessi Contatto v1.0 (DONE) - permessi granulari + audit GDPR
  - URL pubblico: https://mobile-kwfdj644z-gb-faef.vercel.app/src/modules/M17_permessi_contatto/index.html
  - Silos: S4 (read+write permissions+time_window), S12 (write consent log — NUOVO)
  - Funzioni: contact selector, 4 toggle (call/video/chat/gif), 3 fasce orarie, audit log S12
  - NO PINK verificato (0 #E11D48), 8 guardian markers
- M18 Consenso GDPR v1.0 (DONE) - 8 consent types + audit + export
  - URL pubblico: https://mobile-kwfdj644z-gb-faef.vercel.app/src/modules/M18_consenso_gdpr/index.html
  - Silos: S12 (read+write 8 consent types + audit log, shared con M17)
  - Funzioni: 8 toggle (data_processing required, 7 withdrawable), status badge, audit log 30 voci, export JSON
  - NO PINK verificato (0 #E11D48), 9 guardian markers

## Moduli in coda
M01_involucro (BLOCKED A13), M03_canali_siti (BLOCKED A06/A07),
M06_lavagna (BLOCKED A11),
M07_fotocamera_gif (BLOCKED A13), M08_lens (BLOCKED A10), M09_social (BLOCKED A01/A15),
M10_musica (BLOCKED A12), M12_biblioteca (BLOCKED A08),
M13_hub_ai (CONFIG OK), M14_pubblicazione (DONE),
M19_boutique (TODO), M20_storytelling (TODO)

## Git + Vercel status
- Repo GitHub: https://github.com/webnerdgb74-prog/MOBILE-KID.git
- Vercel project: mobile-kid (public, sso_protection=null)
- Auto-deploy: ATTIVO (ogni push su main -> deploy production)
- Production URL (latest): https://mobile-kwfdj644z-gb-faef.vercel.app/
- Dashboard root: https://mobile-kwfdj644z-gb-faef.vercel.app/
- M00 Branding splash: https://mobile-kwfdj644z-gb-faef.vercel.app/src/modules/M00_branding/index.html
- M02 Pannello Genitore: https://mobile-kwfdj644z-gb-faef.vercel.app/src/modules/M02_pannello_genitore/index.html
- M04 Home Launcher: https://mobile-kwfdj644z-gb-faef.vercel.app/src/modules/M04_dock_burger_giochi/index.html
- M05 Quaderno: https://mobile-kwfdj644z-gb-faef.vercel.app/src/modules/M05_quaderno/index.html
- M11 Telefono: https://mobile-kwfdj644z-gb-faef.vercel.app/src/modules/M11_telefono/index.html
- M15 Mascotte: https://mobile-kwfdj644z-gb-faef.vercel.app/src/modules/M15_mascotte/index.html
- M16 Diario: https://mobile-kwfdj644z-gb-faef.vercel.app/src/modules/M16_diario/index.html
- M17 Permessi: https://mobile-kwfdj644z-gb-faef.vercel.app/src/modules/M17_permessi_contatto/index.html
- M18 GDPR: https://mobile-kwfdj644z-gb-faef.vercel.app/src/modules/M18_consenso_gdpr/index.html
