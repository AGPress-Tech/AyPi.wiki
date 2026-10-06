# AyPi – Struttura applicativa e moduli software

## Panoramica

**AyPi** è una piattaforma software sviluppata per centralizzare e semplificare la gestione di diversi processi aziendali, integrando strumenti dedicati alla produzione, alla manutenzione, alla qualità, alla pianificazione, alla logistica e alle attività amministrative.
L'applicazione costituisce un punto di accesso unico a moduli sviluppati principalmente in **Microsoft Access**, **Microsoft Excel** e tramite **addon proprietari AyPi**, con l'obiettivo di ridurre la frammentazione delle informazioni e rendere più immediata la consultazione dei dati aziendali.
La struttura è organizzata in differenti aree funzionali.

---

# 1. Moduli

### Valutazione Fornitori
Modulo AyPi sviluppato in Microsoft Access per la valutazione delle performance dei fornitori.
Il sistema consente di assegnare e monitorare indicatori di valutazione sulla base di diversi parametri, tra cui:

- puntualità delle consegne;
- conformità della fornitura;
- stato della merce al momento della consegna.

Il modulo permette inoltre di individuare i fornitori considerati critici e quelli per i quali possono essere necessari interventi migliorativi, azioni correttive o valutazioni relative alla loro sostituzione.

### DDT Fornitori
Modulo AyPi sviluppato in Microsoft Access dedicato alla gestione e alla consultazione dei **Documenti di Trasporto dei fornitori**, con integrazione tra le attività di magazzino e la gestione degli ordini.
Consente di mantenere una tracciabilità più ordinata della documentazione relativa alle forniture e ai materiali in ingresso.

### Gestione Manutenzioni
Modulo AyPi sviluppato in Microsoft Access per la gestione delle attività di manutenzione degli impianti e delle macchine presenti nei diversi reparti produttivi.
Permette di registrare e monitorare:

- manutenzioni ordinarie;
- manutenzioni straordinarie;
- informazioni anagrafiche e tecniche relative alle macchine;
- storico degli interventi.

### Strumenti di Misura
Modulo AyPi sviluppato in Microsoft Access dedicato alla gestione degli strumenti di misura aziendali.
Il sistema permette di visualizzare:

- informazioni e caratteristiche degli strumenti;
- ultime tarature effettuate;
- tarature programmate;
- strumenti con taratura prossima alla scadenza.

Il modulo supporta quindi il controllo e la tracciabilità della strumentazione utilizzata nei processi di misura e controllo qualità.

### Gestione Stampi
Modulo AyPi sviluppato in Microsoft Excel per la gestione delle informazioni relative agli stampi e alle attrezzature.
Consente di registrare interventi quali:

- ricostruzioni;
- modifiche;
- ripassi;
- attività di ripristino o manutenzione.

Il modulo è inoltre utilizzato come supporto ai processi di certificazione, permettendo di raccogliere i dati necessari alla valutazione dell'efficienza nella realizzazione e gestione delle attrezzature.

### Gestione Morsetti
Modulo AyPi sviluppato in Microsoft Access per la gestione dei morsetti utilizzati nei processi produttivi.
Consente di centralizzare informazioni, documentazione e allegati tecnici associati ai singoli componenti.

### Utensili e Attrezzature
Modulo AyPi sviluppato in Microsoft Access per la gestione degli utensili e delle attrezzature di produzione.
Attualmente il sistema è principalmente dedicato al reparto **Torneria**, ma la struttura è progettata per poter essere estesa anche agli altri reparti aziendali.

### Ticket Support
Addon AyPi dedicato alla gestione delle segnalazioni di carattere informatico.
Consente di:

- aprire nuove segnalazioni;
- classificare problematiche e richieste;
- monitorare lo stato di avanzamento;
- mantenere uno storico degli interventi;
- effettuare analisi aggregate sulle problematiche segnalate.

L'obiettivo è fornire una gestione strutturata e tracciabile delle attività di supporto IT.

---

# 2. Programmi di pianificazione

Questa sezione comprende i precedenti strumenti di pianificazione sviluppati in Microsoft Excel.
I relativi sistemi sono progressivamente destinati a essere sostituiti dal nuovo **Pianificatore AyPi**, progettato per centralizzare le attività di programmazione.
Sono presenti strumenti di pianificazione dedicati a:

- Ufficio Tecnico;
- Officina Meccanica;
- Stampaggio;
- Tranceria;
- Torneria;
- Magazzino;
- Consegne.

Ogni file è stato sviluppato per supportare le specifiche esigenze operative del reparto di riferimento.

---

# 3. Articoli e documentazione tecnica

L'area **Articoli** permette di accedere alla documentazione tecnica e produttiva associata ai prodotti e alle lavorazioni aziendali.
Comprende le seguenti sezioni.

