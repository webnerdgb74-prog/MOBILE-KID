# M13 — Hub AI (FreeLLMAPI)

## Stato
- **A02 endpoint**: SBLOCCATO — endpoint e modalità operative ricevuti e salvati.
- **A02 unified API key**: MANCANTE — richiesta a Giovanni.
- **Provider keys (Google/Groq)**: ricevute e custodite nel key folder, sono chiavi di backend dell'hub, non usate direttamente dall'app.

## Asset nel key folder
Percorso: `/home/z/my-project/mobile-kid/key_folders/M13_hub_ai/`

| File | Contenuto | Permessi | In git |
|---|---|---|---|
| `keys.json` | Provider keys Google + Groq (2) | 600 | NO (gitignored) |
| `endpoint.json` | Endpoint base, path, schema auth, modelli, esempio richiesta | 644 | NO (gitignored) |
| `.env.example` | Template variabili ambiente (senza valori reali) | 644 | SÌ (template) |
| `.env` | DA CREARE con unified API key | 600 | NO (gitignored) |

## Endpoint operativo
- **Base URL**: `http://127.0.0.1:31416`
- **Path**: `/v1/chat/completions`
- **Auth**: `Bearer $FREE_LLM_API_UNIFIED_KEY`
- **Formato**: OpenAI-compatible
- **Modelli**: `auto` (catena attiva), `auto:fast` (priorità velocità)
- **Rete**: solo localhost / stessa rete Wi-Fi di Giovanni (gap 17.12 comando PDF)

## Flussi che toccano questo modulo
Secondo la mappa flussi del README principale (flusso 10 + flussi aggiuntivi):

1. **M08 Lens** → arricchimento scheda riconoscimento oggetto (categoria + fatti).
2. **M09 Social** → moderazione messaggi (filter spam / contenuti inappropriati).
3. **M20 Storytelling Leo incontra Anna** → generazione primo messaggio onboarding.
4. **M19 Boutique** → suggerimenti ricompensa in base ai punteggi.
5. **M16 Diario** → prompt incoraggiamento personalizzato in base al mood.
6. **M18 Consenso GDPR** → generazione riassunto informativa in linguaggio semplice.

## Silos toccati
- **S9 — Hub AI** (singleton config): `endpoint_url`, `api_key_ref` (puntatore a env var), `model_default`, `timeout_ms`, `fallback_local_model`.
- L'app **non** scrive dati utente in S9; S9 è solo config.

## Schema request standard (per tutti i moduli consumer)

```javascript
// Esempio: modulo M08 Lens arricchimento scheda
async function hubAI_enrichLensCard(objectName, category) {
  const res = await fetch(`${FREE_LLM_API_BASE_URL}/v1/chat/completions`, {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${process.env.FREE_LLM_API_UNIFIED_KEY}`,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      model: process.env.FREE_LLM_API_DEFAULT_MODEL || 'auto',
      messages: [
        { role: 'system', content: 'Sei un assistente educativo per bambini. Rispondi in italiano, semplice, 3 fatti brevi.' },
        { role: 'user', content: `Oggetto riconosciuto: ${objectName} (categoria: ${category}). Dammi 3 fatti curiosi adatti a un bambino.` }
      ],
      temperature: 0.7,
      max_tokens: 200
    }),
    signal: AbortSignal.timeout(process.env.FREE_LLM_API_TIMEOUT_MS || 8000)
  });
  if (!res.ok) throw new Error(`Hub AI error: ${res.status}`);
  const data = await res.json();
  return data.choices?.[0]?.message?.content?.trim() ?? '';
}
```

## Guardian (Regola 0)
- Marker: `// PATCH-START M13_hub:fetch_chat_completion` … `// PATCH-END M13_hub:fetch_chat_completion`
- **Fallback offline**: se l'endpoint non risponde (fuori casa), il modulo consumer deve degradare gracefully:
  - M08 Lens: usa solo categoria del modello locale TensorFlow Lite, fatti vuoti
  - M09 Social: messaggio in stato `pending_moderation` fino al ritorno online
  - M20 Storytelling: messaggio onboarding prefissato statico
- **Timeout**: 8s default, configurabile
- **Retry**: massimo 2 retry con backoff 500ms
- **No exposure**: il Bearer token è letto da `process.env.FREE_LLM_API_UNIFIED_KEY`, MAI hardcoded, MAI in log

## Cosa serve ancora da Giovanni
1. **Unified API key FreeLLMAPI** — la chiave che l'app userà come Bearer token (diversa dalle provider keys Google/Groq). Da scrivere in `key_folders/M13_hub_ai/.env` come `FREE_LLM_API_UNIFIED_KEY=...`
2. **Conferma modelli disponibili**: `auto` e `auto:fast` sono gli unici modi? Servono modelli specifici (es. `gemini-2.0-flash`, `llama-3.1-70b`) per task diversi?
3. **Eventuale TLS / reverse proxy**: l'endpoint è HTTP 127.0.0.1. Per deployment in WebView Capacitor su Android, serve verificare che `http://127.0.0.1:31416` sia raggiungibile dal WebView (potrebbe servire un bridge nativo o un proxy HTTPS).

## Dipendenze con altri moduli
- **M01 Involucro Capacitor**: il WebView Android non reacha facilmente `127.0.0.1` del server host. Verificare strategia:
  - (a) Capacitor server plugin che gira sul telefono stesso (improbabile per FreeLLMAPI che sta sul PC Giovanni)
  - (b) Bridge nativo Capacitor che fa la fetch HTTP lato Android
  - (c) Endpoint esposto su IP LAN di Giovanni (es. `http://192.168.1.X:31416`)
- **M08, M09, M16, M19, M20**: consumer diretti.
