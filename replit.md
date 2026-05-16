# COIM – Site Management

App web per la sorveglianza dello stabilimento chimico COIM di Offanengo. Usata da operatori sul campo per creare segnalazioni, gestire promemoria e progetti interni.

## Run & Operate

- `pnpm --filter @workspace/coim-app run dev` — avvia il frontend (porta assegnata automaticamente)
- `pnpm --filter @workspace/api-server run dev` — avvia il backend API (porta 8080)
- `pnpm run typecheck` — typecheck completo su tutti i pacchetti

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- Frontend: React + Vite + Tailwind CSS v4
- Backend: Express 5 + Drizzle ORM + PostgreSQL
- Routing: wouter
- Animazioni: tw-animate-css + transizioni CSS native
- Storage: PostgreSQL (condiviso tra tutti i dispositivi e utenti)
- PWA: manifest.json + meta tag Apple
- Notifiche push: ntfy.sh (topic `coim-off-mgmt-c4d2a1e9`) + BroadcastChannel cross-tab + Browser Notification API

## Where things live

- `artifacts/coim-app/src/App.tsx` — shell principale, gate autenticazione, pannello notifiche
- `artifacts/coim-app/src/views/` — schermate principali (Login, Sorveglianza, Sito, Impostazioni)
- `artifacts/coim-app/src/views/sito/` — sub-viste del tab Sito (MemoTab, ProgettiTab, ProgettoDettaglio)
- `artifacts/coim-app/src/hooks/` — logica dati (useAuth, useMemoStore, useProgetti, useSegnalazioni, useUtenti, useLocalStorage, useNotifiche, useDrive)
- `artifacts/coim-app/src/lib/api.ts` — client API verso il backend Express
- `artifacts/coim-app/src/lib/notifiche.ts` — utilità notifiche push (ntfy.sh, BroadcastChannel, Notification API)
- `artifacts/coim-app/src/components/` — TopBar (con campanella notifiche), BottomNav, NotifichePanel
- `artifacts/coim-app/src/types/index.ts` — tipi TypeScript condivisi
- `artifacts/coim-app/public/manifest.json` — configurazione PWA
- `artifacts/api-server/src/routes/` — route Express (segnalazioni, memo, progetti, note-progetto, todo, notifiche)
- `lib/db/src/schema/` — schema Drizzle ORM (segnalazioni, memo, progetti, note_progetto, todo_progetto, notifiche)
- `lib/api-spec/openapi.yaml` — contratto OpenAPI

## Architecture decisions

- **Full-stack shared DB**: tutti i dati sono salvati in PostgreSQL condiviso — sincronizzazione real-time tra utenti e dispositivi.
- **API REST Express 5**: backend con Drizzle ORM, endpoint CRUD per segnalazioni, memo, progetti, note, todos, notifiche.
- **Push notifications via ntfy.sh**: topic semi-privato hardcoded nel codice. POST su ogni azione, SSE subscribe per ricezione real-time cross-device.
- **BroadcastChannel**: sync istantaneo tra tab dello stesso browser.
- **Browser Notification API**: notifiche OS anche quando l'app è in background.
- **Optimistic UI**: le azioni aggiornano l'interfaccia istantaneamente, poi sincronizzano col DB.
- **Progettazione gerarchica**: i progetti usano parentId ricorsivo. L'eliminazione è ricorsiva.
- **Note progetto lazy-load**: le note dei progetti vengono caricate su richiesta (`caricaNote(progettoId)`) quando si apre la vista dettaglio.
- **Google Drive integration**: usa Google Identity Services (OAuth popup) + Drive REST API via fetch. Richiede `VITE_GOOGLE_CLIENT_ID` in `.env`.
- **PWA installabile**: configurato per "Aggiungi alla schermata Home" su iOS/Android.
- **Mobile-first responsive**: funziona su desktop e mobile, safe-area per notch.

## Product

- **Tab Sorveglianza**: crea segnalazioni (Anomalia, Controllo attività, Nota) con zona, descrizione, allegati e checklist attività. Aree includono: TPU Confezionamento, TPU1-4, etc.
- **Tab Sito – Memo**: promemoria rapidi con optimistic UI, completamento animato, modifica inline.
- **Tab Sito – Progetti**: gestione progetti multilivello con priorità (Alta/Media/Bassa), scadenza, responsabile, progress bar da todos, filtri/ordinamento, attività assegnabili, note.
- **Tab Impostazioni**: statistiche, archiviazione Google Drive, gestione notifiche push, pannello admin protetto da password.
- **Campanella notifiche**: badge rosso in TopBar, pannello slide-in con tutte le azioni degli operatori.

## Utenti predefiniti

- Marco Betti → password: `coim2024`
- Massimo Tonani → password: `coim2024`
- Password admin: `admin2024`

## Google Drive Setup

Per attivare l'archiviazione automatica su Drive:
1. Vai su https://console.cloud.google.com
2. Crea un progetto → Abilita "Google Drive API"
3. Credenziali → Crea "ID client OAuth 2.0" (tipo: Applicazione Web)
4. Aggiungi l'URL Replit agli "Origini JavaScript autorizzati"
5. Imposta `VITE_GOOGLE_CLIENT_ID=<tuo-client-id>` nelle variabili d'ambiente Replit
6. La cartella Drive target: `1XkosOwBtKMOtvwItcw1S6MUESERi9P1X`

## User preferences

- Responsive: PC e dispositivi mobile
- Stile iOS, colore principale COIM blu `#1a3a6b`

## Gotchas

- I dati sono salvati nel database PostgreSQL condiviso (non più nel browser locale).
- Non usare `pnpm dev` dalla root — usare i filtri specifici per pacchetto.
- Dopo modifiche al codice, il workflow si ricarica automaticamente via Vite HMR.
- Le notifiche push ntfy.sh richiedono connessione internet. In assenza, BroadcastChannel funziona comunque cross-tab.
- `DATABASE_URL` è gestita automaticamente da Replit come secret.

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
