# EcoMemo - Specifiche UI/UX

## 1. Obiettivo del documento

Questo documento definisce le specifiche UI/UX di **EcoMemo**.

Il file deve essere usato insieme a:

- `ecomemo-sitemap-architettura.md`
- requisiti funzionali e tecnici del progetto

Lo scopo e' fornire a Claude Design un briefing completo per generare una UI semplice, concreta e pronta per essere implementata.

EcoMemo non deve sembrare una landing page. Deve sembrare una vera applicazione web self-hosted: chiara, pratica, leggibile e orientata al completamento del flusso principale.

---

## 2. Principi di prodotto

### 2.1 Promessa principale

EcoMemo aiuta l'utente a trasformare un calendario rifiuti in PDF in:

- calendario digitale consultabile
- tipologie rifiuti personalizzabili
- promemoria automatici via Telegram o Discord

### 2.2 Obiettivo UX

L'utente deve sempre capire:

- cosa deve fare adesso
- se il PDF e' stato caricato
- se il calendario e' stato generato
- se i dati estratti sono da verificare
- se i promemoria sono attivi
- se Telegram o Discord sono configurati correttamente

### 2.3 Tono dell'interfaccia

Il tono deve essere:

- semplice
- calmo
- pratico
- non tecnico quando possibile
- trasparente sugli errori

Evitare testi troppo lunghi, linguaggio da marketing e spiegazioni inutili.

---

## 3. Stile visivo

### 3.1 Direzione visiva

L'app deve avere uno stile pulito e moderno, adatto a un tool domestico ma affidabile.

Indicazioni:

- layout ordinato
- molti spazi bianchi
- gerarchia chiara
- colori usati per comunicare stato e categoria
- componenti coerenti
- nessuna hero section marketing
- nessuna grafica decorativa pesante

### 3.2 Palette consigliata

Usare una palette neutra con accenti funzionali.

| Uso | Colore indicativo | Note |
|---|---|---|
| Background app | grigio molto chiaro / bianco | Deve dare leggibilita'. |
| Testo principale | grigio quasi nero | Alta leggibilita'. |
| Testo secondario | grigio medio | Per descrizioni brevi. |
| Azione primaria | verde | Collegamento naturale con rifiuti/ambiente. |
| Warning | ambra | Per dati da verificare o configurazioni incomplete. |
| Errore | rosso | Per errori bloccanti. |
| Successo | verde | Per salvataggi e test riusciti. |
| Info | blu sobrio | Per messaggi informativi. |

Evitare palette troppo decorative o troppo scure.

### 3.3 Tipografia

Usare una tipografia semplice e leggibile.

Gerarchia consigliata:

| Elemento | Uso |
|---|---|
| H1 | Titolo pagina. |
| H2 | Sezioni principali. |
| H3 | Blocchi interni. |
| Body | Testi, descrizioni, labels. |
| Small | Help text, meta info, timestamp. |

Non usare testi troppo grandi. L'app deve sembrare un prodotto operativo, non una landing page.

---

## 4. Componenti UI consigliati

L'interfaccia sara' implementata con **shadcn/ui** e **Tailwind CSS**.

Componenti consigliati:

| Componente | Uso |
|---|---|
| `Button` | Azioni primarie e secondarie. |
| `Input` | Email, password, token, channel ID. |
| `Textarea` | Messaggio personalizzato del promemoria. |
| `Card` | Blocchi funzionali, non layout annidati. |
| `Tabs` | Vista mensile/settimanale, canali notifica. |
| `Select` | Orari, canali, mese/settimana se necessario. |
| `Switch` | Attiva/disattiva opzioni. |
| `Checkbox` | Selezione pagine PDF. |
| `Alert` | Warning, info, errori importanti. |
| `Badge` | Tipologie rifiuti, stato configurazione. |
| `Dialog` | Conferme e azioni distruttive. |
| `Sheet` | Navigazione mobile. |
| `Skeleton` | Loading dati. |
| `Progress` | Elaborazione PDF. |
| `Toast/Sonner` | Feedback rapido dopo azioni. |
| `Tooltip` | Icone o azioni non immediatamente chiare. |

Icone consigliate da `lucide-react`:

| Icona | Uso |
|---|---|
| `CalendarDays` | Calendario. |
| `UploadCloud` | Upload PDF. |
| `FileText` | Documento PDF. |
| `Bell` | Promemoria. |
| `Settings` | Impostazioni. |
| `Trash2` | Rifiuti o eliminazione. |
| `CheckCircle` | Successo. |
| `AlertTriangle` | Warning. |
| `XCircle` | Errore. |
| `Loader2` | Loading. |
| `Send` | Test notifica. |
| `Edit` | Modifica. |
| `Plus` | Crea nuovo elemento. |

---

## 5. Layout generale

### 5.1 Area pubblica

Pagine:

