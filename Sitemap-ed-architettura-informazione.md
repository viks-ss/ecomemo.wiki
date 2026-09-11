# EcoMemo - Sitemap e Architettura Informativa

## 1. Obiettivo del documento

Questo documento definisce la sitemap, la struttura delle pagine e l'architettura informativa di **EcoMemo**.

EcoMemo e' una web app open source e self-hosted che permette all'utente di caricare un calendario rifiuti in PDF, selezionare le pagine utili, estrarre automaticamente gli eventi di raccolta e configurare promemoria tramite Telegram o Discord.

L'obiettivo dell'architettura informativa e' mantenere l'app semplice, chiara e orientata al flusso principale:

> Login -> Upload PDF -> Selezione pagine -> Elaborazione -> Calendario -> Promemoria

---

## 2. Sitemap generale

```mermaid
flowchart TD
    Login["Login"]
    Register["Registrazione"]
    App["Area privata"]
    Calendar["Calendario"]
    Upload["Carica PDF"]
    WasteTypes["Tipologie rifiuti"]
    Reminders["Promemoria"]
    Settings["Impostazioni"]

    Login --> App
    Register --> App
    App --> Calendar
    App --> Upload
    App --> WasteTypes
    App --> Reminders
    App --> Settings
```

---

## 3. Sitemap dettagliata

```mermaid
flowchart TD
    Public["Area pubblica"]
    Login["/login"]
    Register["/register"]

    Private["Area privata"]
    Dashboard["/dashboard"]
    Calendar["/calendar"]
    Upload["/pdf/upload"]
    SelectPages["/pdf/select-pages"]
    Processing["/pdf/processing"]
    WasteTypes["/waste-types"]
    Reminders["/reminders"]
    Settings["/settings"]
    Telegram["/settings/telegram"]
    Discord["/settings/discord"]

    Public --> Login
    Public --> Register
    Login --> Private
    Register --> Private

    Private --> Dashboard
    Dashboard --> Calendar
    Dashboard --> Upload
    Dashboard --> WasteTypes
    Dashboard --> Reminders
    Dashboard --> Settings

    Upload --> SelectPages
    SelectPages --> Processing
    Processing --> Calendar

    Settings --> Telegram
    Settings --> Discord
```

---

## 4. Struttura delle pagine

| Pagina | Route indicativa | Accesso | Scopo |
|---|---|---|---|
| Login | `/login` | Pubblico | Permette all'utente di accedere con email e password. |
| Registrazione | `/register` | Pubblico | Permette all'utente di creare un account semplice. |
| Dashboard | `/dashboard` | Privato | Mostra lo stato generale dell'app e guida l'utente al prossimo passo. |
| Calendario | `/calendar` | Privato | Mostra il calendario rifiuti in vista mensile o settimanale. |
| Carica PDF | `/pdf/upload` | Privato | Permette di caricare il calendario rifiuti in formato PDF. |
| Selezione pagine | `/pdf/select-pages` | Privato | Permette di scegliere quali pagine del PDF elaborare. |
| Elaborazione PDF | `/pdf/processing` | Privato | Mostra lo stato di elaborazione del file. |
| Tipologie rifiuti | `/waste-types` | Privato | Permette di vedere, rinominare e creare tipologie di rifiuti. |
| Promemoria | `/reminders` | Privato | Permette di configurare quando e come ricevere notifiche. |
| Impostazioni | `/settings` | Privato | Contiene configurazioni generali dell'istanza. |
| Telegram | `/settings/telegram` | Privato | Configurazione delle notifiche Telegram. |
| Discord | `/settings/discord` | Privato | Configurazione delle notifiche Discord. |

---

## 5. Navigazione principale

Dopo il login, l'utente accede all'area privata dell'app.

La navigazione principale deve contenere:

- Calendario
- Carica PDF
- Tipologie rifiuti
- Promemoria
- Impostazioni

La navigazione deve essere sempre disponibile nelle pagine interne.

L'utente deve poter capire facilmente:

- se ha gia' caricato un PDF
- se il calendario e' stato generato
- se i promemoria sono configurati
- se Telegram o Discord sono pronti per l'invio

---

## 6. Architettura informativa

EcoMemo e' organizzata in cinque aree principali:

1. Calendario
2. PDF
3. Tipologie rifiuti
4. Promemoria
5. Impostazioni

---

## 7. Area Calendario

La pagina Calendario e' la vista principale dell'applicazione.

Serve a mostrare gli eventi di raccolta estratti dal PDF.

### Contenuti principali

- vista mensile
- vista settimanale
- navigazione tra mesi
- navigazione tra settimane
- eventi di raccolta per ogni giorno
- tipologie di rifiuti associate a ogni data
- avviso sulla possibile imprecisione dei dati estratti

