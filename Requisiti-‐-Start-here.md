
# EcoMemo — Requisiti Funzionali e Tecnici

## 1. Descrizione

**EcoMemo** è una web app open source e self-hosted che permette all’utente di caricare un calendario rifiuti in PDF, selezionare le pagine utili, estrarre automaticamente le date di raccolta e ricevere promemoria personalizzati tramite Telegram o Discord.

L’obiettivo è aiutare l’utente a sapere quando esporre i rifiuti e quale tipologia verrà raccolta, senza dover controllare manualmente il calendario del Comune.

---

## 2. Requisiti Funzionali

### 2.1 Account utente

L’utente può creare un account usando:

- email
- password

L’utente può poi effettuare il login con le stesse credenziali.

Per la prima versione non sono previste funzionalità avanzate come:

- login con Google
- reset password
- verifica email
- ruoli utente complessi

---

### 2.2 Stato iniziale

Quando l’utente accede per la prima volta e non ha ancora caricato nessun calendario, vede una pagina vuota con un messaggio chiaro:

> Per iniziare, carica il calendario rifiuti in PDF.

La pagina mostra un pulsante principale per caricare il PDF.

---

### 2.3 Caricamento PDF

L’utente può caricare un file PDF contenente il calendario della raccolta rifiuti.

Dopo il caricamento, l’app mostra le pagine del PDF e permette all’utente di selezionare solo quelle che vuole elaborare.

Questo serve, ad esempio, per selezionare solo i mesi futuri ed evitare pagine relative a mesi già passati.

L’utente può:

- caricare un PDF
- vedere le pagine del PDF
- selezionare una o più pagine
- confermare la selezione
- avviare l’elaborazione

---

### 2.4 Elaborazione del PDF

Dopo la selezione delle pagine, l’utente avvia il processo di elaborazione.

Durante l’elaborazione, l’app mostra uno stato di attesa, ad esempio:

> Stiamo elaborando il calendario. Potrebbe richiedere qualche minuto.

Al termine, l’app aggiorna automaticamente i dati e mostra il calendario generato.

---

### 2.5 Vista calendario

L’utente può visualizzare il calendario rifiuti generato dall’app.

Sono previste due viste:

- vista mensile
- vista settimanale

Ogni giorno mostra le tipologie di rifiuti previste per quella data.

Esempi:

- Organico
- Carta
- Plastica
- Vetro
- Secco
- Verde

L’utente può navigare tra mesi e settimane.

---

### 2.6 Avviso sui dati estratti

Poiché i dati vengono estratti automaticamente dal PDF, l’app deve mostrare un avviso per ricordare che l’estrazione potrebbe non essere perfetta.

Esempio:

> I dati sono stati estratti automaticamente dal PDF. Verifica che date e tipologie siano corrette.

---

### 2.7 Anteprima PDF

L’utente può vedere un’anteprima generale del PDF caricato.

L’anteprima serve come riferimento per confrontare il calendario originale con i dati estratti.

L’anteprima non deve cambiare automaticamente in base al mese o alla settimana visualizzata.

---

### 2.8 Tipologie di rifiuti

Dopo l’elaborazione del PDF, il sistema deve popolare automaticamente anche la lista delle tipologie di rifiuti trovate.

L’utente può:

- vedere le tipologie estratte dal PDF
- rinominare una tipologia
- creare nuove tipologie personalizzate
- usare i nomi personalizzati nel calendario
- usare i nomi personalizzati nei promemoria

Esempio:

Se il PDF contiene `PLASTICA/LATTINE`, l’utente può rinominarlo in:

> Plastica e lattine

Oppure può creare una nuova tipologia personalizzata, ad esempio:

> Pannolini

---

### 2.9 Promemoria

L’utente può configurare promemoria per ricordarsi quando esporre i rifiuti.

Sono previste due opzioni principali:

- promemoria il giorno prima della raccolta
- promemoria il giorno stesso della raccolta

Per ogni promemoria, l’utente può scegliere l’orario di invio.

Esempio:

- giorno prima alle 20:00
- giorno stesso alle 07:30

---

### 2.10 Messaggi vuoti

L’utente può decidere se ricevere notifiche anche quando non ci sono rifiuti da esporre.

Opzione prevista:

> Non inviare promemoria se non ci sono rifiuti da esporre.

Se questa opzione è attiva, l’app invia messaggi solo nei giorni in cui è prevista almeno una raccolta.

---

### 2.11 Messaggi personalizzati

L’utente può personalizzare il testo del promemoria.

Esempio:

> Ricordati di mettere fuori {tipo_rifiuto}.

L’app deve supportare variabili dinamiche.

Variabile iniziale prevista:

| Variabile | Significato |
|---|---|
| `{tipo_rifiuto}` | Tipologia o elenco delle tipologie di rifiuti da esporre |

---

### 2.12 Canali di notifica

L’app supporta due canali di notifica:

- Telegram
- Discord

Per Telegram, l’utente deve configurare:

- token del bot
- chat ID

Per Discord, l’utente deve configurare:

- `DISCORD_BOT_TOKEN`
- `DISCORD_CHANNEL_ID`

L’app deve permettere l’invio di un messaggio di test per verificare che la configurazione funzioni.

---

### 2.13 Gestione calendario

L’utente può sostituire il calendario esistente caricando un nuovo PDF.

