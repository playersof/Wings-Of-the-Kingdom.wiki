### ​🧍​Creazione del falconiere
Viene chiesto al giocatore di inserire un nome per creare il falconiere.

***

### 🦅 Scelta del falco
In seguito il giocatore sceglie un falco in base alle possibili scelte disponibili, i falchi si differenziano tra loro per le statistiche inziali.

***

### ⚔️​ Missioni
Una volta scelto il falco, il falconiere si trova ad affrontare una serie di missioni (5 per la precisione) che dovrà superare con successo per accedere alla classifica finale.

***

### 🪶​ Azioni
 Prima di affrontare ogni missione al falconiere viene data la possibilità di eseguire un azione sul proprio falco, queste azioni includono:
- Nutri >  Permette di ridurre la fame del falco
- Riposa > Permette di aumentare l' energia del falco
- Allena > Permette di aumentare il livello di addestramento del falco, riducendo però l'energia ed aumentando la fame

Queste azioni sono fondamentali per determinare la vittoria o la sconfitta delle missioni perchè durante ogni caccia le prede modificheranno le statistiche del falco che le dovrà cacciare, riducendo dunque la loro energia e diminuendo o aumentando la loro fame in base al successo o meno di ogni caccia. 
* La fame è la statistica più critica: se raggiunge 100, il falco muore e la partita termina immediatamente in sconfitta, indipendentemente da quante missioni fossero già state completate. È una condizione irreversibile, non recuperabile nemmeno con l'azione Nutri della missione successiva.
* L'energia è necessaria al successo di una caccia: se scende sotto la soglia minima (30), il falco è troppo sfinito per cacciare e ogni caccia fallisce automaticamente, indipendentemente dalle altre statistiche. A differenza della fame, un'energia bassa non causa un game over immediato: è una condizione temporanea, da cui il falconiere può ancora riprendersi scegliendo l'azione Riposa prima della missione successiva a patto di non accumulare nel frattempo troppe prede perse.
* L'addestramento aumenta le probabilità di successo in una caccia, agendo come bonus nella formula di valutazione.

Questa distinzione è intenzionale: la fame rappresenta una condizione vitale e irreversibile (un falco non sopravvive alla fame estrema), mentre l'energia rappresenta una condizione di stanchezza temporanea e recuperabile. Le due statistiche non sono quindi trattate in modo simmetrico nel game design.

***

### 🐇​ Preda

Le prede possono essere di vario tipo o ripetersi per due volte in una missione, la scelta avviene in maniera randomica grazie alla funzione `Math.Random()` si differenziano per difficolta, fame generata ed energia richiesta:

* Difficolta: un valore che viene considerato come malus in una caccia
* Fame generata: La fame che verrà aggiunta alle statistiche del falco già esistenti a fine di ogni caccia persa
* Energia richiesta: Un valore che verrà sottratto all'energia del falco indipendentemente dall'esito della caccia

In caso di una caccia andata a buon termine la fame del falco verrà soddisfatta leggermente.

Vengono dunque affrontate due prede per missione con una sola azione a missione, che viene eseguita prima della prima caccia.

***

### ⌛ Fine missione

A fine missione viene mostrata una schermata che indica: "Missione superata" o "Missione fallita".
Una missione è considerata superata se entrambe le prede sono state catturate. 
Una missione è fallita se anche solo una preda non viene catturata.

Assieme a questo vengono mostrate le statistiche aggiornate del falco a fine missione.

Il gioco continua fino al raggiungimento delle 5 missioni.

***
### 🎯 Fine partita

La partita termina in una delle seguenti situazioni: 
* il giocatore ha completato le 5 missioni disponibili
* il falco muore per fame eccessiva (100 di fame), oppure il numero di prede perse raggiunge la soglia critica (5). 
* Se il giocatore ha completato almeno 3 missioni su 5 prima che si verifichi una condizione di sconfitta, la partita è considerata vinta.

***

### 🏆​ Classifica

La classifica mostra i 5 migliori giocatori, ordinati per numero di missioni completate e, in caso di parità, per numero di prede catturate. Solo i punteggi ottenuti da una partita vinta (almeno 3 missioni completate su 5) vengono salvati e possono entrare in classifica.