### Stato vuoto

Se non esiste ancora nessun calendario, l'utente vede un messaggio semplice:

> Per iniziare, carica il calendario rifiuti in PDF.

Deve essere presente un pulsante principale:

> Carica PDF

### Stato con dati

Quando il calendario e' stato generato, ogni giorno puo' mostrare una o piu' tipologie di rifiuti.

Esempi:

- Organico
- Carta
- Plastica
- Vetro
- Secco
- Verde

---

## 8. Area PDF

L'area PDF gestisce il caricamento e l'elaborazione del calendario originale.

### Contenuti principali

- upload del file PDF
- anteprima generale del PDF
- elenco delle pagine disponibili
- selezione delle pagine da elaborare
- avvio dell'elaborazione
- stato di processing
- risultato dell'elaborazione

### Flusso PDF

```mermaid
flowchart TD
    Upload["Upload PDF"]
    Preview["Anteprima pagine"]
    Selection["Selezione pagine"]
    Processing["Elaborazione"]
    Extraction["Estrazione dati"]
    Calendar["Calendario popolato"]
    WasteTypes["Tipologie create"]

    Upload --> Preview
    Preview --> Selection
    Selection --> Processing
    Processing --> Extraction
    Extraction --> Calendar
    Extraction --> WasteTypes
```

### Anteprima PDF

L'anteprima del PDF serve come riferimento generale.

Non deve cambiare automaticamente in base al mese o alla settimana selezionata nel calendario.

---

## 9. Area Tipologie rifiuti

Dopo l'elaborazione del PDF, il sistema crea automaticamente una lista delle tipologie di rifiuti trovate.

Questa area permette all'utente di controllare e personalizzare i nomi.

### Azioni utente

L'utente puo':

- vedere le tipologie estratte dal PDF
- rinominare una tipologia
- creare nuove tipologie personalizzate
- usare i nomi personalizzati nel calendario
- usare i nomi personalizzati nei promemoria

### Esempio

Se il PDF contiene:

> PLASTICA/LATTINE

L'utente puo' rinominarlo in:

> Plastica e lattine

Oppure puo' creare una nuova tipologia:

> Pannolini

---

## 10. Area Promemoria

L'area Promemoria permette all'utente di configurare le notifiche automatiche.

### Opzioni principali

L'utente puo' configurare:

- promemoria il giorno prima della raccolta
- promemoria il giorno stesso della raccolta
- orario di invio
- messaggio personalizzato
- invio solo se esiste una raccolta prevista

### Messaggi vuoti

L'utente puo' attivare questa opzione:

> Non inviare promemoria se non ci sono rifiuti da esporre.

Se attiva, l'app invia notifiche solo quando nel calendario esiste almeno una raccolta per il giorno considerato.

### Messaggi personalizzati

L'utente puo' personalizzare il testo del messaggio.

Esempio:

> Ricordati di mettere fuori {tipo_rifiuto}.

Variabile iniziale supportata:

| Variabile | Significato |
|---|---|
| `{tipo_rifiuto}` | Tipologia o elenco delle tipologie di rifiuti da esporre. |

---

## 11. Area Impostazioni

L'area Impostazioni contiene le configurazioni generali dell'app e dei canali di notifica.

### Contenuti principali

- configurazione Telegram
- configurazione Discord
- invio messaggio di test
- informazioni sull'istanza self-hosted
- breve nota privacy/responsabilita'

---

## 12. Configurazione Telegram

La pagina Telegram permette all'utente di configurare l'invio dei promemoria tramite bot Telegram.

### Dati richiesti

- Telegram bot token
- Telegram chat ID

### Azioni disponibili

- salvare la configurazione
- modificare la configurazione
- inviare un messaggio di test

---

## 13. Configurazione Discord

La pagina Discord permette all'utente di configurare l'invio dei promemoria su un canale Discord.

### Dati richiesti

- `DISCORD_BOT_TOKEN`
- `DISCORD_CHANNEL_ID`

### Azioni disponibili

- salvare la configurazione
- modificare la configurazione
- inviare un messaggio di test

---

## 14. Architettura logica dell'applicazione

```mermaid
flowchart TD
    User["Utente"]
    UI["Interfaccia web"]
    API["API interne Next.js"]
    Auth["Autenticazione"]
    DB["SQLite"]
    PDF["Modulo PDF"]
    Calendar["Modulo calendario"]
    Reminders["Modulo promemoria"]
    Notifications["Modulo notifiche"]

    User --> UI
    UI --> API
    API --> Auth
    API --> DB
    API --> PDF
    API --> Calendar
    API --> Reminders
    Reminders --> Notifications
```

