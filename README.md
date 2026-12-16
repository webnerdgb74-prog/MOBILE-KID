# Mobile Kid — README operativo

> App Android (involucro Capacitor) che contiene una web app di supervisione genitore per bambini (sotto 8 / 8+).
> Tutti i dati restano in locale sul telefono, salvo il **Social interno** (Supabase) e l'**Hub AI** (FreeLLMAPI su server locale di Giovanni).
> Comando di riferimento: `Comando Mobile Kid.pdf` (Regole 0–8). UI di riferimento: `ui_ref/stitch_animated_ui_app_experience/` (24 schermate).

---

## 0. Premessa di esecuzione (per Giovanni e per il code agent)

L'utente ha chiesto di **ripartire da qui** dopo aver prodotto l'analisi atomica di campi, dipendenze e flussi su tutte le sezioni e asset dell'interfaccia UI, e di **usare questo README per eseguire codice da comando** perché l'interfaccia UI contiene molte funzioni aggiuntive non previste nel comando PDF.

Il README è therefore **il piano di esecuzione**: ogni sezione contiene i comandi bash che il code agent esegue in modo atomico. I comandi bloccati dalla Regola 0 (asset mancanti) sono marcati `BLOCKED — ask Giovanni`.

Regole fisse rispettate:
- **Regola 0** — inventario asset prima del codice; asset mancanti dichiarati e chiesti uno alla volta.
- **Regola 1** — si parte da zero, niente riutilizzo non dichiarato.
- **Regola 2** — niente dati finti; ogni demo è dichiarato e isolato.
- **Regola 3** — mappa campi/silos/flussi costruita prima del codice (sezioni 2–5 sotto).
- **Regola 4** — un modulo alla volta, via libera di Giovanni tra uno e il successivo.
- **Regola 5** — assemblaggio finale + controprova tramite hub FreeLLMAPI.
- **Regola 6** — ogni modulo consegna: `index.html`, `assets/` con markdown per asset, `README_modulo.md`.
- **Regola 7** — key folder cifrato per modulo, chiavi fuori dal codice visibile.
- **Regola 8** — anagrafica unica deployment dalla scheda master di Giovanni.

---

## 1. Inventario asset (Regola 0) — stato e richieste a Giovanni

### 1.1 Asset in possesso (utilizzabili subito)

| Asset | Percorso | Stato |
|---|---|---|
| Comando PDF | `/home/z/my-project/upload/Comando Mobile Kid.pdf` | OK |
| Stitch UI 24 schermate | `/home/z/my-project/ui_ref/stitch_animated_ui_app_experience/` | OK |
| Design system | `ui_ref/.../mobile_kid_design_system.md` | OK |
| Logo 3D HTML | `ui_ref/.../logo_3d_cartoonesco_mobile_kid_056ef3.html` | OK |
| Logo animato | `ui_ref/.../mobile_kid_logo_animato/code.html` | OK |
| Immagini/loghi | `image_7be790.png`, `giovanni_burdi_webmaster_developer_a8ab94.png`, `roi_architect_banner_884488.png`, `gemini_generated_image_*.jpg`, `09_12_2026_*_rec_*.png`, `image_48a6a6.png` | OK (verificare licenza) |

### 1.2 Asset mancanti — BLOCKED — chiedere a Giovanni uno alla volta

#### Asset già parzialmente ricevuti

| ID | Asset | Stato |
|---|---|---|
| A02 | FreeLLMAPI endpoint + provider keys | **PARZIALE** — endpoint `http://127.0.0.1:31416/v1/chat/completions` (modelli `auto`, `auto:fast`) + provider keys Google/Groq salvati in `key_folders/M13_hub_ai/keys.json`. **MANCA unified API key** da usare come Bearer token (diversa dalle provider keys). |
| A04 | URL repo GitHub + PAT | **SBLOCCATO** — `https://github.com/webnerdgb74-prog/MOBILE-KID.git`, PAT salvato in `key_folders/M14_pubblicazione/.env` (chmod 600, gitignored). Push iniziale completato: commit `4a00c9f` su `main`, 22 file caricati (struttura + 16 UI ref + design system + README). key_folders correttamente escluso dal repo. |
| A05 | Account Vercel + team ID + progetto | **SBLOCCATO** — team `gb-faef` (ID `team_c5PMDyTAYc4NL7xagn2Vy9ao`), progetto `mobile-kid` (ID `prj_R68tmNJdBBgMj03DjSU7f0969LtI`) già linkato alla repo GitHub `MOBILE-KID`. Auto-deploy attivo: ogni push su `main` triggera deploy production. CLI token salvato in `key_folders/M14_pubblicazione/.env`. URL deploy: https://mobile-hoddqmybr-gb-faef.vercel.app |

