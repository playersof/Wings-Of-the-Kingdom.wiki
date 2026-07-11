Il progetto è stato progettato seguendo i cinque principi SOLID, con scelte
motivate anche nei casi in cui si è deciso di non applicarli nella loro forma
più rigorosa.

## 🔹 Single Responsibility Principle

Ogni classe ha una singola responsabilità: 
* `Falco`, `Preda`, `Missione` e `Falconiere` gestiscono solo il proprio stato; 
* `ValutatoreCaccia`, `GeneratoreMissioniCasuali` e `FalcoFactory` isolano ciascuno un solo calcolo o una sola creazione; 
* `GameControl` orchestra il flusso senza mai calcolare nulla direttamente, delegando sempre ai service.

## 🔹 Open/Closed Principle

Le azioni del falconiere (`Nutri`,`Riposa`, `Addestra`) sono implementate
tramite interfaccia `Azione` (Strategy pattern): 
`GameControl` esegue qualsiasi azione ricevuta senza conoscerne il tipo specifico,
permettendo di aggiungere nuove azioni senza modificare il controller.

In linea generale il codice risulta aperto a nuove implementazioni e quasi del tutto chiuso a nuove modifiche in caso di estendibilità
dato che per `FalcoFactory` e `GeneratoreMissioniCasuali` si è invece scelto uno
**switch expression** per la creazione delle entità: questa soluzione richiede
di modificare la classe per aggiungere un nuovo tipo di falco o preda, e non
rispetta quindi l'OCP in senso stretto ma rimane comunque aderente agli strumenti visti a lezione permette comunque estendibilità

## 🔹 Liskov Substitution Principle

Le sottoclassi di `Falco` (`Pellegrino`, `Harris`, `Astore`) e di `Preda`
(`Coniglio`, `Volpe`, `Quaglia`, `Anatra`) sono sempre usate in modo intercambiabile:
nessuna parte del codice fa distinzioni di comportamento tra le sottoclassi
concrete, né effettua controlli di tipo o cast espliciti.

## 🔹 Interface Segregation Principle

L'interfaccia `Azione` espone un solo metodo (esegui), mirato esattamente
al comportamento richiesto, senza costringere le classi che la implementano
a fornire ulteriori metodi superflui.

## 🔹 Dependency Inversion Principle

`GameControl` dipende dall'interfaccia `ClassificaRepository`, non
dall'implementazione concreta `ClassificaRepositoryFile`, ricevuta tramite
dependency injection nel costruttore. Questo permetterebbe di sostituire la
persistenza (es. con un database) senza modificare il controller.
Le altre dipendenze del controller (`FalcoFactory`, `ValutatoreCaccia`,
`GeneratoreMissioniCasuali`) sono invece istanziate direttamente, poiché non
esiste per queste classi alcuna implementazione alternativa prevista: l'uso
della dependency injection è stato applicato in modo selettivo, solo dove
comporta un reale beneficio pratico.