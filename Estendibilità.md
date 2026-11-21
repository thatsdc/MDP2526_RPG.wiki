## Manuale di Estendibilità e Manutenzione

Il progetto è stato disegnato seguendo il principio Open/Closed (SOLID): il sistema è predisposto all'estensione tramite l'aggiunta di nuove entità, riducendo al minimo la necessità di modificare il codice core esistente.

### 1. Integrazione di Nuove Schermate
Grazie al sistema di routing centralizzato e basato su Enum, aggiungere una nuova vista (es. un Negozio o un Inventario) richiede passaggi chiari e isolati:
* **Routing:** Aggiungere un nuovo stato all'enumerazione `Route` (es. `SHOP`).
* **View e Controller:** Creare la nuova vista (es. `ShopScreen`) che implementa l'interfaccia `Renderable` e il relativo mediatore (`ShopController`).
* **GameNavigation:** Inserire un nuovo `case` all'interno dello `switch` centrale, utilizzando la mappa `payload` per estrarre lo stato corrente del giocatore (punteggio, vita) e passare le *Lambda Expressions* al controller per gestire la navigazione in uscita (es. il tasto "Torna alla Mappa").

### 2. Estensione delle Meccaniche (Coding)
Il sistema a componenti e l'uso intensivo delle enumerazioni offrono dei naturali "punti di aggancio" per espandere il gameplay:
* **Nuovi Tipi di Nemici:** Per introdurre un nuovo avversario (es. un *DRAGON*) è necessario aggiungere un nuovo oggetto al file `resources/data/enemies.json`. Li bisognerà definire le sue statistiche di base e inserire i suoi relativi assets all'interno di `resources/characters`. `EnemyRegistry` lo rileverà e `MapManager` e `CombatManager` potranno generarlo proceduralmente senza ulteriori modifiche.

### 3. Evoluzione del Sistema di Persistenza
L'attuale sistema di salvataggio è basato su file locali (`JSONPersistence`). Se in futuro si volesse migrare verso un Database SQL o un'API Cloud:
* Basterà creare una nuova classe (es. `CloudPersistence<T>`) che implementi l'interfaccia `Persistence<T>`.
* I manager (es. `SettingsManager`) richiederanno la modifica di una singola riga al momento dell'istanziazione, continuando a chiamare i metodi `.save()` e `.load()` ignorando totalmente il nuovo mezzo di archiviazione sottostante.

### 4. Personalizzazione Estetica e Reskin
La netta separazione MVC permette di stravolgere l'aspetto visivo del gioco senza toccare le regole di business:
* **Reskin Veloce:** Sostituire le sprite dei personaggi caricati dalla classe `Canvas` non altera in alcun modo i calcoli di collisione della mappa o i punti vita nel combattimento.
* **Styling dell'HUD:** Le componenti (bottoni personalizzati, barre della salute `ProgressBar` e log dei messaggi) espongono il loro design tramite stringhe CSS. È possibile implementare temi o interfacce differenti operando esclusivamente sui file di stile o sui parametri grafici delle singole `Screen`.