#### Asset ancora totalmente mancanti

| ID | Asset | Modulo destinatario | Note |
|---|---|---|---|
| A01 | Credenziali Supabase (URL, anon key, service role key, JWT secret) | M09 Social | RLS da configurare per minori, consenso genitore, GDPR |
| A02 | Endpoint + chiavi FreeLLMAPI (server locale Giovanni) | M13 Hub AI | **PARZIALMENTE SBLOCCATO**: endpoint + provider keys ricevuti; MANCA unified API key. Vedi `mobile-kid/src/modules/M13_hub_ai/README_modulo.md` |
| A03 | Scheda master connessioni di Giovanni | Tutti | Anagrafica unica deployment (Regola 8) |
| A04 | Nome repository GitHub + account + token PAT + webhook | M14 Pubblicazione | **SBLOCCATO**: URL + PAT forniti, push iniziale completato (commit `4a00c9f` su `main`) |
| A05 | Account Vercel + team ID + progetto | M14 Pubblicazione | **SBLOCCATO**: team `gb-faef`, progetto `mobile-kid` linkato a GitHub. Auto-deploy attivo su push main |
| A06 | Link canali gratuiti verificati (YouTube Kids, RaiPlay Yoyo, Khan Academy Kids, Disney+, Netflix Kids profilo bimbi) | M03 Canali | Verificare embeddability in cornice TV |
| A07 | Link siti lista bianca (Wikipedia ragazzi, National Geographic Kids, Rai Yoyo, Khan Academy, Scratch) | M03 Browser | Verificare anti-framing X-Frame-Options |
| A08 | Fonti libri/manga gratuiti con licenza verificata | M12 Biblioteca | Sotto 8: illustrati; 8+: manga |
| A09 | Logo + mascotte ufficiali in SVG/PNG trasparente | M00 Branding | Gli HTML nello stitch sono bozze |
| A10 | Modello TensorFlow Lite / MobileNet per Lens locale | M08 Scopri il mondo | Deve girare offline sul telefono |
| A11 | Libreria grafica lavagna (emoticon, cornici, geometrie, temi: animali, natura, spazio, mezzi, sport, cibo, fiabe, scuola, forme) | M06 Lavagna | Asset SVG/PNG, licenza libera |
| A12 | Asset audio per player stereo (ritmo finto speaker) | M10 Musica | Dichiarato come ritmo simulato |
| A13 | Chiave API Android (Maps, Camera, Storage) per involucro Capacitor | M01 Involucro | Per build APK |
| A14 | Certificato di firma APK keystore | M01 Involucro | Per pubblicazione Play Store opzionale |
| A15 | Credenziali social supervisionati (YouTube supervisionato, Instagram Teen, TikTok Teen) | M09 Social ufficiali | Verificare età minima per piattaforma |

---

## 2. Mappa dei silos dati (Regola 3 — campi e dipendenze)

Estensione della tabella del comando PDF con campi atomici e chiave primaria.

### S1 — Configurazione genitore
- **PK**: `config_id` (singleton, 1 riga per telefono)
- **Campi**: `pin_hash` (bcrypt, MAI in chiaro), `pin_salt`, `recovery_hint`, `age_band` (`under8` | `plus8`), `time_limit_minutes`, `time_used_today`, `time_reset_at`, `enabled_sections` (JSON: `canali`, `siti`, `giochi`, `quaderno`, `disegno`, `gif`, `lens`, `social`, `musica`, `telefono`, `biblioteca`, `diario`, `mascotte`, `boutique`), `enabled_channels` (array), `enabled_sites` (array), `enabled_installed_games` (array di package name), `enabled_books` (array), `enabled_external_socials` (array), `lockdown_enabled` (bool), `created_at`, `updated_at`
- **Chi scrive**: Pannello genitore (M02)
- **Chi legge**: tutti i moduli; il dock e il burger filtrano su `enabled_sections`