- login
- registrazione

Layout:

- contenuto centrato
- card singola
- titolo app
- form semplice
- link tra login e registrazione

Non mostrare sidebar o navbar interna.

### 5.2 Area privata

Pagine:

- dashboard
- calendario
- carica PDF
- tipologie rifiuti
- promemoria
- impostazioni

Layout desktop:

- sidebar laterale sinistra
- area contenuto principale
- topbar leggera con titolo pagina e azioni contestuali

Layout mobile:

- topbar con menu
- navigazione in sheet laterale
- contenuti in una colonna
- azioni principali sempre ben visibili

### 5.3 Sidebar

Voci:

- Calendario
- Carica PDF
- Tipologie rifiuti
- Promemoria
- Impostazioni

In basso:

- email utente
- logout

Ogni voce deve avere:

- icona
- label
- stato attivo visibile

---

## 6. Regole generali di interazione

### 6.1 Azioni primarie

Ogni pagina deve avere una sola azione primaria evidente.

Esempi:

- Dashboard vuota: `Carica PDF`
- Upload PDF: `Continua`
- Selezione pagine: `Elabora calendario`
- Tipologie rifiuti: `Aggiungi tipologia`
- Promemoria: `Salva promemoria`
- Telegram/Discord: `Invia test`

### 6.2 Feedback immediato

Ogni azione utente deve produrre feedback:

- loading sul pulsante
- toast di successo
- messaggio di errore leggibile
- stato aggiornato nella pagina

### 6.3 Pulsanti

Usare label concrete.

Buoni esempi:

- `Carica PDF`
- `Seleziona pagine`
- `Elabora calendario`
- `Salva modifiche`
- `Invia messaggio di test`
- `Rinomina`
- `Annulla`

Evitare:

- `Submit`
- `Ok`
- `Proceed`
- `Click here`

---

## 7. Stati globali dell'app

### 7.1 Loading iniziale

Quando l'app sta caricando dati essenziali:

- mostrare skeleton nei blocchi principali
- evitare layout shift
- mantenere titolo pagina visibile

Microcopy:

> Caricamento dati...

### 7.2 Errore generico

Quando si verifica un errore non specifico:

> Qualcosa non ha funzionato. Riprova tra qualche secondo.

Azioni:

- `Riprova`
- eventualmente `Torna alla dashboard`

### 7.3 Sessione scaduta

Quando la sessione non e' piu' valida:

> La sessione e' scaduta. Effettua di nuovo il login.

Azione:

- `Vai al login`

### 7.4 Operazione completata

Toast:

> Modifiche salvate.

### 7.5 Operazione fallita

Toast:

> Impossibile salvare le modifiche. Riprova.

---

## 8. Login

### 8.1 Route

`/login`

### 8.2 Obiettivo

Permettere all'utente di accedere all'app con email e password.

### 8.3 Layout

Card centrata con:

- nome app: `EcoMemo`
- sottotitolo breve
- campo email
- campo password
- pulsante login
- link alla registrazione

### 8.4 Campi

| Campo | Tipo | Obbligatorio |
|---|---|---|
| Email | email | Si |
| Password | password | Si |

### 8.5 Microcopy

Titolo:

> Accedi a EcoMemo

Sottotitolo:

> Gestisci calendario rifiuti e promemoria dalla tua istanza.

Link registrazione:

> Non hai un account? Registrati

### 8.6 Validazioni

| Caso | Messaggio |
|---|---|
| Email vuota | Inserisci la tua email. |
| Email non valida | Inserisci un indirizzo email valido. |
| Password vuota | Inserisci la password. |
| Credenziali errate | Email o password non corretti. |

### 8.7 Loading

Sul pulsante:

> Accesso in corso...

### 8.8 Successo

Dopo login riuscito, redirect a:

`/dashboard`

---

## 9. Registrazione

### 9.1 Route

`/register`

### 9.2 Obiettivo

Permettere all'utente di creare un account locale.

### 9.3 Layout

Card centrata con:

- nome app
- campo email
- campo password
- campo conferma password
- pulsante registrazione
- link al login

### 9.4 Campi

| Campo | Tipo | Obbligatorio |
|---|---|---|
| Email | email | Si |
| Password | password | Si |
| Conferma password | password | Si |

### 9.5 Microcopy

Titolo:

> Crea il tuo account

Sottotitolo:

> Ti servono solo email e password.

Link login:

> Hai gia' un account? Accedi

### 9.6 Validazioni

| Caso | Messaggio |
|---|---|
| Email vuota | Inserisci la tua email. |
| Email non valida | Inserisci un indirizzo email valido. |
| Password vuota | Inserisci una password. |
| Password troppo corta | La password deve avere almeno 8 caratteri. |
| Conferma mancante | Conferma la password. |
| Password diverse | Le password non coincidono. |
| Email gia' registrata | Esiste gia' un account con questa email. |

