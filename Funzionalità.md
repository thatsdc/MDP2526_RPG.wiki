## Funzionalità Implementate: Approfondimento Tecnico

Il progetto *The Village Defender* non è semplicemente un gioco 2D, ma un'architettura modulare progettata per gestire rendering grafico, logica di esplorazione e combattimento in modo disaccoppiato. Di seguito sono illustrate le principali funzionalità dal punto di vista tecnico e operativo.

### 1. Motore di Esplorazione e Generazione (Map Engine)
Il sistema gestisce l'ambiente di gioco non come un'immagine statica, ma come una griglia bidimensionale interattiva supervisionata dal `MapManager`.
*   **Generazione Procedurale:** I nemici vengono istanziati sulla mappa in posizioni casuali (`generateRandomEnemies`), calcolando le collisioni per evitare sovrapposizioni e garantire una distribuzione corretta nell'area esplorabile.
*   **Tracking dello Spazio:** Il sistema mantiene una matrice di stato interna (`crushedWheatMap`) che registra le coordinate calpestate dal giocatore (`MapCharacter`). Questo permette alla View di aggiornare dinamicamente il rendering visivo del terreno (es. grano schiacciato) in base allo storico dei movimenti.
*   **Gestione delle Collisioni:** L'interazione con i nemici (che innesca il passaggio allo stato di combattimento) viene calcolata tramite l'intersezione matematica delle coordinate sulla griglia di gioco.

### 2. Motore di Combattimento a Turni (Turn-based Combat System)
A differenza del movimento libero sulla mappa, il combattimento si appoggia al `CombatManager` per gestire una logica a stati e turni finiti.
*   **Risoluzione delle Azioni:** Il sistema confronta le scelte del giocatore e del nemico valutandone l'esito tramite l'enumeratore `TurnResult` (Vittoria, Sconfitta, Pareggio). Le abilità (`ATTACK`, `DEFENSE`, `CUNNING`) interagiscono in base a logiche predefinite.
*   **Accumulo Dinamico del Punteggio:** In caso di vittoria, il sistema calcola la ricompensa basandosi sull'health pool (vita iniziale) del nemico sconfitto e lo somma al punteggio totale del giocatore in tempo reale.
*   **Transizione di Stato Condizionale:** Alla riduzione a zero dei punti vita di una delle due entità, il controller intercetta l'evento e innesca la transizione. Se il nemico muore, si torna alla mappa conservando il punteggio; se il giocatore cade, si passa al `GameOverScreen`.

### 3. Rendering Ibrido e Interfaccia Adattiva (JavaFX)
L'interfaccia utente impiega un approccio ibrido per unire le performance del disegno 2D con la reattività dei nodi vettoriali.
*   **Rendering Dinamico Indipendente:** Il disegno degli sprite (personaggi) sul `Canvas` non utilizza pixel fissi, ma calcola le coordinate e le dimensioni in base a percentuali relative. Questo garantisce che gli elementi rimangano sempre perfettamente posizionati e proporzionati in qualsiasi risoluzione (mantenendo l'aspect ratio 16:9).
*   **Sincronizzazione Stato-Vista (Data Binding manuale):** I layer vettoriali (`AnchorPane`, `StackPane`) che compongono l'HUD vengono sovrapposti al Canvas. Metodi come `updateDynamicUi()` si occupano di ricalcolare e aggiornare graficamente le `ProgressBar` (salute) e il testo del combat log ad ogni singolo input dell'utente.

### 4. Gestione della Configurazione e Persistenza
Il gioco implementa una gestione sicura per lo stato dell'applicazione e le preferenze dell'utente.
*   **Serializzazione JSON Universale:** L'architettura utilizza `JSONPersistence<T>` (basato su Gson) per serializzare gli oggetti. La classe è generica: attualmente usata per salvare le preferenze video (`Settings`), è già pronta per serializzare interi stati di salvataggio del giocatore.
*   **Gestione del File System (Auto-Setup):** Al primo avvio, il `SettingsManager` rileva l'assenza di dati locali. La persistenza intercetta questa condizione, crea automaticamente l'albero delle directory necessarie (`storage/`) e genera un file `settings.json` di default, prevenendo qualsiasi eccezione di I/O (File Not Found) in modo totalmente trasparente per l'utente.