### S2 — Profilo bambino (multi-profilo, gap 17.15)
- **PK**: `child_id`; **FK**: `config_id`
- **Campi**: `name`, `age_band` (`under8` | `plus8`), `mascotte_config` (JSON: `body_color`, `bandana_color`, `glasses`, `accessory`), `avatar_url`, `passions` (array), `total_score` (somma punteggi giochi), `badges_earned` (array: `painter`, `puzzle`, `sudoku`, `explorer`, `gif`, `social`), `boutique_unlocked` (bool a 800 punti), `created_at`, `updated_at`
- **Chi scrive**: Pannello genitore, giochi (punteggio), boutique (badge)
- **Chi legge**: dock, burger, giochi, quaderno, diary, boutique, lens

### S3 — Catalogo approvato
- **PK**: `item_id`; **FK**: `config_id`
- **Campi**: `type` (`channel` | `site` | `installed_game` | `book` | `manga_source` | `external_social`), `name`, `url_or_package`, `embeddable` (bool), `icon_url`, `min_age_band`, `category` (`cartoni` | `impara` | `musica` | `create` | `explore` | `games` | `rewards`), `enabled` (bool), `sort_order`
- **Chi scrive**: Pannello genitore
- **Chi legge**: dock, burger, biblioteca, browser, canali TV

### S4 — Rubrica interna
- **PK**: `contact_id`; **FK**: `child_id`
- **Campi**: `name`, `phone_e164`, `avatar_color` (`Blu` | `Verde` | `Arancio` | `Viola`), `relation` (`Mamma` | `Papà` | `Zio` | `Nonna` | `Amico`), `visibility` (`visible` | `hidden`), `permissions` (JSON: `can_call`, `can_video`, `can_chat`, `can_share_gif`), `time_window` (`always` | `07:00-21:00` | custom), `consent_signed_at`, `consent_pdf_hash`, `created_at`
- **Chi scrive**: Pannello genitore, schermata "Aggiungi contatto"
- **Chi legge**: Telefono (M11), Social (M09)

### S5 — Quaderno
- **PK**: `entry_id`; **FK**: `child_id`
- **Campi**: `type` (`photo` | `gif` | `drawing` | `lens_card` | `diary_page`), `blob_path` (IndexedDB key), `thumbnail_data_url`, `title`, `tags` (array), `lens_data` (JSON, solo per `lens_card`: `object_name`, `category`, `facts`), `drawing_history` (JSON array di versioni, solo per `drawing`), `created_at`, `updated_at`
- **Chi scrive**: Fotocamera, editor GIF, lavagna, Lens, diario
- **Chi legge**: Quaderno, social (allegati), boutique (preview)

### S6 — Social interno (Supabase, online)
- **PK**: `message_id` (UUID Supabase); **FK**: `child_id`, `contact_id`
- **Campi**: `sender_child_id`, `recipient_contact_id`, `body_text`, `attachment_entry_id` (FK a S5, opzionale), `moderation_status` (`pending` | `approved` | `rejected`), `read_at`, `created_at`
- **RLS**: il bambino vede solo i messaggi in cui è mittente o destinatario approvato; il genitore vede tutto sul proprio telefono
- **Chi scrive**: Social chat
- **Chi legge**: Social chat, pannello genitore (moderazione)

### S7 — Musica
- **PK**: `track_id`; **FK**: `child_id`
- **Campi**: `spotify_url`, `title`, `artist`, `collection_id` (FK a `collections`), `is_favorite` (bool), `speaker_animation_seed` (intero per ritmo finto, dichiarato simulato), `added_at`
- **Collections**: `collection_id`, `name`, `cover_color`
- **Chi scrive**: Player
- **Chi legge**: Player stereo

### S8 — Sessione e tempo
- **PK**: `session_id`; **FK**: `child_id`, `config_id`
- **Campi**: `started_at`, `last_heartbeat_at`, `minutes_used`, `is_locked` (bool), `lock_reason` (`time_expired` | `manual` | `app_backgrounded_too_long`), `timezone`, `dst_offset_minutes` (per gestire cambio ora), `survived_app_close` (bool)
- **Chi scrive**: Timer (heartbeat ogni 30s)
- **Chi legge**: Modulo blocco, pannello genitore