### 9.7 Loading

Sul pulsante:

> Creazione account...

### 9.8 Successo

Toast:

> Account creato.

Redirect:

`/dashboard`

---

## 10. Dashboard

### 10.1 Route

`/dashboard`

### 10.2 Obiettivo

Mostrare lo stato generale dell'app e guidare l'utente al prossimo passo.

### 10.3 Contenuti

La dashboard deve mostrare:

- stato calendario
- stato PDF
- stato promemoria
- stato Telegram
- stato Discord
- azione principale consigliata

### 10.4 Stati dashboard

| Stato | Messaggio | Azione primaria |
|---|---|---|
| Nessun PDF | Non hai ancora caricato un calendario rifiuti. | Carica PDF |
| PDF caricato ma non elaborato | Il PDF e' stato caricato. Seleziona le pagine da elaborare. | Seleziona pagine |
| Elaborazione in corso | Stiamo elaborando il calendario. | Vedi stato |
| Calendario generato | Il calendario e' pronto. Verifica i dati estratti. | Apri calendario |
| Promemoria non configurati | Puoi attivare i promemoria per non dimenticare la raccolta. | Configura promemoria |

### 10.5 Card riepilogo

Card consigliate:

- Calendario
- PDF caricato
- Tipologie rifiuti
- Promemoria
- Telegram
- Discord

Ogni card deve avere:

- titolo
- stato breve
- badge di stato
- link/azione

### 10.6 Badge stati

| Stato | Badge |
|---|---|
| Configurato | Attivo |
| Non configurato | Da configurare |
| In corso | In elaborazione |
| Errore | Errore |
| Da verificare | Da verificare |

---

## 11. Calendario

### 11.1 Route

`/calendar`

### 11.2 Obiettivo

Mostrare gli eventi di raccolta rifiuti in vista mensile o settimanale.

### 11.3 Layout

Sezione superiore:

- titolo: `Calendario`
- selettore vista: `Mese` / `Settimana`
- navigazione periodo: precedente / oggi / successivo
- azione secondaria: `Carica nuovo PDF`

Area principale:

- griglia calendario
- eventi giornalieri
- legenda tipologie

### 11.4 Vista mensile

Mostrare:

- giorni del mese
- giorni fuori mese in tono attenuato
- giorno corrente evidenziato
- eventi come badge colorati

Ogni cella giorno deve contenere:

- numero giorno
- lista breve delle tipologie
- indicatore se ci sono piu' elementi

Se ci sono troppe tipologie in un giorno:

> +2 altre

### 11.5 Vista settimanale

Mostrare:

- 7 colonne, una per giorno
- data e nome giorno
- eventi del giorno
- stato vuoto giornaliero se non ci sono raccolte

Microcopy giorno vuoto:

> Nessuna raccolta

### 11.6 Empty state calendario

Se non esistono eventi:

Titolo:

> Nessun calendario disponibile

Descrizione:

> Carica il PDF del calendario rifiuti per generare la vista mensile e settimanale.

Azione:

> Carica PDF

### 11.7 Warning dati estratti

Mostrare un alert sopra il calendario dopo ogni elaborazione automatica:

> I dati sono stati estratti automaticamente dal PDF. Verifica che date e tipologie siano corrette.

Azione opzionale:

> Gestisci tipologie

### 11.8 Interazione giorno

Cliccando su un giorno, mostrare un pannello o dialog con:

- data completa
- tipologie previste
- nota se non ci sono raccolte
- link a gestione tipologie

Microcopy senza raccolta:

> Per questo giorno non sono previste raccolte.

### 11.9 Errori calendario

| Caso | Messaggio |
|---|---|
| Impossibile caricare eventi | Impossibile caricare il calendario. Riprova. |
| Errore cambio periodo | Impossibile cambiare periodo. Riprova. |
| Dati incompleti | Alcuni eventi potrebbero non essere completi. Verifica il PDF originale. |

---

## 12. Upload PDF

### 12.1 Route

`/pdf/upload`

### 12.2 Obiettivo

Permettere all'utente di caricare il PDF del calendario rifiuti.

### 12.3 Layout

Contenuto principale:

- titolo: `Carica PDF`
- descrizione breve
- dropzone upload
- elenco requisiti file
- stato ultimo PDF caricato, se presente

### 12.4 Dropzone

La dropzone deve supportare:

- click per selezionare file
- drag and drop
- stato hover
- stato file selezionato
- stato upload in corso
- stato errore

Microcopy:

> Trascina qui il PDF oppure seleziona un file.

Help text:

> Usa il calendario rifiuti fornito dal tuo Comune.

### 12.5 Requisiti file

Mostrare in modo semplice:

- formato accettato: PDF
- dimensione massima indicativa: 20 MB
- un solo file alla volta

### 12.6 Validazioni

