## Classi ed Interfacce: Analisi Tecnica dei Componenti

Il sistema di *The Village Defender* è strutturato in package logici. Questo garantisce un netto disaccoppiamento tra la navigazione, la logica di gioco, l'interfaccia utente grafica (JavaFX) e il sistema di persistenza dei dati. Di seguito il dettaglio delle entità principali.

### 1. Package `managers` (Logica di Gioco e Stato del Sistema)
Questo pacchetto contiene le classi che gestiscono lo stato interno del gioco, totalmente indipendenti dalla loro rappresentazione visiva.

*   **MapManager**:
    *   *Ruolo:* Motore logico della fase di esplorazione.
    *   *Campi e Stato:* Mantiene le coordinate del giocatore (`MapCharacter`), la lista dei nemici (`MapEnemy`) e una matrice booleana (`crushedWheatMap`) per tracciare i tile calpestati.
    *   *Logica:* Elabora gli input della tastiera calcolando le nuove coordinate tramite formule matematiche, gestisce i limiti fisici della mappa e la generazione procedurale dei nemici (`generateRandomEnemies`).
*   **CombatManager**:
    *   *Ruolo:* Motore del sistema di combattimento a turni.
    *   *Stato:* Traccia i punti vita attuali e massimi, il punteggio accumulato e le statistiche dei combattenti.
    *   *Logica:* Implementa le regole matematiche dei turni (`playTurn`) valutando l'efficacia delle mosse (`ActionType.ATTACK`, `DEFENSE`, `CUNNING`) e genera dinamicamente il testo della cronaca di battaglia (`gameMessage`).
*   **SettingsManager**:
    *   *Ruolo:* Gestione globale delle configurazioni dell'applicazione (es. risoluzione video).
    *   *Stato:* Mantiene il riferimento ai dati di configurazione (`Settings`) gestiti tramite `JSONPersistence` e agisce direttamente sullo `Stage` principale di JavaFX.
    *   *Logica:* In fase di avvio tenta il caricamento delle impostazioni salvate; in caso di assenza, istanzia un file di default. Espone metodi protetti da validazione (`setScreenResolution`) che controllano l'input contro una lista di risoluzioni supportate (`AVAILABLE_RESOLUTIONS`), applicano il ridimensionamento della finestra e salvano il nuovo stato su disco istantaneamente.

### 2. Package `persistence` (Livello di Data Access)
Isola completamente le operazioni di Input/Output verso il File System, permettendo salvataggio e caricamento dello stato.

*   **Persistence<T>** (Interfaccia):
    *   *Ruolo:* Contratto generico per le operazioni di I/O. Definisce i metodi `save(T data)` e `load()`.
*   **JSONPersistence<T>**:
    *   *Tecnologia:* Implementazione basata sulla libreria Google **Gson**.
    *   *Logica:* Utilizza i *Generics* (`<T>`) per permettere la serializzazione di qualsiasi modello dati (es. `Settings`) in formato JSON. Include logiche di sicurezza (es. `Files.createDirectories`) per prevenire crash legati alla mancanza di cartelle nel file system locale (`storage/`).
*   **Package `persistence.models`**:
    *   Contiene i POJO (*Plain Old Java Object*) come la classe `Settings`, strutture dati leggere progettate appositamente per essere mappate uno-a-uno nei file di salvataggio.

### 3. Package `screens` e `components` (View e Interfaccia Utente)
Raccoglie tutte le classi JavaFX responsabili del rendering visivo e dell'interazione con l'utente.

*   **Renderable** (Interfaccia):
    *   *Ruolo:* Contratto universale per tutte le schermate del gioco. Espone il metodo `generateScene()` che forza ogni vista a incapsulare i propri nodi e restituire una `Scene` pronta per essere montata sullo `Stage`.
*   **CombatScreen** / **MapScreen**:
    *   *Tecnologia:* Approccio ibrido. Utilizzano il rendering bitmap tramite `Canvas` e `GraphicsContext` per disegnare scenari e sprite 2D in posizioni calcolate dinamicamente (percentuali relative per mantenere il rapporto 16:9).
    *   *UI Layer:* Sovrappongono al Canvas layout vettoriali (`AnchorPane`, `StackPane`, `VBox`) per gli HUD, le `ProgressBar` della salute e la cronaca di battaglia testuale, aggiornati in tempo reale (`updateDynamicUi`).
*   **AttackButton** / Componenti personalizzati:
    *   *Ruolo:* Estensioni dei componenti standard JavaFX (es. `Button`). Centralizzano lo stile (CSS inline, font, stati di hover), mantenendo il codice delle viste pulito e modulare.

### 4. Package `controllers` e Navigazione (Livello Controller)
Funge da collante, smistando gli input dell'utente verso il Model e aggiornando la View di conseguenza.

*   **GameNavigation**:
    *   *Ruolo:* Router centrale dell'applicazione (estende `Application`).
    *   *Logica:* Gestisce lo switch dinamico delle viste sullo `Stage` principale basandosi su un enum (`Route`). Utilizza una mappa chiave-valore (`Map<String, String> payload`) per passare i dati di stato (es. punteggio, nome giocatore, tipo di nemico) in modo sicuro tra una schermata e l'altra senza creare dipendenze dirette.
*   **Controller Specifici** (es. `CombatController`, `MapController`):
    *   *Ruolo:* Inizializzano e collegano il Manager (Model) alla Screen (View). Reagiscono agli eventi di fine gioco (vittoria/sconfitta calcolata dal Model) invocando le *Lambda Expressions* passate dal `GameNavigation` per procedere alla schermata successiva.

### 5. Package `enums` (Stati, Costanti e Routing)
Raccoglie i tipi enumerati per eliminare le stringhe hardcoded (magic strings) e garantire la sicurezza dei tipi (type-safety) a tempo di compilazione.

*   **Route**:
    *   *Ruolo:* Mappatura delle schermate disponibili (`MENU`, `MAP`, `COMBAT`, `GAME_OVER`, ecc.).
    *   *Utilizzo:* Funge da "URL interno". Viene valutato dallo switch in `GameNavigation` per determinare quale `Controller` e `Screen` istanziare durante la navigazione.
*   **ActionType**:
    *   *Ruolo:* Definisce il set di mosse eseguibili da un'entità in battaglia (`ATTACK`, `DEFENSE`, `CUNNING`).
    *   *Utilizzo:* Inviato come payload dalla UI (bottoni di azione) al `CombatManager` per innescare la logica di risoluzione del turno.
*   **TurnResult**:
    *   *Ruolo:* Classifica matematicamente l'esito dello scontro tra le mosse contrapposte (`WIN`, `LOSE`, `DRAW`).
    *   *Utilizzo:* Letto dalla logica interna del `CombatManager` per determinare a quale personaggio scalare i punti vita e quale messaggio di cronaca generare.
*   **EnemyType**:
    *   *Ruolo:* Catalogo delle entità ostili previste dal gioco (`SKELETON`, `ZOMBIE`, `MERFOLK`).
    *   *Utilizzo:* Impiegato nel `MapManager` durante la generazione casuale (`generateRandomEnemies`) e usato per caricare dinamicamente gli asset visivi corretti nel `CombatScreen`.