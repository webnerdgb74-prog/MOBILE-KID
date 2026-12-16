# M14 — Pubblicazione su Vercel + GitHub

## Stato
- **A04 URL repo GitHub**: SBLOCCATO
- **A04 PAT GitHub**: MANCANTE — necessario per push dal code agent
- **A05 Vercel account/team**: MANCANTE — nessun team collegato al plugin Vercel MCP

## Repository GitHub
- **URL**: `https://github.com/webnerdgb74-prog/MOBILE-KID.git`
- **Owner**: `webnerdgb74-prog`
- **Nome**: `MOBILE-KID`
- **Stato**: repo vuota creata da Giovanni, pronta per il primo push
- **Default branch**: `main` (impostato localmente)
- **Remote locale**: configurato come `origin`

## Stato git locale
- **Commit iniziale**: `db1cf3d` "Initial project structure: 20 modules scaffolded..."
- **Branch**: `main`
- **File committati**: struttura progetto + 16 UI reference + design system + README
- **File esclusi** (via `.gitignore`): `key_folders/`, `dist/`, `node_modules/`, `.vercel/`
- **Push**: BLOCCATO — serve PAT GitHub

## Vercel
- Plugin Vercel MCP connesso ma nessun team disponibile per l'utente.
- **Opzioni per sbloccare A05**:
  1. L'utente collega il proprio team Vercel al plugin Vercel MCP dalla pagina Plugins
  2. Oppure Giovanni fornisce il token CLI Vercel (`VERCEL_TOKEN`) da salvare in `key_folders/M14_pubblicazione/.env`
  3. Oppure Giovanni fa il deploy manualmente dal proprio terminale con `vercel --prod` dopo che il codice è pushato su GitHub

## Comandi da eseguire quando A04 + A05 saranno sbloccati

### Push iniziale (richiede PAT)
```bash
# Salvare il PAT in key_folders/M14_pubblicazione/.env come GITHUB_TOKEN=ghp_xxx
# Poi configurare il remote con il token embedded:
cd /home/z/my-project/mobile-kid
git remote set-url origin https://webnerdgb74-prog:${GITHUB_TOKEN}@github.com/webnerdgb74-prog/MOBILE-KID.git
git push -u origin main
```

### Deploy su Vercel (richiede team o token)
```bash
# Opzione A: tramite plugin (se team viene collegato)
# Opzione B: CLI con token
npm i -g vercel
cd /home/z/my-project/mobile-kid
VERCEL_TOKEN=$(grep VERCEL_TOKEN key_folders/M14_pubblicazione/.env | cut -d= -f2)
vercel --token $VERCEL_TOKEN --yes --prod
```

### Webhook (opzionale, da configurare lato GitHub)
- Webhook URL: da creare su Vercel dopo il primo deploy
- Eventi: `push` su `main` → trigger redeploy automatico

## Guardian (Regola 0)
- Il PAT GitHub **non** va mai hardcoded nel codice o nei comandi echo
- Il remote URL con token embedded non va mai stampato in log (usare `git remote -v` mostrerà il token — invece usare `git remote get-url origin | sed 's/:[^@]*@/:***@/'`)
- Il `.env` di M14 va in `key_folders/M14_pubblicazione/.env` con permessi 600, gitignored

## Asset M14 da chiedere a Giovanni
1. **GitHub Personal Access Token (PAT)** con scope `repo` (e `workflow` se si usano GitHub Actions)
2. **Vercel** — una tra:
   - Collega il team Vercel al plugin (opzione preferita)
   - Fornisci `VERCEL_TOKEN` per CLI
   - Oppure fai deploy manuale dal tuo terminale
3. **Vercel project name** — confermare il nome progetto Vercel (es. `mobile-kid`)
4. **Framework preset** — per ora nessun framework (HTML statico + JS vanilla + Tailwind via CDN). Quando si introducono build step (Capacitor, Tailwind compile), confermare preset.
5. **Custom domain** — confermare se servirà un dominio personalizzato o si usa il subdomain Vercel

## Dipendenze
- **M00 Branding**: il README del repo usa il logo design system
- **Tutti i moduli M01-M13**: devono essere sviluppati prima del push finale che corrisponde alla "controprova finale" della Regola 5
- **Push intermedi** sono permessi durante lo sviluppo, ma il deploy Vercel production avviene solo alla fine (Regola 5)