| Caso | Messaggio |
|---|---|
| File mancante | Seleziona un file PDF. |
| Formato non valido | Il file deve essere in formato PDF. |
| File troppo grande | Il PDF e' troppo grande. Carica un file piu' leggero. |
| Upload fallito | Impossibile caricare il PDF. Riprova. |
| PDF non leggibile | Il PDF e' stato caricato, ma non sembra leggibile. Prova con un altro file. |

### 12.7 Loading

Durante upload:

- disabilitare pulsante
- mostrare spinner
- mostrare progresso se disponibile

Microcopy:

> Caricamento PDF...

### 12.8 Successo

Toast:

> PDF caricato.

Redirect consigliato:

`/pdf/select-pages`

---

## 13. Selezione pagine PDF

### 13.1 Route

`/pdf/select-pages`

### 13.2 Obiettivo

Permettere all'utente di scegliere quali pagine del PDF elaborare.

### 13.3 Layout

Sezione superiore:

- titolo: `Seleziona le pagine`
- descrizione breve
- pulsanti: `Seleziona tutte`, `Deseleziona tutte`
- indicatore pagine selezionate

Area principale:

- griglia anteprime pagine
- checkbox per ogni pagina
- numero pagina

Footer sticky:

- numero pagine selezionate
- pulsante `Elabora calendario`

### 13.4 Microcopy

Descrizione:

> Seleziona solo le pagine che vuoi usare per generare il calendario.

Indicatore:

> 4 pagine selezionate

### 13.5 Card pagina PDF

Ogni card deve mostrare:

- anteprima pagina
- numero pagina
- checkbox
- stato selezionata/non selezionata

### 13.6 Validazioni

| Caso | Messaggio |
|---|---|
| Nessuna pagina selezionata | Seleziona almeno una pagina da elaborare. |
| Anteprima non disponibile | Anteprima non disponibile per questa pagina. |
| PDF non trovato | Il PDF non e' piu' disponibile. Caricalo di nuovo. |

### 13.7 Loading

Quando le anteprime vengono generate:

> Generazione anteprime...

Usare skeleton per le card pagina.

### 13.8 Successo

Quando l'utente avvia l'elaborazione:

Toast:

> Elaborazione avviata.

Redirect:

`/pdf/processing`

---

## 14. Elaborazione PDF

### 14.1 Route

`/pdf/processing`

### 14.2 Obiettivo

Mostrare lo stato di elaborazione del PDF.

### 14.3 Layout

Card o sezione centrale con:

- titolo
- descrizione
- progress indicator
- step corrente
- messaggio di attesa

### 14.4 Step visualizzati

Step consigliati:

1. Lettura PDF
2. Analisi pagine selezionate
3. Estrazione date
4. Estrazione tipologie rifiuti
5. Creazione calendario
6. Salvataggio dati

### 14.5 Microcopy

Titolo:

> Elaborazione del calendario

Descrizione:

> Stiamo leggendo il PDF e costruendo il calendario. Potrebbe richiedere qualche minuto.

Step corrente:

> Analisi delle pagine selezionate...

### 14.6 Successo

Titolo:

> Calendario generato

Descrizione:

> Abbiamo creato il calendario e le tipologie di rifiuti trovate nel PDF.

Azioni:

- `Apri calendario`
- `Gestisci tipologie`

Toast:

> Calendario generato.

### 14.7 Errore

Titolo:

> Elaborazione non riuscita

Descrizione:

> Non siamo riusciti a estrarre i dati dal PDF. Puoi riprovare o caricare un altro file.

Azioni:

- `Riprova`
- `Carica un altro PDF`

Errori specifici:

| Caso | Messaggio |
|---|---|
| Testo non trovato | Non abbiamo trovato testo leggibile nelle pagine selezionate. |
| Date non trovate | Non abbiamo trovato date valide nel PDF. |
| Tipologie non trovate | Non abbiamo trovato tipologie di rifiuti riconoscibili. |
| Errore salvataggio | I dati sono stati estratti, ma non salvati correttamente. Riprova. |

---

## 15. Tipologie rifiuti

### 15.1 Route

`/waste-types`

### 15.2 Obiettivo

Permettere all'utente di controllare, rinominare e creare tipologie di rifiuti.

### 15.3 Layout

Sezione superiore:

- titolo: `Tipologie rifiuti`
- descrizione breve
- pulsante `Aggiungi tipologia`

Area principale:

- lista o tabella tipologie
- nome originale estratto
- nome personalizzato
- colore associato
- azioni modifica

### 15.4 Tabella tipologie

Colonne:

| Colonna | Contenuto |
|---|---|
| Colore | Indicatore colore usato nel calendario. |
| Nome visualizzato | Nome usato nell'app e nei promemoria. |
| Nome originale | Nome trovato nel PDF, se disponibile. |
| Eventi | Numero eventi associati. |
| Azioni | Modifica, elimina se possibile. |

