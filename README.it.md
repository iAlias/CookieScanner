# Cookie Scanner

**Un'applicazione web e una CLI per scansionare i cookie di un sito e classificarli ai fini della conformità GDPR.**

[![Piattaforma](https://img.shields.io/badge/piattaforma-Node.js%20%7C%20React%20%7C%20Rust-blue)](#stack-tecnologico)
[![Scanner](https://img.shields.io/badge/scanner-Playwright-2EAD33)](https://playwright.dev/)
[![Docker](https://img.shields.io/badge/docker-ready-2496ED)](Dockerfile)
[![Licenza](https://img.shields.io/badge/licenza-MIT-green)](LICENSE)

[![Offrimi un caffè](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/ialias)

🇬🇧 [Read in English](README.md)

Cookie Scanner esplora un sito web con un browser headless reale, raccoglie ogni cookie
impostato — di prima e di terza parte — e classifica ciascuno confrontandolo con una libreria di
tracker noti (Google Analytics, Meta/Facebook Pixel, Microsoft Clarity, Hotjar, Matomo e altri),
così puoi costruire un inventario dei cookie conforme al GDPR senza aprire gli strumenti per
sviluppatori a mano.

Il repository contiene due scanner indipendenti, sviluppati in momenti diversi:

- **L'applicazione web** (Node.js + Express + React), lo strumento attivamente sviluppato, con
  interfaccia grafica, auto-classificazione, modifica inline ed esportazione JSON — vedi
  [Avvio rapido](#avvio-rapido).
- **Una CLI Rust standalone** (`rs-cookie-scanner`), uno scanner da riga di comando leggero che
  legge gli header `Set-Cookie` di una semplice richiesta HTTP — vedi
  [CLI Rust](#cli-rust-rs-cookie-scanner).

---

## Indice

- [Caratteristiche](#caratteristiche)
- [Avvio rapido](#avvio-rapido)
- [Uso](#uso)
- [Endpoint API](#endpoint-api)
- [Formato di esportazione](#formato-di-esportazione)
- [Categorie di cookie](#categorie-di-cookie)
- [CLI Rust (`rs-cookie-scanner`)](#cli-rust-rs-cookie-scanner)
- [Stack tecnologico](#stack-tecnologico)
- [Test](#test)
- [Docker](#docker)
- [Licenza](#licenza)

---

## Caratteristiche

- **Scansione tramite browser** — pilota Playwright (Chromium) per navigare una pagina come un
  visitatore reale, catturando anche i cookie impostati via JavaScript (analytics, pixel
  pubblicitari, script di consenso), non solo quelli nella risposta HTTP iniziale
- **Scansione multipagina** — un URL principale più fino a 10 URL aggiuntivi per scansione
- **Deduplicazione dei cookie** — i cookie vengono deduplicati per nome + dominio su tutte le
  pagine scansionate
- **Rilevamento prima/terza parte** — ogni cookie viene automaticamente marcato come di prima o
  di terza parte rispetto al dominio scansionato
- **Auto-classificazione** — i tracker noti vengono riconosciuti per pattern del nome e
  precompilati con categoria, provider e descrizione in linguaggio semplice
- **Modifica manuale** — categoria, provider e descrizione sono modificabili inline per ogni
  cookie prima dell'esportazione
- **Esportazione JSON** — scarica l'intero catalogo dei cookie, con le modifiche apportate, come
  singolo file JSON
- **UI responsive** — utilizzabile da desktop, tablet e mobile

## Avvio rapido

### Prerequisiti

- Node.js 18+
- npm

### Installazione

```bash
# Installa le dipendenze del server
npm install

# Installa il binario del browser Playwright
npx playwright install chromium

# Installa le dipendenze del client
cd client && npm install && cd ..
```

### Sviluppo

```bash
# Avvia server e client insieme
npm run dev
```

- Server: `http://localhost:3001`
- Client: `http://localhost:5173` (inoltra le chiamate API al server)

### Produzione

```bash
# Compila il client
npm run build

# Avvia il server (serve anche il client compilato)
npm start
```

## Uso

1. Apri l'applicazione nel browser
2. Inserisci un dominio o URL (es. `https://example.com`)
3. Aggiungi facoltativamente altri URL da scansionare, uno per riga, fino a 10
4. Regola il tempo di attesa se un sito ha bisogno di più tempo per attivare gli script di
   tracciamento (predefinito: 3000 ms)
5. Clicca su **Start Scan**
6. Consulta la tabella dei risultati con tutti i cookie rilevati
7. Modifica categoria, provider e descrizione inline dove necessario
8. Clicca su **Export JSON** per scaricare il catalogo dei cookie completato

## Endpoint API

### `POST /api/scan`

Avvia una scansione dei cookie.

**Corpo della richiesta**

```json
{
  "url": "https://example.com",
  "additionalUrls": "https://example.com/about\nhttps://example.com/contact",
  "waitTime": 3000
}
```

**Risposta**

```json
{
  "id": "scan-id",
  "domain": "example.com",
  "scanDate": "2024-01-01T00:00:00.000Z",
  "cookies": [...]
}
```

### `GET /api/scan/:id`

Recupera il risultato di una scansione precedente tramite il suo ID.

### `PUT /api/scan/:id/cookie`

Aggiorna i metadati di un cookie (categoria, provider, descrizione).

**Corpo della richiesta**

```json
{
  "name": "_ga",
  "domain": ".example.com",
  "category": "analytics",
  "provider": "Google",
  "description": "Used to distinguish users"
}
```

Il server applica anche `helmet` per gli header di sicurezza, `cors` e `express-rate-limit` per
proteggere l'API da abusi.

## Formato di esportazione

```json
{
  "domain": "example.com",
  "scanDate": "2024-01-01T00:00:00.000Z",
  "cookies": [
    {
      "name": "_ga",
      "domain": ".example.com",
      "category": "analytics",
      "provider": "Google",
      "description": "Used to distinguish users",
      "httpOnly": false,
      "secure": true,
      "sameSite": "Lax",
      "expires": 1780000000
    }
  ]
}
```

## Categorie di cookie

| Categoria | Descrizione |
|---|---|
| `necessary` | Essenziale per il funzionamento del sito |
| `analytics` | Usato per analytics e statistiche del sito |
| `marketing` | Usato per pubblicità e tracciamento |
| `preferences` | Memorizza le preferenze dell'utente |
| `unknown` | Non ancora classificato |

## CLI Rust (`rs-cookie-scanner`)

Accanto all'applicazione web, la radice del repository è anche una crate Rust
(`rs-cookie-scanner`) che esegue una scansione molto più leggera: invia una singola richiesta
HTTP `GET` (tramite `reqwest`, seguendo fino a 10 redirect) e analizza ogni header `Set-Cookie`
della risposta — nessuna esecuzione di JavaScript, nessun browser headless. È utile per un
controllo rapido e senza dipendenze pesanti da riga di comando o in una pipeline CI.

```bash
cargo run -- https://example.com

# Scansiona più URL e stampa JSON
cargo run -- https://example.com https://example.org --json

# Oppure, dopo aver compilato un binario di release
cargo build --release
./target/release/rs-cookie-scanner https://example.com --json
```

Ogni cookie viene riportato con nome, valore, dominio, path, flag `Secure`/`HttpOnly`, policy
`SameSite` e scadenza, più una categoria stimata (`Necessary`, `Functional`, `Analytics`,
`Marketing`, `Unknown`). Poiché ispeziona solo gli header `Set-Cookie` della risposta, non vedrà
i cookie impostati in un secondo momento da JavaScript lato client — per quello, usa
l'applicazione web basata su Playwright descritta sopra.

**Requisiti:** Rust (edizione 2024) e Cargo.

## Stack tecnologico

| Livello | Tecnologia |
|---|---|
| Backend (app web) | Node.js, Express |
| Scanner (app web) | Playwright (Chromium) |
| Frontend | React, Vite |
| Stile | CSS vanilla |
| Scanner CLI | Rust, Tokio, reqwest, clap, serde |
| Containerizzazione | Docker |

## Test

```bash
npm test
```

Esegue la suite Jest (`tests/api.test.js`, `tests/classifier.test.js`) che copre l'API di
scansione e le regole di classificazione dei cookie, usando i moduli VM sperimentali di Node per
il supporto ESM.

## Docker

```bash
docker build -t cookie-scanner .
docker run -p 3001:3001 cookie-scanner
```

L'immagine si basa sull'immagine ufficiale Playwright di Microsoft (con Chromium
preinstallato), compila il client React e serve tutto dal server Express sulla porta 3001.

## Licenza

[MIT](LICENSE) © 2026 iAlias
