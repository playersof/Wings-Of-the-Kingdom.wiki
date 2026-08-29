## ⭐​ Aggiunta di nuove azioni
Grazie all' interfaccia `Azione`, aggiungere una nuova
azione per il falconiere richiede solo di creare una nuova classe che
implementa `esegui(Falco)`. 
Nessuna modifica a `GameControl` è necessaria,
che continua a eseguire qualsiasi Azione ricevuta senza conoscerne il tipo
specifico.

## 🦉 Aggiunta di nuovi tipi di falco o preda

I dati che caratterizzano ogni tipo di falco e di preda (nome, statistiche iniziali, immagine) sono centralizzati rispettivamente negli enum `TipoFalco` e `TipoPreda`, invece di essere duplicati tra sottoclassi, factory/generatori e view. Aggiungere un nuovo tipo richiede quindi: una nuova costante nell'enum, una nuova sottoclasse, e un nuovo case nello switch expression di `FalcoFactory` (o `GeneratoreMissioniCasuali`) — ma non richiede più alcuna modifica a Immagini né a `SchermataSceltaFalco`, che derivano automaticamente i propri dati dagli enum. Lo switch expression nelle factory resta comunque un punto di modifica necessario, quindi non si rispetta l'OCP in senso stretto: questo limite è stato accettato consapevolmente in favore dell'uso di strumenti visti direttamente a lezione, a scapito di una soluzione più estendibile (una Map<TipoFalco, Supplier<Falco>>, valutata anche in fase di progettazione) che avrebbe eliminato anche quest'ultimo punto di modifica.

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