### 15.5 Azioni

L'utente puo':

- rinominare una tipologia
- cambiare colore
- creare una nuova tipologia
- eliminare una tipologia personalizzata non usata

Nota UX:

Se una tipologia e' usata da eventi calendario, evitare eliminazione diretta o chiedere conferma chiara.

### 15.6 Dialog modifica

Campi:

- nome visualizzato
- colore

Azioni:

- `Salva`
- `Annulla`

### 15.7 Dialog creazione

Campi:

- nome tipologia
- colore

Azioni:

- `Crea tipologia`
- `Annulla`

### 15.8 Validazioni

| Caso | Messaggio |
|---|---|
| Nome vuoto | Inserisci un nome per la tipologia. |
| Nome duplicato | Esiste gia' una tipologia con questo nome. |
| Colore mancante | Seleziona un colore. |
| Eliminazione non consentita | Questa tipologia e' usata nel calendario e non puo' essere eliminata. |

### 15.9 Empty state

Se non ci sono tipologie:

Titolo:

> Nessuna tipologia disponibile

Descrizione:

> Le tipologie vengono create automaticamente dopo l'elaborazione del PDF. Puoi anche crearne una manualmente.

Azioni:

- `Carica PDF`
- `Aggiungi tipologia`

### 15.10 Success feedback

Toast:

- `Tipologia aggiornata.`
- `Tipologia creata.`
- `Tipologia eliminata.`

---

## 16. Promemoria

### 16.1 Route

`/reminders`

### 16.2 Obiettivo

Permettere all'utente di configurare quando ricevere i promemoria.

### 16.3 Layout

Sezione superiore:

- titolo: `Promemoria`
- descrizione breve
- stato generale: attivi/non attivi

Contenuti:

- switch promemoria giorno prima
- orario promemoria giorno prima
- switch promemoria giorno stesso
- orario promemoria giorno stesso
- switch non inviare messaggi vuoti
- textarea messaggio personalizzato
- anteprima messaggio
- canali attivi
- pulsante salva

### 16.4 Impostazioni giorno prima

Campi:

- switch `Promemoria il giorno prima`
- time picker `Orario`

Microcopy:

> Ricevi un promemoria prima del giorno di raccolta.

Esempio:

> Giorno prima alle 20:00

### 16.5 Impostazioni giorno stesso

Campi:

- switch `Promemoria il giorno stesso`
- time picker `Orario`

Microcopy:

> Ricevi un promemoria il giorno della raccolta.

Esempio:

> Giorno stesso alle 07:30

### 16.6 Messaggi vuoti

Switch:

> Non inviare promemoria se non ci sono rifiuti da esporre

Help text:

> Se attivo, EcoMemo invia notifiche solo quando trova almeno una raccolta nel calendario.

### 16.7 Messaggio personalizzato

Textarea label:

> Messaggio del promemoria

Valore predefinito:

> Ricordati di mettere fuori {tipo_rifiuto}.

Help text:

> Usa {tipo_rifiuto} per inserire automaticamente i rifiuti previsti.

### 16.8 Anteprima messaggio

Mostrare una preview sotto la textarea.

Titolo:

> Anteprima

Esempio:

> Ricordati di mettere fuori Plastica e lattine.

Se non ci sono tipologie disponibili:

> L'anteprima sara' disponibile dopo aver generato il calendario.

### 16.9 Canali collegati

Mostrare stato Telegram e Discord:

| Canale | Stato possibile |
|---|---|
| Telegram | Configurato / Da configurare |
| Discord | Configurato / Da configurare |

Ogni canale deve avere un link:

- `Configura Telegram`
- `Configura Discord`

### 16.10 Validazioni

| Caso | Messaggio |
|---|---|
| Nessun promemoria attivo | Attiva almeno un promemoria oppure disattiva le notifiche. |
| Orario mancante | Seleziona un orario. |
| Messaggio vuoto | Inserisci il testo del messaggio. |
| Variabile mancante | Il messaggio non contiene {tipo_rifiuto}. Puoi salvarlo comunque, ma non mostrera' il tipo di rifiuto. |
| Nessun canale configurato | Configura almeno Telegram o Discord per ricevere i promemoria. |

### 16.11 Success feedback

Toast:

> Promemoria salvati.

### 16.12 Error feedback

Toast:

> Impossibile salvare i promemoria. Riprova.

---

## 17. Impostazioni

### 17.1 Route

`/settings`

### 17.2 Obiettivo

Raccogliere configurazioni generali e accessi rapidi ai canali di notifica.

### 17.3 Layout

Sezioni:

- Notifiche
- Istanza self-hosted
- Privacy e responsabilita'
- Account

### 17.4 Sezione Notifiche

Card:

- Telegram
- Discord

Ogni card mostra:

