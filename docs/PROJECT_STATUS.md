# Mobile Kid - Stato del progetto

Data ultimo aggiornamento: 2026-12-16

## Asset ricevuti
- A02 FreeLLMAPI endpoint + provider keys (PARZIALE - manca unified key)
- A04 URL repo GitHub + PAT (SBLOCCATO - push iniziale riuscito)
- A05 Vercel team + project + CLI token (SBLOCCATO - auto-deploy attivo)

## Asset ancora mancanti
- A01 Supabase credenziali
- A03 Scheda master connessioni Giovanni
- A06/A07 Link canali/siti
- A08 Fonti libri/manga
- A09 Logo SVG/PNG trasparente
- A10 TensorFlow Lite / MobileNet per Lens
- A11 Libreria grafica lavagna
- A12 Asset audio player
- A13 Chiavi Android Capacitor
- A14 Keystore firma APK
- A15 Credenziali social supervisionati

## Git + Vercel status
- Repo GitHub: https://github.com/webnerdgb74-prog/MOBILE-KID.git (main, pushed)
- Vercel team: gb-faef (team_c5PMDyTAYc4NL7xagn2Vy9ao)
- Vercel project: mobile-kid (prj_R68tmNJdBBgMj03DjSU7f0969LtI)
- Auto-deploy: ATTIVO (ogni push su main → deploy production Vercel)
- Production URL (latest): https://mobile-hoddqmybr-gb-faef.vercel.app
- Dashboard: https://vercel.com/gb-faef/mobile-kid

## Token / chiavi (tutti in key_folders/M14_pubblicazione/.env, chmod 600, gitignored)
- GITHUB_TOKEN
- VERCEL_TOKEN (CLI token, vcp_...)
- VERCEL_TEAM_ID, VERCEL_PROJECT_NAME

## Moduli con reference UI disponibile
M00_branding (2), M02_pannello_genitore (2), M03_canali_siti (1), M04_dock_burger_giochi (2),
M11_telefono (3), M15_mascotte (1), M16_diario (1), M17_permessi_contatto (1),
M18_consenso_gdpr (1), M19_boutique (1), M20_storytelling (1)

## Moduli senza reference UI (da sviluppare da zero)
M01_involucro, M05_quaderno, M06_lavagna, M07_fotocamera_gif, M08_lens,
M09_social, M10_musica, M12_biblioteca, M13_hub_ai (config only), M14_pubblicazione (config only)