### S9 — Hub AI (config, non dati utente)
- **PK**: `hub_config_id` (singleton)
- **Campi**: `endpoint_url`, `api_key_ref` (puntatore al key folder, mai valore in chiaro), `model_default`, `timeout_ms`, `fallback_local_model` (TensorFlow Lite)
- **Chi scrive**: Giovanni (tabella master)
- **Chi legge**: tutte le funzioni intelligenti (Lens arricchimento scheda, social moderation, storytelling Leo/Anna)

### S10 — BADGE / GAMIFICATION (NUOVO, non nel comando PDF, emerso dallo stitch)
- **PK**: `badge_id`
- **Campi**: `code` (`painter` | `puzzle` | `sudoku` | `explorer` | `gif` | `social` | `story_master`), `label_it`, `icon_url`, `threshold_score`, `boutique_unlock_at` (800)
- **Chi scrive**: seeding iniziale
- **Chi legge**: centro_attivit (bacheca trofei), boutique, profilo bambino

### S11 — DIARIO (NUOVO, non nel comando PDF, emerso dallo stitch)
- **PK**: `diary_page_id`; **FK**: `child_id`, `entry_id` (S5)
- **Campi**: `day` (YYYY-MM-DD), `mood` (`happy` | `calm` | `excited` | `tired`), `activities_done` (array di section codes), `attachments` (array di `entry_id`), `note_text`
- **Chi scrive**: Diario UI
- **Chi legge**: Diario UI, profilo genitore (sommario settimanale)

### S12 — CONSENSO GDPR (NUOVO, non nel comando PDF, emerso dallo stitch)
- **PK**: `consent_id`; **FK**: `child_id`
- **Campi**: `consent_type` (`data_processing` | `camera` | `mic` | `social_internal` | `external_social_yt` | `external_social_ig` | `external_social_tt` | `backup_export`), `granted` (bool), `granted_by` (`parent` | `child_witnessed`), `policy_version`, `granted_at`, `withdrawable` (bool), `withdrawn_at`
- **Chi scrive**: Privacy & Consenso UI
- **Chi legge**: tutti i moduli che toccano il dato protetto (gate di accesso)

---

## 3. Analisi atomica delle sezioni UI (24 schermate stitch + gap)

### 3.1 Schermate presenti nello stitch (24)

| # | Schermata (folder stitch) | Modulo comando | Silos toccati | Flussi in entrata | Flussi in uscita | Stato |
|---|---|---|---|---|---|---|
| U01 | `mobile_kid_home_launcher` | M04 dock/burger/giochi | S1, S2, S3 | S1→enabled_sections, S3→channels/sites | tap→apre U03/U07/U10/U11/etc., drawer→U09 | OK |
| U02 | `mobile_kid_logo_animato` | M00 branding | — | boot | splash→U01 | OK |
| U03 | `mobile_kid_canali_tv` | M03 canali | S3 | S3.channels filter by enabled+age_band | tap channel→pop-up TV (BLOCKED embed check) | OK |
| U04 | `mobile_kid_centro_attivit` | M04 dock+burger+giochi + **bacheca trofei** | S2, S3, S10 | S2.badges, S3.categories | tap badge→U14, tap gioco→U-GIOCHI (mancante) | OK + gap |
| U05 | `mobile_kid_configura_profilo_bambino` | M02 pannello genitore | S2 | genitore input | save→S2, abilita→S1.enabled_sections | OK |
| U06 | `mobile_kid_impostazioni_profilo` | M02 pannello genitore + **personalizza mascotte link** | S1, S2, S4 | S1, S2.mascotte, S4.rubrica | tap mascotte→U08, tap contatti→U09/U10 | OK |
| U07 | `mobile_kid_personalizza_mascotte` | **NUOVO M15 mascotte** | S2 | S2.mascotte_config | save→S2, reflects in U01 dock | OK (aggiuntiva) |
| U08 | `mobile_kid_diario_attivit` | **NUOVO M16 diario** | S5, S11 | S5.entries by day, S11 | tap foto→S5 detail | OK (aggiuntiva) |
| U09 | `mobile_kid_rubrica_contatti` | M11 telefono/rubrica | S4 | S4.contacts where visibility=visible | tap→U10, add→U11 | OK |
| U10 | `mobile_kid_i_miei_contatti` | M11 telefono | S4 | S4.contacts | tap "Chiama Mamma"→Android dialer (BLOCKED intent) | OK |
| U11 | `mobile_kid_aggiungi_contatto` | M11 telefono (CRUD) | S4 | form input | save→S4, redirect→U09 | OK (aggiuntiva) |
| U12 | `mobile_kid_permessi_contatto` | **NUOVO M17 permessi granulari** | S4, S12 | S4.permissions, S12.consent | save→S4+S12 | OK (aggiuntiva) |
| U13 | `mobile_kid_privacy_consenso` | **NUOVO M18 GDPR consent** | S12 | S12.consent list | grant/revoke→S12 | OK (aggiuntiva) |
| U14 | `mobile_kid_traguardo_800_punti_boutique` | **NUOVO M19 boutique gamification** | S2, S10 | S2.total_score≥800 | redeem skin→S2.mascotte, widget GIF→U-GIF | OK (aggiuntiva) |
| U15 | `mobile_kid_leo_incontra_anna` | **NUOVO M20 storytelling social onboarding** | S6, S9 | S6 first_message, S9 (AI story) | reply→S6 | OK (aggiuntiva) |
| U16 | `mobile_kid_sviluppatore_contatti` | **NUOVO M00 about/info** | — | — | link esterni a Giovanni portfolio | OK (aggiuntiva) |
| — | `logo_3d_cartoonesco_mobile_kid_056ef3.html` | M00 branding | — | boot | — | OK asset |
| — | `mobile_kid_design_system.md` | M00 design system | — | — | — | OK reference |