### Tavole e Disegni
Accesso alla cartella contenente tavole tecniche, disegni e relativa documentazione progettuale.

### Cicli di Lavorazione
Accesso alla documentazione relativa ai cicli produttivi e alle sequenze operative associate agli articoli.

### Schede Montaggio Stampi
Archivio delle schede e delle istruzioni necessarie per il corretto montaggio degli stampi.

### Schede Difetti di Produzione
Archivio dedicato alla registrazione e alla consultazione dei difetti riscontrati durante i processi produttivi.

### Schede Attrezzaggio
Addon AyPi dedicato alla gestione delle schede di attrezzaggio delle macchine.

Attualmente il sistema comprende le schede relative a:

- macchine transfer;
- centri di lavoro verticali.

L'obiettivo futuro è estendere il sistema di gestione delle schede di attrezzaggio a tutte le macchine presenti nei diversi reparti produttivi.

### Registrazioni Progettazione
Addon AyPi dedicato alla registrazione e alla tracciabilità delle attività di progettazione.
Permette di monitorare progetti ordinari e speciali, registrando le differenti fasi di sviluppo delle attrezzature o dei prodotti associati.

### Inventario Magazzino
Addon AyPi dedicato alla gestione semi-automatica del magazzino.
Il sistema integra funzionalità per:

- allocazione virtuale automatica dei materiali;
- gestione delle ubicazioni;
- supporto alle operazioni di prelievo;
- ottimizzazione dei percorsi e delle logiche di prelievo tramite algoritmi proprietari sviluppati specificamente per le esigenze aziendali.

---

# 4. Produzione

La sezione **Produzione** comprende gli strumenti utilizzati per la registrazione delle attività produttive dei principali reparti.

### Registrazione Stampaggio
Modulo Microsoft Excel per la registrazione dei dati di produzione del reparto Stampaggio.

### Registrazione Tranceria
Modulo Microsoft Excel per la registrazione dei dati di produzione del reparto Tranceria.

### Registrazione Torneria
Modulo Microsoft Excel per la registrazione dei dati di produzione del reparto Torneria.
Questi strumenti permettono di mantenere una registrazione strutturata delle attività svolte e dei relativi dati produttivi.

---

# 5. Robot e automazione

La sezione **Robot** è dedicata al monitoraggio delle isole robotizzate collegate ad AyPi.

### Stato Robot 21D500
Addon AyPi per la visualizzazione dello stato operativo dell'isola robotizzata associata alla macchina **21D500**.

### Stato Robot 21D600
Addon AyPi per la visualizzazione dello stato operativo dell'isola robotizzata associata alla macchina **21D600**.

### Stato Robot 21D850
Addon AyPi per la visualizzazione dello stato operativo dell'isola robotizzata associata alla macchina **21D850**.

### Verifica Connessioni
Addon AyPi dedicato al controllo della raggiungibilità delle isole robotizzate presenti sulla rete aziendale.

La funzione permette inoltre di effettuare verifiche tramite **MAC address** in presenza di configurazioni di rete con IP Override o variazioni dell'indirizzamento IP.

---

# 6. Calcolatore

Addon AyPi progettato per il calcolo di parametri tecnici relativi agli utensili.
Il sistema consente di ricavare i principali parametri di lavorazione partendo dai dati presenti nei cataloghi utensili, velocizzando le operazioni di impostazione e consultazione.

---

# 7. Utilities

La sezione **Utilities** raccoglie strumenti complementari sviluppati per automatizzare operazioni ricorrenti e semplificare alcune attività quotidiane.

### Elenca File
Addon AyPi per l'analisi del contenuto di una cartella.
Consente di ottenere un elenco strutturato dei file individuati e di esportare i risultati in Microsoft Excel.

**Stato di sviluppo:** sono previsti interventi di ottimizzazione delle prestazioni durante l'elaborazione di cartelle particolarmente estese.

### Batch Rinomina
Addon AyPi dedicato alla rinomina multipla di file.
Il sistema è stato progettato per garantire un elevato livello di flessibilità nella definizione delle regole di rinomina.

**Stato di sviluppo:** sono previsti interventi di ottimizzazione delle prestazioni in presenza di grandi quantità di file.

### Generatore QR
Addon AyPi per la generazione di:

- codici QR;
- codici a barre.

Può essere utilizzato come strumento di supporto per identificazione, etichettatura e condivisione rapida di informazioni.

### Confronta Cartelle
Addon AyPi progettato per confrontare il contenuto di due cartelle e individuare eventuali differenze tra file e strutture.

**Stato di sviluppo:** sono previsti interventi di ottimizzazione delle prestazioni per l'analisi di directory particolarmente complesse.

### Gerarchia
Addon AyPi per l'analisi approfondita della struttura di una cartella e delle relative sottocartelle.
Il sistema consente di rappresentare la gerarchia completa dei contenuti e permette di esportare la scansione in formato **HTML**.
L'esportazione consente di:

