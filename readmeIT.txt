=====================================================================
  AriaBot v8.3 — Guida per l'utente
  Sviluppato da SMaSeR · 2026
=====================================================================


COS'È ARIABOT?
───────────────
AriaBot è un assistente di automazione progettato specificamente per
La Prisión. Permette di registrare e riprodurre sequenze di azioni,
eseguire autoclick e accedere alle guide e alle mappe del gioco
senza lasciare la schermata.

Gli strumenti generali di AriaBot non richiedono che La Prisión sia installato o avviato. Turno auto analizza l'area client visibile della finestra attiva; Tradimento e Multifinestra sono destinati a Prison Legacy. Premi F12 prima di cambiare attività per interrompere le automazioni.


RACCOMANDAZIONI PRIMA DI INIZIARE
───────────────────────────────────
► Per Multifinestra usa il gioco in modalità finestra e mantieni
  visibile il client attivo. Evita che altre applicazioni coprano le
  icone. Le sequenze a coordinate richiedono una geometria costante.

► Se lasci il bot funzionare senza sorveglianza, IGNORA la chat di
  gioco. I messaggi di altri giocatori possono spostare il mouse o
  la tastiera e desincronizzare le sequenze.

► Avvia AriaBot come Amministratore (l'installer lo fa automatica-
  mente). Se i tasti rapidi non rispondono, verifica di avere i
  permessi di amministratore.


INSTALLAZIONE
──────────────
1. Avvia AriaBot_Setup.exe e segui la procedura guidata.
2. Scegli la cartella di installazione (predefinita in Programmi).
3. Opzionale: crea un collegamento sul Desktop e/o nel menu Start.
4. Al termine puoi avviare il programma direttamente dall'installer.

Il programma crea automaticamente nella sua cartella di installazione:
  · Secuencias.json  → le tue sequenze registrate
  · hotkeys.json     → la tua configurazione dei tasti rapidi
  · settings.json    → la tua impostazione della lingua
  · templates\       → immagini catturate per la verifica delle sequenze
  · changelog.txt    → cronologia delle modifiche (scaricata agli aggiornamenti)
  · _update.bat      → file temporaneo che appare e scompare durante
                       gli aggiornamenti automatici (normale, non eliminare)


INTERFACCIA PRINCIPALE
────────────────────────
La finestra è divisa in due aree:

  PANNELLO SINISTRO (sidebar)
  · Stato in tempo reale di ogni funzione attiva.
  · Legenda dei tasti rapidi configurati.
  · Accesso rapido a Bandiere, Guida e Mappa.
  · Pulsante ⚙ Opzioni per configurare i tasti e la lingua.

  PANNELLO DESTRO
  · Configurazione generale (intervallo autoclick, velocità del mouse,
    modalità one loop, registrazione).
  · Immagini salvate → gestione dei modelli di riconoscimento.
  · Sequenze di passi → registrare, modificare ed eseguire macro.
  · Registro in tempo reale → storico di tutte le azioni del programma.


FUNZIONALITÀ
─────────────

1. ESEGUI / ARRESTA SEQUENZA (F3 per impostazione predefinita)
   Avvia la sequenza attiva con il tasto rapido e la arresta premendolo
   di nuovo. Il tasto può essere cambiato in Opzioni e il pulsante
   principale mostra sempre il tasto assegnato.

2. AUTOCLICK CONTINUO (F5 per impostazione predefinita)
   Esegue clic in modo continuo mentre è attivo. Configura l'intervallo
   nel campo "Intervallo Autoclick (s)" nel pannello superiore.
   Premi di nuovo il tasto per fermarlo.

   BLOCCA IL MOUSE DURANTE L'AUTOCLICK:
   Attiva la casella "Blocca il mouse durante l'Autoclick" nel pannello
   di stato per fissare il cursore nella posizione registrata mentre
   l'autoclick è in esecuzione. Utile quando altre azioni di sistema
   potrebbero spostare il puntatore.

3. REGISTRAZIONE SEQUENZE (F7 per impostazione predefinita)
   · Premi F7 per avviare la registrazione.
   · Esegui le azioni che vuoi automatizzare (clic, tasti,
     attese, movimenti del mouse).
   · Premi di nuovo F7 per fermare la registrazione.
   · La sequenza viene salvata ed è pronta per essere eseguita.
   · Puoi avere più sequenze e passare da una all'altra tramite
     il menu a tendina in alto.
   · Ogni passo può essere modificato: cambiare il tempo di attesa,
     assegnare un'immagine di verifica, riordinare o eliminare passi.
   · Puoi aggiungere pause statiche tra i passi con il pulsante
     "Aggiungi Pausa Statica" situato accanto al pulsante di esecuzione.

4. CATTURA IMMAGINE (F8 per impostazione predefinita)
   Seleziona una regione dello schermo per salvarla come modello.
   Queste immagini vengono usate come condizioni di verifica nei passi
   delle sequenze: il bot verifica che l'immagine sia sullo schermo
   prima di eseguire quel passo. Se non la rileva, può riprovare o
   saltare il passo in base alla configurazione.
   · Premi Escape per annullare la cattura senza selezionare nulla.
   · Usa F8 per creare modelli catturandoli dallo schermo.

