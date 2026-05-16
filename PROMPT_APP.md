# COIM Site Management — Descrizione completa dell'applicazione

## Panoramica generale

COIM Site Management è una Progressive Web App (PWA) mobile-first sviluppata per gli operatori dello stabilimento chimico COIM di Offanengo. L'applicazione consente di creare e gestire segnalazioni sul campo, promemoria interni, progetti multilivello e di archiviare tutta la documentazione su Google Drive. È progettata per funzionare sia da browser desktop che da smartphone (installabile come app tramite "Aggiungi alla schermata Home").

Tutti i dati sono salvati in un database PostgreSQL condiviso: ogni azione eseguita da un operatore è immediatamente visibile a tutti gli altri dispositivi connessi, in tempo reale.

---

## Autenticazione

L'accesso all'app richiede nome utente e password. Gli utenti predefiniti sono:

- **Marco Betti** — password: `coim2024`
- **Massimo Tonani** — password: `coim2024`

Dopo il login, il nome dell'operatore viene usato come autore di tutte le azioni (segnalazioni, memo, ecc.).

---

## Struttura dell'interfaccia

L'app è divisa in tre tab principali accessibili dalla barra in basso:

1. **Sorveglianza** — creazione di segnalazioni sul campo
2. **Sito** — gestione promemoria (Memo) e progetti interni
3. **Impostazioni** — statistiche, archivio Drive, notifiche push, gestione utenti

In alto è sempre presente la **TopBar** con il nome dell'operatore loggato, la campanella delle notifiche e il pulsante di logout.

---

## Tab 1: Sorveglianza

Schermata principale per gli operatori sul campo. Permette di registrare tre tipi di segnalazione:

### Tipi di segnalazione

| Tipo | Icona | Colore |
|------|-------|--------|
| Segnalazione (anomalia) | ⚠️ | Arancione |
| Controllo attività | 🔎 | Azzurro |
| Nota | 📋 | Grigio |

### Campi del modulo

- **Tipo**: selezionato tramite tre pulsanti (segnalazione / controllo / nota)
- **Area/Zona**: campo testuale con autocomplete — scelte disponibili: Addotti, Adipati, Alcossilazione, Coatings, Ecologia, EPS, FILCO, Perossidi, Plastificanti, Resine, Serbatoi, TPU1-4, TPU6, TPU Confezionamento
- **Controllo attività** (solo per tipo "controllo"): lista di attività selezionabili (Uso DPI, Infustaggio, Carico/scarico cisterna, ecc.) con esito conforme/non conforme e note opzionali — si possono aggiungere più attività alla stessa segnalazione
- **Descrizione**: campo testo libero; supporta la dettatura vocale tramite microfono della tastiera mobile
- **Allegati**: possibilità di allegare foto, audio, PDF e altri documenti. I file vengono convertiti in base64 e salvati nel database insieme alla segnalazione

### Salvataggio

Premendo "Invia segnalazione":
1. La segnalazione viene salvata nel DB con tutti gli allegati in base64
2. Viene inviata una notifica push a tutti gli operatori (via ntfy.sh)
3. La segnalazione compare immediatamente nel pannello notifiche degli altri dispositivi
4. Gli allegati rimangono disponibili per l'archiviazione manuale su Google Drive dalla sezione Impostazioni

### Barra di stato Drive

Se Google Drive è configurato (variabile `VITE_GOOGLE_CLIENT_ID` impostata), nella parte alta della schermata compare una barra di stato Drive che mostra se l'account Google è connesso. L'archiviazione su Drive è sempre **manuale** dalla sezione Impostazioni — non avviene automaticamente al momento dell'invio.

---

## Tab 2: Sito

Diviso in due sotto-tab: **Memo** e **Progetti**.

### Memo

Promemoria rapidi condivisibili tra operatori.

#### Creazione memo
- Campo testo multi-riga (invio con Ctrl+Invio da desktop)
- **Destinatario**: "Tutti" oppure un operatore specifico
- **Allegati**: pulsante "📎 Allega" per aggiungere foto, audio o documenti in base64. Una nota avvisa che gli allegati potranno essere archiviati su Drive da Impostazioni
- Pulsante "Salva memo" — salva nel DB con allegati inclusi