- consultare successivamente la struttura rilevata;
- proseguire l'analisi da dispositivi differenti;
- conservare una fotografia della struttura come riferimento o backup.

### Pianificazione Produzione
Addon AyPi basato su una rappresentazione **Gantt**, progettato per la pianificazione delle attività produttive dei diversi reparti.
Rappresenta il sistema destinato a centralizzare e progressivamente sostituire i precedenti strumenti di pianificazione basati su file Excel separati.

### Calendario Dipendenti
Addon AyPi dedicato alla gestione del calendario del personale.
Permette di gestire e monitorare:

- ferie;
- permessi;
- malattie;
- straordinari;
- ore residue;
- chiusure aziendali;
- altre tipologie di assenza o presenza previste dall'organizzazione.

Il sistema permette inoltre di strutturare il processo di richiesta e gestione delle assenze.

### Gestione Acquisti
Addon AyPi dedicato alla gestione delle richieste di acquisto e delle richieste di intervento.
Le richieste possono essere inserite dagli utenti e successivamente sottoposte alla verifica e all'approvazione dei responsabili autorizzati.

---

# 8. Componenti aggiuntivi

## AyPi Excel Addon
L'applicazione mette a disposizione un collegamento per il download dell'**Addon AyPi per Microsoft Excel**.
L'estensione contiene formule, macro e funzioni personalizzate sviluppate per supportare specifiche attività aziendali e automatizzare operazioni ricorrenti all'interno dei fogli Excel.

## Timer e cronometri
AyPi integra strumenti personalizzati per la gestione di timer e cronometri direttamente all'interno dell'applicazione.
Queste funzionalità possono essere utilizzate come supporto alle attività operative e alla misurazione dei tempi.

## Meteo
L'applicazione comprende inoltre una sezione dedicata alla consultazione delle informazioni meteorologiche direttamente dall'interfaccia AyPi.

---

# 9. Modalità grafica Blue Archive

Oltre all'interfaccia aziendale standard, AyPi dispone di una modalità grafica alternativa denominata **Blue Archive Custom**.
Questa modalità utilizza un layout grafico differente per gran parte dell'applicazione e introduce elementi visivi e interattivi aggiuntivi.
Tra questi è presente un **bot interattivo**, attualmente disponibile in due differenti stili grafici e dotato di animazioni personalizzate.
L'architettura è stata pensata anche in previsione di una possibile futura evoluzione del bot verso funzionalità basate su intelligenza artificiale.

### Cambio modalità grafica
La modalità grafica può essere modificata tramite il tasto **F4**.
Per autorizzare il passaggio dall'interfaccia standard **AGPress** alla modalità **Blue Archive Custom** viene richiesta una password dedicata.

### Menu animazioni
Quando la modalità Blue Archive Custom è attiva, il tasto **F6** permette di visualizzare un menu dedicato alla gestione e alla selezione delle animazioni disponibili per i due bot presenti nell'applicazione.

---

# 10. Funzioni amministrative

AyPi integra alcune funzionalità riservate agli utenti amministratori, progettate per semplificare la manutenzione e la riconfigurazione dell'applicazione.

### Modalità Admin
Premendo il tasto **F2** viene attivata la modalità amministratore.
Una volta abilitata, è possibile utilizzare il tasto destro sui pulsanti configurabili dell'applicazione per visualizzare una funzione dedicata alla sostituzione del file associato.
Questa modalità permette quindi di aggiornare determinati collegamenti e risorse utilizzate da AyPi **senza dover modificare direttamente il codice sorgente dell'applicazione**.
Il sistema facilita la manutenzione dell'ambiente operativo e rende più semplice sostituire file, documenti o applicativi collegati in caso di aggiornamenti o variazioni della struttura aziendale.

---

# 11. Evoluzione del progetto

AyPi è stato progettato come una piattaforma modulare e progressivamente espandibile.
L'obiettivo è centralizzare all'interno di un'unica interfaccia strumenti che in precedenza erano distribuiti tra differenti applicazioni, file Excel, database Access, cartelle di rete e utility dedicate.
L'evoluzione del progetto prevede progressivamente:

- maggiore integrazione tra i diversi moduli;
- centralizzazione dei dati;
- sostituzione degli strumenti di pianificazione separati con il Pianificatore AyPi;
- estensione delle schede di attrezzaggio a un numero maggiore di macchine;
- ampliamento delle funzioni di monitoraggio e automazione;
- ottimizzazione delle utility che elaborano grandi quantità di file;
- sviluppo di nuove funzionalità per il bot interattivo;
- introduzione di ulteriori automatismi e strumenti di analisi.

AyPi si configura quindi non come un singolo programma, ma come un **ecosistema software modulare per la gestione e la digitalizzazione dei processi aziendali**.