5. BANDIERE (F9 per impostazione predefinita)
   Apre il Generatore di Bandiere integrato. Ora include le icone e
   le emoticon originali del gioco, colori RGB, gradienti ed effetti,
   modifica visuale e caricamento rapido con doppio clic.

6. GUIDA DELLA PRIGIONE (F10 per impostazione predefinita)
   Apre la guida completa del gioco direttamente all'interno di AriaBot,
   senza dover cambiare finestra. Include le categorie Munizioni, Cucina,
   Chimica, Gioielleria, Abilità, Abbigliamento, Meccanica, Cucito,
   Carlito-Corazza e Salita di Livello.
   Crediti: www.gentelaprision.es

7. MAPPA DELLA PRIGIONE (F11 per impostazione predefinita)
   F11 apre direttamente la Mappa principale. La Mappa vecchia mantiene
   la vista classica con legenda, ricerca stanze e coordinate.
   · Ricerca in tempo reale di stanze, nemici, PNG e oggetti, senza accenti,
     con filtro facoltativo del livello dei nemici.
   · Seleziona un risultato o una stanza per consultarne i dettagli.
   · Rotella o +/−: zoom; trascina: sposta; Adatta: mappa intera.
   · Imposta partenza, scegli un’altra stanza e Traccia percorso. I
     collegamenti non confermati sono esclusi di default. Cancella percorso azzera.
   · Dati comunitari: accesso e bottino non garantiti. Vedi Dati e crediti.
   Crediti della mappa vecchia: www.gentelaprision.es

8. FERMA TUTTO (F12 per impostazione predefinita)
   Ferma immediatamente tutte le automazioni attive, incluso il turno auto. Pulsante di emergenza.


TURNO AUTO, TRADIMENTO E MULTIFINESTRA
──────────────────────────────────────
Turno auto (Ctrl+R per impostazione predefinita)
· Seleziona Turno auto o usa il tasto rapido per iniziare il controllo.
  Senza Tradimento e Multifinestra rileva ATTACCO nella finestra attiva,
  attende 0,30 s e invia Ctrl+R; ripete ogni 6 s se l'icona resta visibile.
  Il cambio di focus riavvia l'attesa. Non servono PNG esterni.
· Tradimento: selezionalo con Turno auto in Prison Legacy. ATTACCO + OFF
  nella stessa cattura invia Ctrl+T (passa il turno). ATTACCO + ON oppure
  ATTACCO senza OFF invia Ctrl+R. OFF o ON da soli non inviano comandi.
  Senza Multifinestra mantiene i tempi normali.
· Multifinestra: selezionalo con Turno auto; Tradimento è facoltativo.
  Porta manualmente in primo piano il client che ha il turno.
  Un rilevamento valido invia il comando senza l'attesa iniziale di
  0,30 s. Dopo un invio riuscito attende 2 s e passa al client successivo.
  Non cambia finestra dopo 6 s di attesa o in caso di invio fallito.
· Stordimento: solo con Multifinestra, come prima azione di ogni visita
  a un client. L'icona ha priorità su ATTACCO e Tradimento e invia Ctrl+T
  anche senza ATTACCO. Non si ripete come seconda azione della stessa
  visita; un invio rifiutato non consuma la prima azione.
· Le maschere fuori combattimento hanno priorità e sospendono la
  rotazione. Le caselle restano selezionate; un nuovo rilevamento valido
  consente di riprendere dopo la scomparsa delle maschere.
· Limite attuale: i client coperti o in secondo piano non sono analizzati.
  Se il turno spetta a un altro personaggio, selezionalo manualmente.
  Non esiste un cambio automatico per scadenza del tempo.
· Il Ctrl+R fisico (tasto rapido predefinito) disattiva tutte e tre le
  opzioni se Turno auto è attivo; riattivandolo tramite tasto rapido si
  arma solo Turno auto. I comandi generati da AriaBot non cambiano le
  caselle. F12 ferma le automazioni. La ricezione nel gioco non è
  garantita.



CONFIGURAZIONE GENERALE
────────────────────────
Nel pannello superiore destro troverai questi controlli:

  INTERVALLO AUTOCLICK (s)
  Digita direttamente il numero di secondi tra ogni clic dell'autoclick.
  Applicato in tempo reale senza riavviare.

  VELOCITÀ DI SPOSTAMENTO DEL MOUSE NELLE SEQUENZE
  Cursore che controlla la velocità di movimento del mouse durante
  l'esecuzione delle sequenze. Centrato per impostazione predefinita
  (velocità standard). Sposta a sinistra per andare più lento, a destra
  per andare più veloce.

  SEQUENZA ONE LOOP
  Se selezionato, la sequenza attiva eseguirà un unico ciclo completo e
  si fermerà automaticamente al termine. Se deselezionato, la sequenza
  si ripete in loop continuo fino a quando non la fermi manualmente.

  TEMPI ESATTI DELL’UTENTE
  Attiva prima di registrare per conservare gli intervalli reali.
  Non avvia sequenze e non modifica i tempi già registrati.


