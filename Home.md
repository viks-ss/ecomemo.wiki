# EcoMemo — Riepilogo del progetto

## Cos'è

EcoMemo è un'applicazione web **open source e self-hosted** che trasforma il calendario comunale della raccolta differenziata — quasi sempre distribuito in PDF, poco pratico da consultare — in un calendario digitale personale con promemoria automatici su Telegram e Discord.

L'utente carica una sola volta il PDF fornito dal proprio Comune; l'app estrae automaticamente le date di raccolta e le tipologie di rifiuto, genera un calendario consultabile e invia notifiche nei momenti giusti, senza bisogno di controllare manualmente un foglio stampato o un PDF ogni settimana.

## Il problema che risolve

I calendari comunali della raccolta rifiuti sono quasi sempre pensati per essere stampati e affissi in casa, non per essere consultati comodamente:

- sono PDF multi-pagina, spesso con più mesi affiancati nella stessa pagina, poco leggibili da smartphone;
- non si integrano con nessun calendario digitale o sistema di notifica;
- richiedono all'utente di ricordarsi da solo quale rifiuto esporre e quando, spesso sbagliando o dimenticando.

Il risultato tipico è la raccolta mancata, il sacchetto sbagliato esposto nel giorno sbagliato, o il tempo perso a decifrare il PDF ogni volta.

## L'impatto

- **Meno raccolte mancate**: un promemoria puntuale il giorno prima e/o il giorno stesso riduce drasticamente le dimenticanze.
- **Meno errori di differenziazione**: sapere esattamente quale tipologia va esposta in un dato giorno riduce la contaminazione tra le frazioni di rifiuto.
- **Autonomia e privacy**: essendo self-hosted, ogni famiglia o piccola community installa la propria istanza e resta piena proprietaria dei propri dati, senza dipendere da un servizio terzo o da un abbonamento.
- **Riutilizzabilità**: qualsiasi Comune o consorzio che distribuisce un calendario in PDF può, in teoria, essere gestito con lo stesso strumento, senza integrazioni dedicate.

## Requisiti funzionali principali

Il flusso centrale dell'applicazione è:

> Registrazione/Login → Caricamento PDF → Selezione pagine → Elaborazione automatica → Calendario → Personalizzazione tipologie → Promemoria → Notifiche

Nel dettaglio, l'app permette di:

- **Account personale**: registrazione e accesso con semplice email e password (nessun login social, nessun recupero password nella prima versione — ambito volutamente minimale per un tool self-hosted a uso domestico).
- **Caricare il calendario in PDF**: upload del file, anteprima delle singole pagine e selezione manuale di quelle da elaborare (utile per escludere pagine introduttive o mesi già passati).
- **Estrazione automatica dei dati**: al termine dell'elaborazione, l'app individua da sola le date di raccolta e le tipologie di rifiuto associate a ciascun giorno, avvisando l'utente che i dati sono estratti automaticamente e potrebbero richiedere una verifica.
- **Consultare il calendario**: vista mensile e settimanale, con indicazione delle tipologie di rifiuto previste per ogni giorno e navigazione tra i periodi.
- **Personalizzare le tipologie di rifiuto**: rinominare le categorie estratte dal PDF (es. "PLASTICA/LATTINE" → "Plastica e lattine"), assegnare un colore, o crearne di nuove manualmente.
- **Configurare i promemoria**: attivare un avviso il giorno prima e/o il giorno stesso della raccolta, con orario personalizzato, testo del messaggio personalizzabile (con variabile dinamica per il tipo di rifiuto) e possibilità di non inviare nulla nei giorni senza raccolta.
- **Ricevere notifiche su Telegram e/o Discord**: collegamento di un bot per ciascun canale, con invio di un messaggio di test per verificare la configurazione prima di affidarsi ai promemoria reali.
- **Sostituire il calendario**: caricare un nuovo PDF (es. l'anno successivo) aggiorna automaticamente eventi e tipologie, mantenendo la configurazione dei promemoria già impostata.

## Impostazione tecnica, in breve

Senza entrare nei dettagli implementativi: EcoMemo è un'applicazione **open source**, pensata per essere **self-hosted** — ognuno la installa e la esegue sul proprio server, mantenendo i propri dati nel proprio ambiente. È costruita su **Next.js** (React) con **Tailwind CSS** e componenti **shadcn/ui** per l'interfaccia, un database **SQLite** locale per la persistenza (scelto per semplicità e portabilità in un contesto self-hosted), e librerie dedicate per la lettura e l'anteprima dei PDF. L'autenticazione è gestita con **NextAuth.js**.

## Stato del progetto

Le tre fasi di sviluppo pianificate sono complete: impostazione tecnica del progetto, interfaccia utente statica con autenticazione reale, ed infine i processi di backend — estrazione dati dal PDF, API applicative e invio effettivo dei promemoria su Telegram e Discord.
