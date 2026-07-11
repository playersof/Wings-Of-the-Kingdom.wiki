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
* La fame è una statistica fondamentale da tenere sotto controllo: permette al falco di essere in vita e di continuare ad affrontare le missioni, se arriva a 100 il falco muore e il falconiere perde automaticamente.
* L' energia è altrettanto importante prechè necessaria al possibile successo di una caccia.
* L'addestramento, invece, permette al falco di poter avere più probabilità di successo in una caccia, viene usata infatti come un bonus per determinare il successo o la sconfitta.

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
### 🕹️​ Fine partita

La partita finisce quando il giocatore ha completato le 5 missioni o termina automaticamente dichiarando sconfitta se il falco raggiunge 100 di fame.
Se il giocatore ha completato almeno 3 missioni allora la partita può considerarsi vinta altrimenti no.

***

### 🏆​ Classifica

La classifica mostra i 5 migliori giocatori ordinati per numero di missioni completate e, in caso di pareggio, per prede catturate. In caso di parità i giocatori vengono mostrati nell'ordine temporale di chi è stato il primo ad affrontare le sfide.