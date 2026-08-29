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

In linea generale il codice risulta aperto a nuove implementazioni e quasi del tutto chiuso a nuove modifiche in caso di estendibilità:
i dati di ogni tipo di falco e di preda (nome, statistiche iniziali, immagine) sono centralizzati rispettivamente negli enum `TipoFalco` e `TipoPreda`, cosicché la schermata di scelta del falco (`SchermataSceltaFalco`) e il caricamento delle immagini (`Immagini`) restano del tutto invariati anche aggiungendo un nuovo tipo. Resta invece necessario modificare `FalcoFactory` e `GeneratoreMissioniCasuali`, che usano uno switch expression per la creazione delle entità concrete: questo non rispetta l'OCP in senso stretto, ma limita al minimo i punti di modifica necessari.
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
`GameControl` dipende esclusivamente da astrazioni per tutte le sue collaborazioni esterne: riceve `ClassificaRepository` (interfaccia), `GeneratoreMissioniCasuali`, `ValutatoreCaccia` e `FalcoFactory` tutte tramite dependency injection nel costruttore, invece di istanziarle direttamente al proprio interno. Questo permette non solo di sostituire la persistenza (es. con un database) senza modificare il controller, ma anche di sostituire la formula di valutazione della caccia o la sorgente di casualità (es. per rendere l'esito deterministico in fase di test) senza toccare `GameControl`. Il punto di composizione dell'applicazione, dove le implementazioni concrete vengono effettivamente costruite, è unico ed è `GameApp`, il punto d'ingresso JavaFX.