---

## 15. Moduli principali

| Modulo | Responsabilita' |
|---|---|
| Auth | Gestione registrazione, login e sessione utente. |
| PDF | Upload, anteprima, selezione pagine ed elaborazione del PDF. |
| Extraction | Estrazione di date, testi, coordinate e tipologie rifiuti dal PDF. |
| Calendar | Gestione degli eventi calendario generati. |
| Waste Types | Gestione delle tipologie rifiuti e dei nomi personalizzati. |
| Reminders | Gestione delle regole di promemoria. |
| Notifications | Invio notifiche tramite Telegram e Discord. |
| Settings | Gestione delle configurazioni generali e dei canali di notifica. |

---

## 16. Relazione tra dati principali

```mermaid
flowchart TD
    User["Utente"]
    PDF["PDF caricato"]
    PageSelection["Pagine selezionate"]
    CalendarEvent["Eventi calendario"]
    WasteType["Tipologie rifiuti"]
    Reminder["Promemoria"]
    NotificationChannel["Canali notifica"]

    User --> PDF
    PDF --> PageSelection
    PageSelection --> CalendarEvent
    CalendarEvent --> WasteType
    User --> Reminder
    Reminder --> NotificationChannel
```

---

## 17. Flusso principale utente

```mermaid
flowchart TD
    Start["Registrazione o login"]
    Empty["Dashboard vuota"]
    Upload["Upload PDF"]
    Select["Selezione pagine"]
    Process["Elaborazione PDF"]
    Calendar["Calendario generato"]
    Waste["Personalizzazione tipologie"]
    Reminders["Configurazione promemoria"]
    Notifications["Notifiche automatiche"]

    Start --> Empty
    Empty --> Upload
    Upload --> Select
    Select --> Process
    Process --> Calendar
    Calendar --> Waste
    Waste --> Reminders
    Reminders --> Notifications
```

---

## 18. Stati principali dell'app

| Stato | Descrizione | Azione principale |
|---|---|---|
| Nessun PDF caricato | L'utente ha effettuato il login ma non ha ancora caricato un calendario. | Caricare PDF |
| PDF caricato | Il file e' presente, ma l'utente deve selezionare le pagine. | Selezionare pagine |
| Pagine selezionate | L'utente ha scelto le pagine utili. | Avviare elaborazione |
| PDF in elaborazione | Il sistema sta estraendo i dati dal PDF. | Attendere |
| Calendario generato | Gli eventi sono visibili nel calendario. | Verificare dati |
| Tipologie generate | Le tipologie sono state create automaticamente. | Rinominare o personalizzare |
| Promemoria configurati | Le notifiche sono pronte. | Ricevere notifiche |

---

## 19. Layout applicativo

### Area pubblica

L'area pubblica contiene solo le pagine necessarie per entrare nell'app:

- login
- registrazione

Non deve mostrare la navigazione interna.

### Area privata

L'area privata contiene l'app vera e propria.

Elementi principali:

- navigazione principale
- contenuto della pagina corrente
- accesso alle impostazioni
- logout

Pagine principali:

- Calendario
- Carica PDF
- Tipologie rifiuti
- Promemoria
- Impostazioni

---

## 20. Priorita' MVP

La prima versione deve concentrarsi sul flusso principale.

Priorita':

1. Registrazione e login
2. Upload PDF
3. Selezione pagine
4. Elaborazione PDF
5. Generazione calendario
6. Creazione automatica tipologie rifiuti
7. Personalizzazione nomi tipologie
8. Configurazione promemoria
9. Invio notifiche Telegram
10. Invio notifiche Discord

Tutto cio' che non supporta direttamente questo flusso deve restare secondario.

---

## 21. Fuori scope per MVP

Per la prima versione non sono previsti:

- gestione multi-tenant avanzata
- ruoli amministratore/utente
- login con provider esterni
- reset password
- sincronizzazione Google Calendar
- notifiche email
- notifiche push browser
- app mobile nativa
- editor visuale avanzato del calendario
- OCR avanzato obbligatorio
- anteprima PDF filtrata automaticamente per mese

---

## 22. Sintesi finale

EcoMemo deve avere una struttura semplice e lineare.

Il cuore dell'app e' il calendario, ma il valore nasce dal flusso completo:

> PDF del Comune -> Estrazione automatica -> Calendario digitale -> Promemoria personalizzati

L'architettura informativa deve quindi guidare sempre l'utente verso tre azioni fondamentali:

1. caricare il calendario rifiuti
2. verificare e personalizzare i dati estratti
3. configurare i promemoria