- stato configurazione
- ultimo test, se disponibile
- pulsante configura

### 17.5 Sezione Istanza self-hosted

Mostrare testo breve:

> Questa istanza e' self-hosted. I dati restano nell'ambiente in cui hai installato EcoMemo.

### 17.6 Sezione Account

Mostrare:

- email utente
- pulsante logout

Non includere gestione profilo complessa nella prima versione.

---

## 18. Configurazione Telegram

### 18.1 Route

`/settings/telegram`

### 18.2 Obiettivo

Permettere all'utente di configurare l'invio dei promemoria tramite Telegram.

### 18.3 Campi

| Campo | Tipo | Obbligatorio |
|---|---|---|
| Bot token | password/text masked | Si |
| Chat ID | text | Si |

### 18.4 Layout

Sezione principale:

- titolo: `Telegram`
- descrizione breve
- form configurazione
- pulsante salva
- pulsante messaggio di test
- stato ultimo test

### 18.5 Microcopy

Descrizione:

> Inserisci i dati del bot Telegram che vuoi usare per ricevere i promemoria.

Help text bot token:

> Token del bot Telegram creato dall'utente.

Help text chat ID:

> ID della chat in cui inviare i promemoria.

### 18.6 Azioni

- `Salva configurazione`
- `Invia messaggio di test`

Il pulsante di test deve essere disabilitato se la configurazione non e' completa.

### 18.7 Test riuscito

Toast:

> Messaggio Telegram inviato.

Stato pagina:

> Ultimo test riuscito.

### 18.8 Test fallito

Toast:

> Test Telegram non riuscito. Verifica token e chat ID.

### 18.9 Validazioni

| Caso | Messaggio |
|---|---|
| Token vuoto | Inserisci il bot token Telegram. |
| Chat ID vuoto | Inserisci il chat ID Telegram. |
| Configurazione non salvata | Salva la configurazione prima di inviare un test. |

---

## 19. Configurazione Discord

### 19.1 Route

`/settings/discord`

### 19.2 Obiettivo

Permettere all'utente di configurare l'invio dei promemoria in un canale Discord.

### 19.3 Campi

| Campo | Tipo | Obbligatorio |
|---|---|---|
| `DISCORD_BOT_TOKEN` | password/text masked | Si |
| `DISCORD_CHANNEL_ID` | text | Si |

### 19.4 Layout

Sezione principale:

- titolo: `Discord`
- descrizione breve
- form configurazione
- pulsante salva
- pulsante messaggio di test
- stato ultimo test

### 19.5 Microcopy

Descrizione:

> Inserisci i dati del bot Discord e del canale in cui vuoi ricevere i promemoria.

Help text bot token:

> Token del bot Discord autorizzato a scrivere nel canale scelto.

Help text channel ID:

> ID del canale Discord in cui inviare i promemoria.

### 19.6 Azioni

- `Salva configurazione`
- `Invia messaggio di test`

Il pulsante di test deve essere disabilitato se la configurazione non e' completa.

### 19.7 Test riuscito

Toast:

> Messaggio Discord inviato.

Stato pagina:

> Ultimo test riuscito.

### 19.8 Test fallito

Toast:

> Test Discord non riuscito. Verifica bot token e channel ID.

### 19.9 Validazioni

| Caso | Messaggio |
|---|---|
| Token vuoto | Inserisci `DISCORD_BOT_TOKEN`. |
| Channel ID vuoto | Inserisci `DISCORD_CHANNEL_ID`. |
| Configurazione non salvata | Salva la configurazione prima di inviare un test. |

---

## 20. Notifiche in-app

### 20.1 Tipi di feedback

Usare toast per feedback brevi.

Usare alert inline per problemi che l'utente deve leggere prima di procedere.

Usare dialog per conferme importanti.

### 20.2 Toast successo

| Evento | Messaggio |
|---|---|
| Login riuscito | Accesso effettuato. |
| Account creato | Account creato. |
| PDF caricato | PDF caricato. |
| Elaborazione avviata | Elaborazione avviata. |
| Calendario generato | Calendario generato. |
| Tipologia aggiornata | Tipologia aggiornata. |
| Promemoria salvati | Promemoria salvati. |
| Test Telegram riuscito | Messaggio Telegram inviato. |
| Test Discord riuscito | Messaggio Discord inviato. |

### 20.3 Toast errore

| Evento | Messaggio |
|---|---|
| Login fallito | Email o password non corretti. |
| Registrazione fallita | Impossibile creare l'account. Riprova. |
| Upload fallito | Impossibile caricare il PDF. Riprova. |
| Elaborazione fallita | Elaborazione non riuscita. |
| Salvataggio fallito | Impossibile salvare le modifiche. |
| Test Telegram fallito | Test Telegram non riuscito. |
| Test Discord fallito | Test Discord non riuscito. |

### 20.4 Alert permanenti