Totale **16 schermate funzionali** + 1 logo HTML + 1 design system + 6 immagini.

### 3.2 Schermate previste nel comando PDF ma ASSENTI dallo stitch (gap da colmare)

| # | Schermata | Modulo comando | Priorità |
|---|---|---|---|
| G01 | Editor di disegno / lavagna con tavolozza, pennelli, cornici, geometrie, libreria temi | M06 | alta |
| G02 | Fotocamera (capture) | M07 | alta |
| G03 | Micro editor GIF (da foto → GIF) | M07 | alta |
| G04 | Scopri il mondo / Lens (camera + inferenza locale + scheda) | M08 | alta |
| G05 | Social chat interna (bacheca + thread + allegati) | M09 | alta (BLOCKED Supabase) |
| G06 | Musica player stereo animato | M10 | media |
| G07 | Biblioteca (sfoglio, lettore, segnalibro, preferiti) | M12 | media (BLOCKED link fonti) |
| G08 | Browser interno con filtro domini lista bianca | M03b | alta |
| G09 | Blocco / sblocco PIN genitore + recupero | M01+M02 | alta |
| G10 | Timer scadenza tempo (overlay blocco) | M01 | alta |
| G11 | Pannello genitore completo (limiti tempo, canali, siti, giochi installati, rubrica, social consentiti, backup) | M02 | alta |
| G12 | Backup / esportazione quaderno (gap 17.11) | M02b | alta |
| G13 | Multi-profilo figli (selettore + switch) — gap 17.15 | M02c | media |
| G14 | Giochi formativi: sudoku, parole crociate, puzzle | M04b | alta |

---

## 4. Mappa dei flussi atomici (estesa)

Oltre ai 10 flussi del comando PDF, aggiungo i flussi delle funzioni UI aggiuntive:

1. **S1 → tutti i moduli**: `enabled_sections` decide cosa compare in dock (U01) e burger (U04 drawer).
2. **S3 → U01, U03, U04, G07, G08**: solo canali/siti/giochi/libri approvati.
3. **S8 → G09/G10**: allo scadere di `time_limit_minutes` scatta overlay di blocco, richiesta PIN da S1.
4. **U02 (Fotocamera) → S5 → G03 (GIF) → S5 → U15 chat (S6)**: GIF come allegati.
5. **U02 → G04 (Lens) → scheda in S5 (lens_data)**.
6. **G01 (Lavagna) → S5 con `drawing_history`**.
7. **G14 (Giochi) → punteggio in S2.total_score**.
8. **S4 → U10 → Android dialer intent** (`tel:` URL): la web app non chiama, apre il tastierino.
9. **S7 → G06 (player)**: ritmo speaker simulato, dichiarato.
10. **S9 → ogni funzione intelligente** (Lens enrichment, social moderation, storytelling U15).
11. **NUOVO — S2.total_score → S10.badges → U04 bacheca + U14 boutique (sblocco a 800)**.
12. **NUOVO — S5 + S11 → U08 diario**: pagina giornaliera con mood e attività.
13. **NUOVO — S12 → gate su tutti i moduli sensibili**: prima di scrivere su S5/S6/S7 il modulo verifica il consenso corrispondente in S12; se revocato, blocca.
14. **NUOVO — U11 → S4 + S12**: aggiunta contatto richiede consenso genitore (`can_call`, `can_chat`) prima del salvataggio.
15. **NUOVO — U15 storytelling → S6 + S9**: primo messaggio "Leo incontra Anna" generato da AI hub come onboarding social.
16. **NUOVO — Backup G12 → S5 export JSON + ZIP blob**: il genitore scarica il file, nessun cloud.

