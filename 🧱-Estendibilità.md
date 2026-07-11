## ⭐​ Aggiunta di nuove azioni
Grazie all' interfaccia `Azione`, aggiungere una nuova
azione per il falconiere richiede solo di creare una nuova classe che
implementa `esegui(Falco)`. 
Nessuna modifica a `GameControl` è necessaria,
che continua a eseguire qualsiasi Azione ricevuta senza conoscerne il tipo
specifico.

## 🦉 Aggiunta di nuovi tipi di falco o preda

`FalcoFactory` e `GeneratoreMissioniCasuali` usano uno switch expression:
aggiungere un nuovo tipo richiede di modificare la classe (nuovo case),
quindi non rispettano l'OCP in senso stretto. Questo limite è stato accettato
consapevolmente in favore dell'uso di strumenti visti direttamente a lezione,
a scapito di una soluzione più estendibile (una Map<String, Supplier<...>>)
che era comunque stata valutata in fase di progettazione.

## 🪡​ Estendibilità del numero di prede/missioni

Il numero di prede per missione (`NUM_PREDE_PER_MISSIONE` in Missione), il
numero di missioni necessarie (`MISSIONI_NECESSARIE` in GameControl) e il 
numero di missioni totali (`MISSIONI_TOTALI` in GameControl esposto tramite `getMissioniTotali()`) sono definiti
come costanti, non come valori sparsi nel codice, modificarli richiede di
cambiare un solo valore, senza toccare la logica che li utilizza.

## ​📚​ Estendibilità della persistenza

`ClassificaRepository` è un'interfaccia, `ClassificaRepositoryFile` è una
delle possibili implementazioni concrete (persistenza su file JSON). Passare
a un database richiederebbe di scrivere una nuova classe che implementa l'interfaccia, senza modificare `GameControl`, grazie
alla dependency injection nel costruttore.

## 📐​ Indipendenza dalla tecnologia di presentazione

Nessuna classe di model, controller, service o persistence importa componenti JavaFX. 
Solo la classe di avvio dell'applicazione (GameApp) e le schermate nel package view dipendono da JavaFX, come è naturale per il punto d'ingresso di un'applicazione grafica.