Usare alert permanenti per:

- dati estratti automaticamente da verificare
- nessun canale notifica configurato
- promemoria attivi ma calendario vuoto
- PDF caricato ma non ancora elaborato

---

## 21. Empty states

### 21.1 Dashboard senza dati

Titolo:

> Inizia caricando il calendario rifiuti

Descrizione:

> Carica il PDF del tuo Comune e scegli le pagine da usare per generare il calendario.

Azione:

> Carica PDF

### 21.2 Calendario vuoto

Titolo:

> Nessun calendario disponibile

Descrizione:

> Dopo aver caricato ed elaborato il PDF, qui vedrai i giorni di raccolta.

Azione:

> Carica PDF

### 21.3 Tipologie vuote

Titolo:

> Nessuna tipologia trovata

Descrizione:

> Le tipologie vengono create automaticamente dal PDF. Puoi anche aggiungerle manualmente.

Azioni:

- `Carica PDF`
- `Aggiungi tipologia`

### 21.4 Promemoria senza calendario

Titolo:

> Genera prima il calendario

Descrizione:

> I promemoria usano i dati del calendario. Carica ed elabora un PDF prima di configurarli.

Azione:

> Carica PDF

### 21.5 Notifiche non configurate

Titolo:

> Nessun canale configurato

Descrizione:

> Configura Telegram o Discord per ricevere i promemoria.

Azioni:

- `Configura Telegram`
- `Configura Discord`

---

## 22. Error states dettagliati

### 22.1 Errori autenticazione

| Caso | Messaggio |
|---|---|
| Credenziali errate | Email o password non corretti. |
| Account non trovato | Nessun account trovato con questa email. |
| Email gia' usata | Esiste gia' un account con questa email. |
| Sessione scaduta | La sessione e' scaduta. Effettua di nuovo il login. |

### 22.2 Errori PDF

| Caso | Messaggio |
|---|---|
| File non PDF | Il file deve essere in formato PDF. |
| File troppo grande | Il PDF e' troppo grande. |
| File corrotto | Il PDF non puo' essere letto. Prova con un altro file. |
| Nessuna pagina selezionata | Seleziona almeno una pagina. |
| Testo non estratto | Non abbiamo trovato testo leggibile nel PDF. |
| Elaborazione interrotta | L'elaborazione si e' interrotta. Riprova. |

### 22.3 Errori calendario

| Caso | Messaggio |
|---|---|
| Eventi non caricati | Impossibile caricare gli eventi del calendario. |
| Dati mancanti | Alcuni dati del calendario risultano incompleti. |
| Nessuna data trovata | Non abbiamo trovato date valide nelle pagine selezionate. |

### 22.4 Errori promemoria

| Caso | Messaggio |
|---|---|
| Orario mancante | Seleziona un orario per il promemoria. |
| Messaggio vuoto | Inserisci un messaggio. |
| Nessun canale | Configura almeno un canale di notifica. |
| Invio fallito | Impossibile inviare il promemoria. |

---

## 23. Conferme e dialog

### 23.1 Sostituzione PDF

Quando l'utente carica un nuovo PDF mentre esiste gia' un calendario:

Titolo:

> Sostituire il calendario?

Descrizione:

> Il nuovo PDF potra' aggiornare eventi, pagine selezionate e tipologie rifiuti. I promemoria resteranno configurati.

Azioni:

- `Sostituisci PDF`
- `Annulla`

### 23.2 Eliminazione tipologia

Titolo:

> Eliminare tipologia?

Descrizione:

> Questa azione rimuove la tipologia personalizzata. Non potrai usarla nei promemoria.

Azioni:

- `Elimina`
- `Annulla`

Se la tipologia e' usata nel calendario:

> Questa tipologia e' usata da eventi calendario e non puo' essere eliminata.

### 23.3 Logout

Il logout puo' essere immediato, senza dialog, salvo modifiche non salvate.

Toast:

> Logout effettuato.

---

## 24. Stati loading specifici

| Area | Loading UI |
|---|---|
| Dashboard | Skeleton card riepilogo. |
| Calendario | Skeleton griglia calendario. |
| Upload | Spinner sul pulsante e stato upload. |
| Anteprime PDF | Skeleton card pagina. |
| Elaborazione | Progress indicator e step corrente. |
| Tipologie | Skeleton righe tabella. |
| Promemoria | Skeleton form o disabled form breve. |
| Impostazioni | Skeleton card canali. |

Regola:

Non mostrare mai una pagina completamente vuota durante il caricamento.

---

## 25. Responsive design

### 25.1 Desktop

Breakpoint indicativo:

- sidebar visibile
- griglie piu' ampie
- calendario mensile completo
- anteprime PDF in griglia

### 25.2 Tablet

Indicazioni:

- sidebar compatta o top navigation
- calendario ancora visibile in griglia
- card in due colonne dove possibile