---

## 5. Verifica incrociata — gap e problemi (estesa)

Oltre ai 15 problemi del comando PDF:

| # | Problema | Modulo | Stato |
|---|---|---|---|
| 16 | Mascotte personalizzata (U07) non menzionata nel comando: serve decidere se è un extra approvato o da rimuovere. | M15 | **DA APPROVARE Giovanni** |
| 17 | Diario attività (U08) non menzionato: serve decidere chi lo vede (bambino vs genitore) e se i dati vanno in S5 o in un silo separato (propongo S11). | M16 | **DA APPROVARE Giovanni** |
| 18 | Consenso GDPR (U13) non menzionato ma obbligatorio per minori: serve versione informativa + log revoca. | M18 | **OBBLIGATORIO** |
| 19 | Boutique 800 punti (U14): soglia da confermare; skin sbloccate sono solo cosmetiche o cambiano funzioni? | M19 | **DA APPROVARE Giovanni** |
| 20 | Storytelling Leo/Anna (U15): il primo messaggio è generato da AI — serve review contenuto prima del deployment. | M20 | **DA APPROVARE Giovanni** |
| 21 | Permessi granulari contatto (U12): `time_window` richiede validazione lato Android, non solo web. | M17 | **DA APPROVARE Giovanni** |
| 22 | Schermata sviluppatore (U16): ha senso solo se l'app è pubblicata; in sviluppo è opzionale. | M00 | **OPZIONALE** |
| 23 | Multi-profilo (gap 17.15 comando + G13): l'attuale UI ha solo "Leo" — serve selettore profilo in home launcher. | M02c | **DA APPROVARE Giovanni** |
| 24 | Embedding canali TV (gap 17.4): nessuna schermata di fallback quando il canale rifiuta iframe. | M03 | **DA AGGIUNGERE fallback** |
| 25 | Browser interno (gap 17.5): non esiste ancora schermata G08, serve prima di dichiarare M03 completato. | M03b | **DA SVILUPPARE** |

---

## 6. Moduli da sviluppare (14 del comando + 6 aggiuntivi UI = 20)

Convenzione: `M` + numero. Ogni modulo ha `index.html`, `assets/`, `README_modulo.md`, key folder cifrato.

### Moduli comando PDF (14)

| ID | Modulo | Schermate UI collegate | Asset bloccanti |
|---|---|---|---|
| M00 | Branding + logo + design system + about | U02, U16, logo HTML, design system | A09 |
| M01 | Involucro Android Capacitor + blocco schermo + PIN + timer | G09, G10 | A13, A14 |
| M02 | Pannello genitore completo | U05, U06, G11, G12, G13 | A03 |
| M03 | Canali + siti + browser interno | U03, G08 | A06, A07 |
| M04 | Dock, burger, giochi formativi | U01, U04 (partial), G14 | — |
| M05 | Quaderno | (estende U08) | — |
| M06 | Lavagna + libreria grafica | G01 | A11 |
| M07 | Fotocamera + GIF | G02, G03 | A13 (camera perm) |
| M08 | Scopri il mondo / Lens | G04 | A10 |
| M09 | Social interno + ufficiali | G05, U15 | A01, A15 |
| M10 | Musica player stereo | G06 | A12 |
| M11 | Telefono + rubrica | U09, U10, U11, U12 | A13 (dialer) |
| M12 | Biblioteca | G07 | A08 |
| M13 | Hub FreeLLMAPI | (cross-modulo) | A02 |
| M14 | Pubblicazione Vercel + GitHub | — | A04, A05 |

### Moduli aggiuntivi emersi dallo stitch (6)