#### Lista memo aperte
Ogni memo mostra:
- Testo (cliccabile per modificarlo inline)
- Data/ora e autore
- Destinatario (se specifico, evidenziato in blu se è per l'utente corrente)
- Badge allegati: "📎 N allegati" (ambra) oppure "🗂️ Archiviato" (verde) se già archiviati su Drive
- Anteprima degli allegati: le immagini mostrano miniatura cliccabile con lightbox; gli altri file si scaricano al click
- Pulsante checkbox (cerchio) per completare la memo con animazione di uscita
- Pulsante modifica (✎) e elimina (✕)

#### Completamento
Cliccare il cerchio a sinistra segna la memo come completata con un'animazione di slide-out, e invia una notifica agli altri operatori.

---

### Progetti

Gestione di progetti interni con struttura gerarchica.

#### Struttura progetto
Ogni progetto ha:
- **Titolo** e descrizione
- **Priorità**: Alta / Media / Bassa (colori: rosso / arancione / grigio)
- **Scadenza** (data opzionale)
- **Responsabile** (nome operatore)
- **Stato**: Attivo / Completato / In pausa
- **Progress bar**: calcolata automaticamente in percentuale dalle attività (todos) completate
- **Sotto-progetti**: gerarchia ricorsiva tramite `parentId`

#### Filtri e ordinamento
In cima alla lista: filtri per stato e priorità, ordinamento per data/priorità/progresso.

#### Vista dettaglio progetto
Aprendo un progetto si accede a tre sotto-sezioni:
1. **Attività (Todo)**: lista di compiti con checkbox, assegnazione a operatore, scadenza. Il progresso del progetto si calcola da questi.
2. **Note**: note testuali associate al progetto, caricate su richiesta (lazy load).
3. **Sotto-progetti**: lista dei progetti figli con accesso diretto.

---

## Tab 3: Impostazioni

### Statistiche segnalazioni
Riquadri con conteggio totale e suddivisione per categoria (Segnalazioni, Controlli, Note).

### Google Drive — Archivio allegati

Sezione per l'archiviazione manuale su Google Drive di segnalazioni e memo con allegati.

#### Stato connessione
- Se `VITE_GOOGLE_CLIENT_ID` non è configurato: mostra messaggio di configurazione richiesta
- Se configurato ma non autenticato: pulsante per avviare il flusso OAuth Google (popup)
- Se autenticato: barra verde "Connesso a Google Drive"

#### Segnalazioni da archiviare
Elenco delle segnalazioni non ancora archiviate su Drive. Pulsante "Vedi/Nascondi" per espandere la lista. Ogni voce mostra zona, categoria, data e pulsante "Archivia".

#### Memo da archiviare
Elenco delle memo che hanno almeno un allegato e non sono ancora state archiviate. Ogni voce mostra testo, data, numero allegati e pulsante "Archivia".

#### Archivio tutto
Pulsante "Archivia tutto su Drive (N)" che archivia in sequenza tutte le segnalazioni e memo in attesa. La progress bar mostra l'avanzamento percentuale.

#### Come funziona l'archiviazione
Per ogni **segnalazione**:
1. Crea (o recupera) il foglio Google Sheets di archivio nella cartella Drive configurata
2. Aggiunge una riga con: data, operatore, categoria, zona, descrizione, attività
3. Crea una sottocartella `DATA_Operatore_Tipo` nella cartella "Allegati Segnalazioni"
4. Carica tutti gli allegati nella sottocartella
5. Marca la segnalazione come `driveArchiviata: true` nel DB

Per ogni **memo con allegati**:
1. Crea (o recupera) la cartella "Allegati Memo"
2. Crea una sottocartella `DATA_Autore_Memo`
3. Carica tutti gli allegati
4. Marca la memo come `driveArchiviata: true` nel DB

La cartella Drive di destinazione è configurata nel codice con ID `1XkosOwBtKMOtvwItcw1S6MUESERi9P1X`.

### Notifiche push

Pulsante per richiedere il permesso alle notifiche del browser (API Notification). Le notifiche funzionano tramite tre canali:
- **ntfy.sh**: topic semi-privato `coim-off-mgmt-c4d2a1e9` — notifiche cross-device via internet
- **BroadcastChannel**: sincronizzazione istantanea tra tab dello stesso browser
- **Browser Notification API**: notifiche OS visibili anche quando l'app è in background

### Pannello admin (protetto da password)

Password admin: `admin2024`

Funzionalità:
- Visualizza la lista degli utenti (nome, ruolo)
- Elimina utenti esistenti
- Aggiunge nuovi utenti (nome + password)

---

## Campanella notifiche (TopBar)

Icona 🔔 in alto a destra con badge rosso che indica il numero di notifiche non lette.

Cliccando si apre un pannello slide-in con l'elenco di tutte le azioni recenti degli operatori:
- Nuova segnalazione inviata
- Memo creata o completata
- Con data/ora, autore, tipo e descrizione dell'azione

Le notifiche vengono marcate come lette all'apertura del pannello.

---

## Architettura tecnica (per sviluppatori)

| Layer | Tecnologia |
|-------|-----------|
| Frontend | React 18 + Vite 7 + Tailwind CSS v4 |
| Routing frontend | wouter |
| Backend | Express 5 + Node.js 24 |
| ORM | Drizzle ORM |
| Database | PostgreSQL (condiviso) |
| Validazione API | Zod (generato da OpenAPI via Orval) |
| Notifiche push | ntfy.sh + BroadcastChannel + Notification API |
| Storage allegati | Base64 in colonna JSONB PostgreSQL |
| Drive integration | Google Identity Services OAuth popup + Drive REST API |
| PWA | manifest.json + meta tag Apple |
| Monorepo | pnpm workspaces |

### Limiti tecnici importanti
- Il body parser Express accetta fino a **50MB** per supportare allegati in base64
- Gli allegati sono memorizzati come array JSON nella colonna `allegati` (tipo JSONB) — non su filesystem
- L'eliminazione dei progetti è ricorsiva (elimina anche tutti i sotto-progetti)
- Le note dei progetti vengono caricate on-demand (lazy load) all'apertura della vista dettaglio

---

## Flusso tipico di utilizzo

1. L'operatore apre l'app e accede con le sue credenziali
2. In **Sorveglianza** crea una segnalazione: sceglie tipo, seleziona area, descrive il problema (dettando o scrivendo), allega una foto
3. La segnalazione appare immediatamente sul dispositivo del collega (notifica push)
4. In **Sito → Memo** lascia un promemoria per un collega con un documento allegato
5. Alla fine del turno, in **Impostazioni**, un operatore (o il responsabile) si connette a Google Drive e archivia tutte le segnalazioni e memo prodotte nel turno con un singolo click