### 25.3 Mobile

Indicazioni:

- navigazione in menu laterale
- layout a colonna singola
- calendario mensile semplificato
- vista settimanale prioritaria se il mese e' troppo denso
- footer sticky per azioni importanti nella selezione pagine

### 25.4 Calendario mobile

Su mobile, evitare celle troppo piene.

Ogni giorno deve mostrare:

- numero giorno
- massimo 1 o 2 badge
- indicatore `+ altre` se necessario

Tap su giorno:

- apre dettaglio giornata

---

## 26. Accessibilita'

Requisiti minimi:

- contrasto leggibile
- focus state visibile
- label associate ai campi
- pulsanti con testo chiaro
- icone non usate da sole senza tooltip o label
- errori form vicini al campo
- navigazione da tastiera
- stati loading annunciabili

Per i colori delle tipologie rifiuti:

- non usare solo il colore per distinguere
- mostrare sempre anche il nome della tipologia

---

## 27. Regole per il calendario

### 27.1 Visualizzazione eventi

Ogni evento deve mostrare:

- nome tipologia rifiuto
- colore associato

Se ci sono piu' eventi nello stesso giorno:

- mostrare badge multipli
- comprimere se lo spazio e' limitato

### 27.2 Giorno corrente

Il giorno corrente deve essere evidenziato in modo leggero.

### 27.3 Giorni senza raccolta

Non evidenziare eccessivamente i giorni vuoti.

Nella vista dettaglio giorno mostrare:

> Nessuna raccolta prevista.

---

## 28. Regole per le tipologie rifiuti

### 28.1 Colori

Ogni tipologia deve avere un colore stabile.

Colori suggeriti:

| Tipologia | Colore indicativo |
|---|---|
| Organico | Verde |
| Carta | Blu |
| Plastica | Giallo |
| Vetro | Teal |
| Secco | Grigio |
| Verde | Verde scuro |

I colori possono essere modificati dall'utente.

### 28.2 Nomi

Il sistema deve distinguere:

- nome originale estratto dal PDF
- nome visualizzato scelto dall'utente

Il calendario e i promemoria devono usare il nome visualizzato.

---

## 29. Regole per i promemoria

### 29.1 Anteprima messaggio

L'utente deve vedere sempre una preview del messaggio finale.

Esempio con variabile:

Template:

> Ricordati di mettere fuori {tipo_rifiuto}.

Preview:

> Ricordati di mettere fuori Plastica e lattine.

### 29.2 Promemoria senza raccolta

Se l'opzione `Non inviare promemoria se non ci sono rifiuti da esporre` e' attiva:

- nessun messaggio viene inviato nei giorni senza raccolta

Se l'opzione e' disattivata:

- il sistema puo' inviare un messaggio anche nei giorni senza raccolta

Messaggio suggerito:

> Nessuna raccolta prevista per domani.

### 29.3 Canali

L'utente deve capire chiaramente quali canali sono pronti.

Esempi badge:

- Telegram configurato
- Discord configurato
- Telegram da configurare
- Discord da configurare

---

## 30. Prima esperienza utente

Quando l'utente entra per la prima volta:

1. vede dashboard vuota
2. capisce che deve caricare un PDF
3. clicca `Carica PDF`
4. seleziona il file
5. sceglie le pagine
6. avvia l'elaborazione
7. vede il calendario
8. controlla le tipologie
9. configura i promemoria
10. testa Telegram o Discord

La UI deve rendere questo percorso evidente senza creare un wizard troppo rigido.

---

## 31. Checklist per Claude Design

Generare UI per queste schermate:

- Login
- Registrazione
- Dashboard vuota
- Dashboard con calendario generato
- Upload PDF
- Selezione pagine PDF
- Elaborazione PDF
- Calendario mensile
- Calendario settimanale
- Dettaglio giorno
- Tipologie rifiuti
- Dialog modifica tipologia
- Promemoria
- Impostazioni
- Configurazione Telegram
- Configurazione Discord
- Stati errore principali
- Stati vuoti principali

La UI deve essere coerente tra desktop e mobile.

---

## 32. Cosa evitare

Evitare:

- landing page pubblicitaria
- hero section grande
- troppe card annidate
- testi lunghi nelle schermate
- UI troppo colorata
- calendario illeggibile su mobile
- pulsanti generici
- stati vuoti senza azione
- errori tecnici non comprensibili
- icone senza label quando l'azione non e' ovvia

---

## 33. Sintesi finale

EcoMemo deve sembrare una piccola app utile, affidabile e facile da installare.

La UI deve guidare l'utente verso tre risultati:

1. caricare e processare il PDF
2. verificare il calendario generato
3. ricevere promemoria corretti su Telegram o Discord

Ogni schermata deve ridurre ambiguita', mostrare lo stato corrente e dare all'utente una prossima azione chiara.