| ID | Modulo | Schermate UI | Note |
|---|---|---|---|
| M15 | Personalizza mascotte | U07 | Extra — approvazione richiesta |
| M16 | Diario attività | U08 | Extra — approvazione richiesta |
| M17 | Permessi granulari contatto | U12 | Extra — approvazione richiesta |
| M18 | Consenso GDPR | U13 | Obbligatorio |
| M19 | Boutique gamification | U14 | Extra — soglia da confermare |
| M20 | Storytelling social onboarding | U15 | Extra — contenuto AI da review |

---

## 7. Stack tecnologico (proposto, da confermare Giovanni)

- **Web app**: HTML5 + TailwindCSS (config caricata da `mobile_kid_design_system.md`) + JavaScript vanilla (no framework per compatibilità Capacitor e peso APK). Font: Fredoka + Nunito + Source Code Pro (Google Fonts).
- **Involucro Android**: Capacitor 6.x.
- **Storage locale**: IndexedDB (per blob foto/disegni/GIF) + localStorage (per config/profile/silos leggeri). Backup tramite export JSON+ZIP.
- **Social**: Supabase JS SDK con RLS.
- **Hub AI**: fetch verso endpoint FreeLLMAPI, fallback TensorFlow Lite per Lens offline.
- **Guardian**: ogni modulo ha marker `// PATCH-START <module>` e `// PATCH-END <module>` su sezioni critiche.

---

## 8. Comandi da eseguire (esecuzione atomica README-driven)

I comandi seguenti inizializzano la struttura del progetto. Sono **tutti non bloccanti** (non richiedono asset esterni). I comandi bloccati sono elencati nella sezione 8.4.

### 8.1 Inizializzazione struttura progetto

```bash
mkdir -p /home/z/my-project/mobile-kid/{src/{modules,core,assets,styles,scripts},dist,key_folders}
mkdir -p /home/z/my-project/mobile-kid/src/modules/{M00_branding,M01_involucro,M02_pannello_genitore,M03_canali_siti,M04_dock_burger_giochi,M05_quaderno,M06_lavagna,M07_fotocamera_gif,M08_lens,M09_social,M10_musica,M11_telefono,M12_biblioteca,M13_hub_ai,M14_pubblicazione,M15_mascotte,M16_diario,M17_permessi_contatto,M18_consenso_gdpr,M19_boutique,M20_storytelling}
mkdir -p /home/z/my-project/mobile-kid/src/assets/{loghi,mascotte,libreria_grafica,icone_giochi,font}
mkdir -p /home/z/my-project/mobile-kid/src/styles
mkdir -p /home/z/my-project/mobile-kid/src/scripts/{silos,guardian,router}
mkdir -p /home/z/my-project/mobile-kid/dist
mkdir -p /home/z/my-project/mobile-kid/key_folders
```

### 8.2 Copia asset di riferimento (dallo stitch)

```bash
cp /home/z/my-project/ui_ref/stitch_animated_ui_app_experience/mobile_kid_design_system.md /home/z/my-project/mobile-kid/src/styles/
cp /home/z/my-project/ui_ref/stitch_animated_ui_app_experience/logo_3d_cartoonesco_mobile_kid_056ef3.html /home/z/my-project/mobile-kid/src/assets/loghi/
cp /home/z/my-project/ui_ref/stitch_animated_ui_app_experience/mobile_kid_logo_animato/code.html /home/z/my-project/mobile-kid/src/assets/loghi/logo_animato.html
cp -r /home/z/my-project/ui_ref/stitch_animated_ui_app_experience/image_7be790.png/screen.png /home/z/my-project/mobile-kid/src/assets/loghi/mascotte_base.png
```

### 8.3 Copia HTML delle 16 schermate funzionali come starting point dei rispettivi moduli

```bash
declare -A MAP=(
  [mobile_kid_home_launcher]=M04_dock_burger_giochi
  [mobile_kid_logo_animato]=M00_branding
  [mobile_kid_canali_tv]=M03_canali_siti
  [mobile_kid_centro_attivit]=M04_dock_burger_giochi
  [mobile_kid_configura_profilo_bambino]=M02_pannello_genitore
  [mobile_kid_impostazioni_profilo]=M02_pannello_genitore
  [mobile_kid_personalizza_mascotte]=M15_mascotte
  [mobile_kid_diario_attivit]=M16_diario
  [mobile_kid_rubrica_contatti]=M11_telefono
  [mobile_kid_i_miei_contatti]=M11_telefono
  [mobile_kid_aggiungi_contatto]=M11_telefono
  [mobile_kid_permessi_contatto]=M17_permessi_contatto
  [mobile_kid_privacy_consenso]=M18_consenso_gdpr
  [mobile_kid_traguardo_800_punti_boutique]=M19_boutique
  [mobile_kid_leo_incontra_anna]=M20_storytelling
  [mobile_kid_sviluppatore_contatti]=M00_branding
)
for src in "${!MAP[@]}"; do
  dest="${MAP[$src]}"
  cp "/home/z/my-project/ui_ref/stitch_animated_ui_app_experience/$src/code.html" \
     "/home/z/my-project/mobile-kid/src/modules/$dest/${src}_reference.html"
done
```

