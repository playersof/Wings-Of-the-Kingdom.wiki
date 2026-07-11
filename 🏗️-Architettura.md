# 🏗️ Architettura del progetto

Il progetto è stato sviluppato seguendo il modello Model View Control e integrando la Persistence basandosi dunque sulla separazione, tramite packages, tra:

* logica di gioco
* persistenza
* interfaccia grafica

## 📜 Model

Contiene tutta la logica del dominio:

* Falconiere > rappresenta il giocatore nel gioco e prende le scelte sulle azioni che il falco deve eseguire
* Falco > rappresenta l'entità che si scontra con le prede, le sue statistiche vengono gestite in baso agli esiti delle missioni e dalle scelte prese dal falconiere
* Preda > rappresenta l'entità da cacciare, colei che modificherà le statistiche del falco dopo ogni caccia
* Missione > rappresenta l'ostacolo da superare nel gioco, è formata da 2 prede da cacciare (valore modificabile in caso di estensioni tramite apposite variabili)
* Punteggio > rappresenta il punteggio che il giocatore avrà raggiunto a fine partita

e i servizi:

* ValutatoreCaccia > responsabile della valutazione dell'esito di ogni caccia tramite una formula studiata appositamente che combini le statistiche della preda e del falco in modo tale da bilanciare la probabilità di vincita o perdita a seconda delle abilità del giocatore nel prendere le scelte migliori durante la partita. In caso il falco non sia in grado di cacciare (ovvero: `!falco.haEnergia || falco.haTroppaFame()` comunica l'esito negativo della caccia altrimenti si occupa di calcolare due punteggi, uno per il falco e uno per la preda, il punteggio del falco (ottenuto dalla combinazione delle sue statistiche) viene confrontato con quello della preda che viene invece combinato anche con un fattore casuale calcolato per simulare l'imprevisto che si può presentare durante una caccia
* GeneratoreMissioniCasuali > si occupa di generare missioni in maniera casuale, tramite Math.Random() viene scelto un indice (tra 0 e 4) che viene associato ad una preda presente nella lista di tutte le prede possibili, questo passaggio viene ripetuto per 2 volte , ovvero per il numero di prede necessario in ogni missione
* FalcoFactory > gestisce la scelta del falco da parte del giocatore, riceve il tipo di falco come input e si occupa di istanziare un oggetto che lo rappresenta in base al tipo scelto

## 👾​​ View - Interfaccia grafica JavaFX.

La parte di View del gioco è stata realizzata tramite JavaFX e un foglio di stile css, adattando i colori e gli stili in base ad uno stile pixel-medievale. Sono stati importati nel progetto fonts scelti appositamente per combaciare con lo stile del gioco e immagini di sfondo e dei protagonisti del gioco. 
Ogni schermata è indipendente e comunica esclusivamente con il controller e sono così divise:

* Schermata di benvenuto
* Schermata per la scelta del Falco
* Schermata di missione
* Schermata di fine missione
* Schermata di fine partita

## 🎮 Controller

Il controller è rappresentato dalla classe GameControl e si occupa di coordinare la partita e dunque il flusso del gioco, si interpone come mediatore
tra la View e la logica del gioco

Si occupa di: 

* creazione del falconiere
* scelta del falco
* esecuzione delle missioni
* aggiornamento delle statistiche
* salvataggio del punteggio della classifica

## 💾​ Persistence

Tramite Gson gestisce il salvataggio dei punteggi realizzati dai giocatori in un file JSON che rappresenta la classifica dei migliori 5 giocatori. Ad ogni partita vinta, il nuovo punteggio viene aggiunto alla lista completa dei punteggi già salvati; l'intera lista viene poi riordinata dal migliore al peggiore (sfruttando l'interfaccia `Comparable` implementata da `Punteggio`, che confronta prima per missioni completate e, a parità, per prede catturate) e vengono mantenuti solo i primi 5 elementi, sovrascrivendo il file. Questo è stato realizzato grazie all'utilizzo di uno **Stream** (sorted() seguito da limit(5)).