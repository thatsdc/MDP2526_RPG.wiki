## Architettura e Design Pattern

Il sistema è progettato per garantire una rigorosa separazione tra logica di business, persistenza e presentazione visiva.

* **Pattern MVC (Model-View-Controller)**
  * **Model (`managers`):** Cuore della logica applicativa (es. `CombatManager`, `MapManager`). È totalmente isolato dalle librerie grafiche e testabile in modo indipendente.
  * **View (`screens`):** Si occupa esclusivamente del rendering ibrido (Canvas 2D e layout JavaFX). Non prende decisioni: si limita a mostrare i dati ricevuti e catturare gli input.
  * **Controller (`controllers`):** Mediatori che elaborano l'input utente, invocano i metodi del Model e innescano gli aggiornamenti della View o i cambi di scena.

* **Routing Centralizzato e State Payload**
  * **`GameNavigation`:** Agisce come router dell'applicazione orchestrando i cambi di scena tramite l'enum `Route`.
  * **`GameSession`:** Le varie Screen del videogioco comunicano usando una variabile globale il quale ha il compito di memorizzare varie informazioni importanti tra cui `playerName`, `score`, `playerPosition` and `currentEnemy`.

* **Astrazione della Persistenza (DAO)**
  * **`Persistence<T>`:** Interfaccia che disaccoppia la logica di gioco dal salvataggio su disco.
  * **`JSONPersistence<T>`:** Implementazione generica basata su Gson. Nasconde la complessità della formattazione JSON e della creazione delle cartelle (`storage/`); i Manager si limitano a invocare i metodi `.save()` e `.load()` ignorando i dettagli implementativi.

* **Polimorfismo e Type-Safety**
  * **Contratto `Renderable`:** Ogni schermata implementa questa interfaccia, assumendosi l'esclusiva responsabilità di assemblare i propri nodi e restituire una `Scene` (`generateScene()`).
  * **Enumerazioni:** L'uso estensivo di Enum (`ActionType`, `Direction`, `TurnResult`) sostituisce le stringhe di testo hardcoded, delegando i controlli di coerenza al compilatore e snellendo i blocchi decisionali nei Manager.