Il nuovo PDF può aggiornare:

- eventi calendario
- pagine selezionate
- tipologie di rifiuti
- dati usati dai promemoria

---

### 2.14 Privacy e responsabilità

EcoMemo è un’app open source self-hosted.

Questo significa che:

- l’utente installa l’app sul proprio server
- i dati restano nell’ambiente scelto dall’utente
- l’utente è responsabile della gestione e sicurezza dei propri dati

L’app può includere una breve nota privacy per chiarire questo aspetto.

---

## 3. Requisiti Tecnici

### 3.1 Stack principale

| Area | Tecnologia |
|---|---|
| Framework | Next.js |
| UI components | shadcn/ui |
| Styling | Tailwind CSS |
| Autenticazione | NextAuth.js |
| Database | SQLite |
| API/data fetching frontend | TanStack React Query |
| PDF parsing | pdfjs-dist |
| PDF metadata/manipolazione | pdf-lib |
| PDF preview | react-pdf |
| Runtime | Node.js 24.x |
| Package manager | npm 11.x, incluso con Node.js 24 |

---

### 3.2 Architettura generale

EcoMemo sarà una web app self-hosted composta da:

- frontend Next.js
- API interne Next.js
- autenticazione con NextAuth.js
- database SQLite locale
- sistema di upload PDF
- processo di estrazione dati dal PDF
- gestione calendario
- gestione tipologie rifiuti
- gestione promemoria
- integrazione notifiche Telegram e Discord

L’app deve poter essere clonata da GitHub, configurata e avviata su un server dell’utente.

---

### 3.3 Database

Il database sarà SQLite.

Dovrà salvare almeno:

- utenti
- PDF caricati
- pagine selezionate
- eventi calendario estratti
- tipologie di rifiuti
- nomi personalizzati delle tipologie
- configurazione promemoria
- configurazione Telegram
- configurazione Discord

SQLite viene scelto perché è semplice, portatile e adatto a un’app self-hosted.

---

### 3.4 Gestione PDF

Il sistema deve supportare:

- upload PDF
- lettura numero pagine
- anteprima pagine
- selezione pagine
- estrazione testo
- lettura coordinate del testo
- salvataggio dati estratti
- associazione tra date e tipologie di rifiuti

Librerie previste:

| Libreria | Uso |
|---|---|
| `pdfjs-dist` | Estrazione testo e coordinate dal PDF |
| `pdf-lib` | Lettura metadati e manipolazione PDF |
| `react-pdf` | Render delle pagine PDF nel frontend |

---

### 3.5 API interne

L’app deve esporre API interne per:

- registrazione/login
- upload PDF
- recupero PDF caricati
- selezione pagine
- avvio elaborazione PDF
- recupero stato elaborazione
- recupero eventi calendario
- gestione tipologie rifiuti
- gestione promemoria
- configurazione Telegram
- configurazione Discord
- invio messaggi di test

---

### 3.6 Data fetching

Il frontend userà TanStack React Query per:

- recuperare dati dal backend
- gestire stati di caricamento
- gestire errori
- aggiornare i dati dopo modifiche
- invalidare query dopo upload, elaborazione o modifica dati

Esempi:

- dopo l’elaborazione PDF, aggiornare il calendario
- dopo la modifica di una tipologia, aggiornare calendario e promemoria
- durante il processing, mostrare lo stato aggiornato

---

### 3.7 Promemoria e notifiche

Il sistema deve controllare periodicamente se ci sono promemoria da inviare.

I promemoria devono supportare:

- invio il giorno prima
- invio il giorno stesso
- orario personalizzato
- messaggio personalizzato
- variabile `{tipo_rifiuto}`
- opzione per non inviare messaggi vuoti

Canali supportati:

- Telegram
- Discord

Per Telegram serviranno i dati necessari per inviare messaggi tramite bot.

Per Discord si userà un bot collegato a un canale Discord tramite:

- `DISCORD_BOT_TOKEN`
- `DISCORD_CHANNEL_ID`

---

## 4. Deploy Self-Hosted

Per eseguire EcoMemo su un server servono almeno:

- Node.js 24.x
- npm 11.x
- un server Linux/VPS o ambiente equivalente
- un process manager, ad esempio PM2
- variabili ambiente configurate
- accesso in scrittura al file SQLite e alla cartella degli upload

Flusso generale di deploy:

1. Clonare la repository da GitHub.
2. Installare Node.js 24.x.
3. Installare le dipendenze con npm.
4. Configurare le variabili ambiente.
5. Inizializzare il database SQLite.
6. Eseguire la build dell’app.
7. Avviare l’app con PM2 o process manager equivalente.
8. Configurare eventualmente un reverse proxy come Nginx o Caddy.

---

## 5. Fuori Scope

Per mantenere il progetto semplice, non sono previsti:

- queue system avanzato
- login Google
- reset password
- verifica email
- app mobile nativa
- notifiche push browser
- notifiche email
- sincronizzazione Google Calendar
- multi-tenant SaaS
- ruoli avanzati
- editor visuale complesso del calendario
- OCR avanzato obbligatorio

---

## 6. Obiettivo MVP

L’obiettivo della prima versione è completare il flusso principale:

> registrazione → login → upload PDF → selezione pagine → estrazione dati → calendario → personalizzazione tipologie → configurazione promemoria → notifiche Telegram/Discord