### 8.4 Comandi BLOCCATI (Regola 0 — da sbloccare da Giovanni)

```bash
# BLOCKED A01 - Supabase
# echo "SUPABASE_URL=..." > key_folders/M09_social.env  (criptato)
# BLOCKED A02 - FreeLLMAPI
# echo "HUB_ENDPOINT=..." > key_folders/M13_hub_ai.env
# BLOCKED A04+A05 - GitHub+Vercel
# git init && git remote add origin <Giovanni fornirà URL>
# vercel link --yes
```

### 8.5 Esecuzione moduli (uno alla volta, Regola 4)

L'ordine è imposto dalle dipendenze:

1. **M00 Branding** → nessuna dipendenza, parte subito.
2. **M02 Pannello genitore** → dipende da S1+S2 (localStorage), parte subito dopo M00.
3. **M01 Involucro + blocco PIN + timer** → dipende da M02 (PIN hash in S1) e da A13 (Android).
4. **M04 Dock/burger/giochi** → dipende da M02 (enabled_sections) e da S3 (catalogo).
5. **M03 Canali/siti/browser** → dipende da S3 e da A06/A07 (link).
6. **M11 Telefono/rubrica** → dipende da S4 e da A13 (dialer intent).
7. **M05 Quaderno + M06 Lavagna** → dipendono da S5 e da A11 (libreria grafica).
8. **M07 Fotocamera/GIF + M08 Lens** → dipendono da S5 e da A10 (TensorFlow Lite).
9. **M16 Diario + M15 Mascotte + M18 GDPR + M17 Permessi + M19 Boutique + M20 Storytelling** → moduli aggiuntivi UI, dopo che i precedenti sono assemblati.
10. **M09 Social + M10 Musica + M12 Biblioteca** → bloccati rispettivamente da A01/A15, A12, A08.
11. **M13 Hub AI** → bloccato da A02.
12. **M14 Pubblicazione** → bloccato da A04/A05.

Tra un modulo e il successivo: Giovanni dà il via.

---

## 9. Convenzioni guardian (Regole operative comuni)

Ogni file di modulo contiene marker:

```html
<!-- PATCH-START M04_dock:filtraggio_enabled_sections -->
...codice critico...
<!-- PATCH-END M04_dock:filtraggio_enabled_sections -->
```

Regole:
- 10 righe prima e 10 dopo ogni innesto vanno pulite da orfani (stringhe non chiuse, listener dangling).
- Tabelle esterne di seeding demo marcate `-- DEMO-SEED` da eliminare dopo il test.
- Bug registrati in `src/scripts/guardian/bug_log.json` con pulsante AI che prepara il fix.
- Test finale prima di ogni consegna patch.

---

## 10. Stato attuale e prossima azione

**Stato**: analisi completata (sezioni 1–7), struttura progetto da inizializzare (sezione 8.1–8.5 sbloccati).

**Prossima azione consigliata**:
1. Eseguire i comandi 8.1, 8.2, 8.3 (subito).
2. Chiedere a Giovanni, in quest'ordine: A03 (scheda master), A09 (loghi SVG), A13 (chiavi Android), poi A01/A02 per i moduli online.
3. Avviare **M00 Branding** come primo modulo con via libera di Giovanni.

---

## 11. Documenti allegati a questo README

- `Comando Mobile Kid.pdf` (specifica originale)
- `ui_ref/stitch_animated_ui_app_experience/` (24 schermate UI + design system)
- Questo README è in `/home/z/my-project/download/README.md` (copia eseguibile).
- Struttura progetto in `/home/z/my-project/mobile-kid/` (dopo esecuzione comandi 8.1–8.3).

---

_End of analysis — via libera richiesta per M00._
