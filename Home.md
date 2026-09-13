# Wiki di Progetto

### 1. Descrizione delle Funzionalità Implementate

Il progetto è un videogioco di ruolo (RPG) sviluppato in Java 21 sfruttando il framework grafico FXGL / JavaFX.

* **Gestione del Combattimento e Logica di Battaglia**: Gestione a turni (2 Punti Azione per turno), calcolo dinamico dei danni, assorbimento tramite scudo rigenerabile basato sulla difesa, gestione fiaschette di cura e battaglie avanzate in 2 Fasi per il Boss finale (Re Demone).
* **Albero delle Abilità e Potenziamento Eroe**: Sistema di progressione con allocazione di Punti Stat (Forza, HP Max, Difesa) e Punti Abilità sbloccabili per potenziare gli attacchi singoli e ad area con effetti passivi (danno da fuoco, colpi critici, esecuzioni e rubavita).
* **Gestione Mappe, Zone e Difficoltà**: Sistema di navigazione interattivo su mappa a 5 zone con selettore di difficoltà modulare (Base 1.0x, Media 1.5x, Difficile 2.0x); la vittoria in modalità Difficile garantisce lo sblocco delle aree successive e Punti Abilità extra.
* **Interfaccia Utente (UI)**: Visualizzazione disaccoppiata dello stato di gioco (HUD, barre visive di HP e scudo per eroe e nemici, notifiche a schermo e animazioni di testo del danno).
* **Sistema a Moduli Java (JPMS)**: Controllo rigoroso degli accessi, incapsulamento e visibilità delle risorse tramite `module-info.java`.

---

### 2. Responsabilità Individuate

L'architettura del software segue una rigorosa separazione delle responsabilità (Layered Architecture / MVC) e rispetta i principi SOLID:

* **Dominio (`model`)**: Rappresenta le entità di gioco e le configurazioni di base (statistiche, abilità, tipi di nemici, zone e livelli di difficoltà).
* **Persistenza (`repository`)**: Isola l'accesso ai dati statici di configurazione delle zone tramite interfacce dedicate.
* **Servizi (`service`)**: Gestiscono la logica di business, le regole dei turni, il calcolo dei danni con mitigazione, il progresso delle ondate e il controllo degli sblocchi.
* **Interfaccia Grafica (`ui`)**: Traduce lo stato del gioco in elementi visivi, gestendo pannelli di controllo, mappe, menu e animazioni.
* **Bootstrapping/Configurazione**: Gestisce l'avvio dell'applicazione, la mappa degli input da tastiera e l'orchestra tra la logica di business e il rendering.

---

### 3. Classi ed Interfacce sviluppate e Responsabilità Associate

#### Pacchetto `model`

* **`Personaggio`** *(Classe Base / Astratta)*: Definisce gli attributi comuni (nome, livello, punti vita, danno base) e i metodi di gestione dello stato per tutte le entità viventi.
* **`Eroe`** *(Classe)*: Estende `Personaggio`. Gestisce lo scudo rigenerabile, i punti stat bonus, l'albero delle abilità (livelli e calcoli del danno potenziato) e l'allocazione dei punti.
* **`Nemico`** *(Classe)*: Estende `Personaggio`. Memorizza i dati dei nemici, gestisce i moltiplicatori di difficoltà, gli effetti di stato (fuoco) e la trasformazione in Fase 2 per il Boss.
* **`Statistica` e `Difficilita`** *(Enum)*: Modellano le caratteristiche potenziabili e i moltiplicatori di gioco (Base, Media, Difficile).
* **`ZoneConfig` e `EnemyConfig`** *(Record)*: Strutture dati immutabili per definire layout, percorsi texture e statistiche base di zone e avversari.

#### Pacchetto `repository`

* **`IZoneRepository`** *(Interfaccia)*: Contratto per il recupero delle configurazioni delle zone di gioco (Principi ISP e DIP).
* **`ZoneRepository`** *(Classe)*: Implementa `IZoneRepository`, fornendo il dataset statico delle 5 aree della mappa.

#### Pacchetto `service`

* **`BattleManager`** *(Classe)*: Coordina lo scontro a turni, il consumo delle azioni/cure, la mitigazione del danno tramite difesa e scudo, e la verifica delle condizioni di vittoria/sconfitta.
* **`ZoneManager`** *(Classe)*: Gestisce il progresso del giocatore lungo le mappe, l'avanzamento delle ondate e i requisiti di sblocco delle nuove aree.

#### Pacchetto `ui`

* **`GameUIManager`** *(Classe)*: Costruisce e aggiorna l'HUD JavaFX, i menu di pausa/mappa, le schede stat e genera le animazioni dei danni flottanti e degli attacchi.

#### Root (`it.unicam.cs.mpgc.rpg129040`)

* **`HelloApplication`** *(Classe)*: Entry Point dell'applicazione. Estende `GameApplication` (FXGL), inizializza la finestra, registra le scorciatoie da tastiera (<kbd>M</kbd>, <kbd>C</kbd>), gestisce gli spawn delle entità ed esegue il loop principale di gioco.

---

### 4. Organizzazione dei Dati e Persistenza

* **Struttura degli Asset**: Le risorse grafiche (sprite nemici, mappe, sfondi) si trovano all'interno del percorso standard `src/main/resources/assets/textures/`. La loro integrazione è regolata dal file `module-info.java`, garantendo l'accessibilità da parte dell'engine FXGL.
* **Persistenza dello Stato**: I dati dell'Eroe, lo stato dei nemici correnti e la progressione della mappa risiedono in memoria RAM durante la sessione di gioco. La struttura ad architettura disaccoppiata permette una facile integrazione futura della serializzazione dello stato o dell'uso del `GameState` nativo di FXGL.

---

### 5. Meccanismi per l'Integrazione di Nuove Funzionalità

L'architettura sviluppata facilita l'estensione del sistema senza impattare sul codice esistente:

* **Nuove Zone o Nemici**: Grazie ai record `ZoneConfig` ed `EnemyConfig`, è possibile aggiungere nuove mappe o tipologie di avversari modificando unicamente il repository `ZoneRepository`, senza alterare il motore di battaglia.
* **Nuovi Rami di Abilità**: L'estensione delle capacità dell'Eroe richiede l'aggiunta dei soli metodi di calcolo nella classe `Eroe` e dei relativi pulsanti in `GameUIManager`, lasciando invariato il `BattleManager`.
* **Disaccoppiamento via Callback**: La classe `GameUIManager` comunica con `HelloApplication` mediante interfacce funzionali (`Runnable`, `Consumer`), permettendo di riprogettare interamente l'interfaccia utente senza dover toccare la logica delle regole di gioco.

---

### 6. Uso di strumenti di AI

L'assistente virtuale Gemini è stato utilizzato come supporto allo sviluppo per:

* **Comprendere concetti teorici**: Chiarimenti sul funzionamento del linguaggio e su quali siano i comandi o le istruzioni più utili per la realizzazione tecnica del progetto.
* **Chiarire errori di compilazione**: Controllo del codice per individuare e comprendere più rapidamente gli errori a tempo di esecuzione o compilazione.
* **Suggerimenti sulla struttura del codice**: Partendo da un'idea base del progetto, ha fornito supporto nel capire come suddividere al meglio il codice, le classi e le responsabilità.
* **Generazione di prototipi**: Creazione di una prima versione abbozzata per alcune funzioni (es. logica base per generare e gestire la comparsa dei pulsanti, posizionare i nemici a schermo e creare le schermate UI). Queste bozze sono state poi modificate, adattate all'architettura reale, testate e corrette personalmente.