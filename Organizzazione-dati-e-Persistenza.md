## Organizzazione Dati e Persistenza

La gestione dei dati in *The Village Defender* è stata progettata per essere robusta, facilmente estensibile e sicura. Il sistema abbandona i tradizionali approcci manuali in favore della serializzazione in formato JSON, ideale per mappare direttamente le strutture gerarchiche degli oggetti Java (POJO).

### 1. Architettura dei File e File System
A differenza delle risorse statiche (immagini, CSS) che risiedono in sola lettura in `src/main/resources`, i dati dinamici generati dal giocatore vengono salvati nel file system locale, all'interno di una cartella di lavoro dedicata (`storage/`).
Attualmente il sistema gestisce file di configurazione come `settings.json`, che memorizzano preferenze persistenti come la risoluzione video, ma la struttura è già predisposta per accogliere file di stato (es. `savegame.json`) contenenti i punteggi, le coordinate del giocatore e la composizione della mappa.

### 2. Serializzazione Dinamica (Gson e Generics)
Invece di implementare complessi parser per leggere i file riga per riga, il sistema sfrutta la potenza della libreria **Google Gson** abbinata ai *Generics* di Java (`<T>`).
*   **Mappatura Automatica:** La classe `JSONPersistence<T>` accetta al momento dell'istanziazione il tipo di classe (`Class<T> dataType`). Gson utilizza la *Reflection* per analizzare i campi dell'oggetto Java (es. la classe `Settings`) e tradurli automaticamente in chiavi e valori JSON.
*   **Pretty Printing:** I file generati sono formattati in modo leggibile (`setPrettyPrinting`), facilitando il debugging manuale o l'eventuale modding da parte dell'utente.

### 3. Sicurezza dell'I/O e Resilienza (Auto-Setup)
La lettura e scrittura su disco è storicamente soggetta a eccezioni (es. file o cartelle mancanti). Il sistema integra meccanismi di difesa nativi:
*   **Inizializzazione Trasparente:** Se il manager richiede il caricamento di un file non esistente, il sistema non va in crash (`NullPointerException`), ma intercetta la mancanza (`Files.exists`) e restituisce `null`, permettendo al Manager di generare un file con i valori di default.
*   **Auto-creazione delle Directory:** Prima di scrivere su disco, la persistenza analizza il percorso (es. `storage/settings.json`). Se la cartella padre non esiste nel sistema operativo, il software invoca `Files.createDirectories(path.getParent())` per costruire l'intera struttura di cartelle necessaria in modo sicuro e silente.

### 4. Astrazione e Solidità (Pattern DAO e Dependency Inversion)
La responsabilità del salvataggio è rigorosamente isolata dall'interfaccia `Persistence<T>`.
*   **Disaccoppiamento:** I Controller e i Manager (come il `SettingsManager`) non hanno alcuna conoscenza del formato JSON o del percorso sul disco. Interagiscono esclusivamente con i metodi `.save(data)` e `.load()`.
*   **Evoluzione del Sistema:** Se in futuro i requisiti dovessero cambiare (es. salvataggio in Cloud tramite API REST o su Database locale), sarà sufficiente creare una nuova classe che implementi l'interfaccia `Persistence<T>`. La logica di gioco e l'interfaccia utente non subiranno alcuna alterazione.