CONFIGURARE I TASTI RAPIDI (⚙ Opzioni)
────────────────────────────────────────
Puoi cambiare qualsiasi tasto rapido con la combinazione che preferisci:

1. Clicca il pulsante ⚙ Opzioni nel pannello sinistro.
2. Clicca il pulsante dell'azione che vuoi modificare.
3. Premi il tasto o la combinazione desiderata (Ctrl+J, Alt+F, F2…).
4. Se c'è un conflitto con un'altra azione, il programma ti avviserà.
5. Clicca "Salva e Applica" — le modifiche sono immediate.
6. "Ripristina predefiniti" riporta tutto a F3, F5, F7–F12, Ctrl+R.

I tasti configurati vengono salvati in hotkeys.json e caricati
automaticamente ad ogni avvio del programma.

I tasti generati da AriaBot non attivano le sue scorciatoie, salvo
l’arresto di emergenza. I tasti rapidi propri non vengono registrati;
Ctrl+R del gioco può essere registrato.


CAMBIARE LINGUA (⚙ Opzioni)
─────────────────────────────
AriaBot è disponibile in Spagnolo, Inglese, Francese, Italiano, Tedesco e Russo.
Per cambiare lingua:

1. Clicca il pulsante ⚙ Opzioni nel pannello sinistro.
2. Nella sezione LINGUA / LANGUAGE, seleziona ES, EN, FR, IT, DE o RU.
3. Clicca "Salva e Applica".
4. Apparirà un avviso che indica che è necessario riavviare.
5. Clicca "Riavvia ora" per applicare il cambiamento immediatamente,
   o "Riavvia più tardi" per farlo al prossimo avvio.

La lingua scelta viene salvata in settings.json e applicata
automaticamente ad ogni avvio del programma.


ASSISTENZA TECNICA
───────────────────
AriaBot include un modulo di contatto integrato accessibile dal pulsante
"Assistenza Tecnica" in fondo al pannello sinistro. Compila il tuo nome,
email e una descrizione del problema e il messaggio verrà inviato
direttamente allo sviluppatore.


PIATTAFORMA CLOUD
──────────────────
AriaBot include l'integrazione con un server per condividere e scaricare
sequenze con altri giocatori:

· Pubblica Sequenza → carica la sequenza attiva sul server in modo che
  altri giocatori possano scaricarla.
· Esplora Repository → scarica le sequenze pubblicate da altri utenti
  e le importa direttamente nella tua collezione.


SEQUENZE — USO AVANZATO
─────────────────────────
· Puoi creare quante sequenze vuoi con il pulsante "+".
· Ogni sequenza viene salvata automaticamente alla chiusura del programma.
· I passi supportano: clic sinistro, clic destro, doppio clic, pressione
  di tasto, digitazione di testo e attese temporizzate.
· Assegnare un'immagine a un passo fa sì che il bot verifichi che
  l'immagine sia visibile sullo schermo prima di eseguirlo.
· Le sequenze possono essere eseguite in loop continuo o in un unico
  ciclo attivando l'opzione Sequenza one loop.
· Puoi aggiungere pause statiche tra i passi dal pulsante situato
  accanto al pulsante di esecuzione.
· Per aggiungere un’immagine, usa la cattura F8.


FILE E CARTELLE CREATI
────────────────────────
Tutti i file vengono creati nella stessa cartella del .exe:

  Secuencias.json   → sequenze registrate (backup consigliato)
  hotkeys.json      → configurazione dei tasti rapidi
  settings.json     → configurazione della lingua
  templates\        → immagini catturate per la verifica nelle sequenze
  Mapa.png          → immagine della mappa (aggiornata automaticamente)
  changelog.txt     → creato/aggiornato quando si riceve un aggiornamento
  readme.txt        → guida in spagnolo (aggiornata automaticamente)
  readmeIT.txt      → questa guida (aggiornata automaticamente)
  _update.bat       → file temporaneo durante gli aggiornamenti
                      (si elimina da solo)
  AriaBot_new.exe       → file temporaneo durante il download di un aggiornamento
                      (diventa AriaBot.exe al termine)
  _updates\        → copie dell’EXE precedente e stato di riparazione


AGGIORNAMENTI AUTOMATICI
────────────────────────
AriaBot cerca aggiornamenti all’avvio. Accetta l’avviso per scaricare,
installare e riavviare. Al primo avvio vengono ripristinate le risorse
ufficiali (mappa, guide, cronologia, icona e OCR). Sequenze, modelli,
tasti rapidi, impostazioni e programma di disinstallazione restano intatti.
La copia dell’EXE precedente si trova in _updates. In caso di errore,
consulta il registro e riapri AriaBot.


CREDITI
────────
Guide e risorse del gioco fornite da:
  www.gentelaprision.es
  — Il riferimento in spagnolo per tutto ciò che riguarda La Prisión.

=====================================================================
