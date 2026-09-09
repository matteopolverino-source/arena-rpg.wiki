# Responsabilità delle classi e delle interfacce

Le responsabilità sono state individuate ponendo su ogni classe la stessa
domanda: **quale singola cosa deve saper fare, e quale non la riguarda?** La
seconda metà della domanda è quella che ha determinato la maggior parte delle
scelte, perché è ciò che impedisce a una classe di crescere fino a sapere tutto.

Le tabelle riportano, accanto a ogni classe, anche ciò che *non* le compete:
è lì che si legge il confine.

---

## `domain.character` — chi combatte

| Tipo | Responsabilità | Non le compete |
|---|---|---|
| `Stats` *(record)* | Custodire le statistiche di combattimento come valore immutabile e rifiutare valori insensati | Sapere come vengano usate |
| `Fighter` *(classe)* | Custodire identità, statistiche e repertorio di un combattente, e gestire i propri punti vita | Decidere quanto danno subire, quando agire, quale mossa usare |
| `Team` *(classe)* | Garantire uno schieramento valido: composizione, chi è in campo, sostituzione di chi cade | Le regole di combattimento |

**`Stats` è un oggetto-valore, `Fighter` un'entità.** Due `Stats` con gli stessi
numeri sono equivalenti e intercambiabili; due `Fighter` con lo stesso nome
restano due combattenti distinti. L'immutabilità di `Stats` garantisce che le
statistiche di base non vengano alterate dagli effetti temporanei di una
battaglia.

**`Team` non lascia toccare la propria composizione**: la lista dei membri viene
copiata alla costruzione e restituita in sola lettura, perché altrimenti si
potrebbero aggiungere o togliere combattenti aggirando i controlli.

---

## `domain.combat` — come si combatte

| Tipo | Responsabilità | Non le compete |
|---|---|---|
| `Element` *(enum)* | Elencare quali elementi esistono | Le relazioni di forza fra essi |
| `EffectivenessChart` *(interfaccia)* | Dire quanto un elemento sia efficace contro un altro | Il calcolo del danno |
| `StandardEffectivenessChart` | Realizzare il ciclo fuoco → natura → acqua → fuoco | — |
| `DamageCalculator` *(interfaccia)* | Calcolare il danno di un colpo | Applicarlo |
| `StandardDamageCalculator` | Realizzare la formula predefinita | — |
| `Ability` *(interfaccia)* | Dichiarare nome, elemento, bersaglio; produrre e stimare il proprio effetto | Sapere chi sia il bersaglio in una battaglia concreta |
| `AbstractAbility` *(astratta)* | Custodire nome ed elemento, comuni a ogni abilità | L'effetto, che spetta alle sottoclassi |
| `DamageAbility` | Infliggere danno delegando il calcolo | Calcolare il danno |
| `HealAbility` | Ripristinare punti vita | — |
| `TargetType` *(enum)* | Distinguere se una mossa colpisca sé stessi o l'avversario | — |
| `TurnOrder` *(interfaccia)* | Stabilire l'ordine in cui si agisce | Far agire qualcuno |
| `SpeedTurnOrder` | Ordinare per velocità, stabilmente | — |
| `TurnResult` *(record)* | Descrivere che cosa è accaduto in un'azione | Formulare frasi per il giocatore |
| `Battle` *(classe)* | Coordinare lo scontro: chi agisce, su chi, quando è finito | Calcolare danni, decidere l'ordine, applicare effetti |

### Perché il calcolo del danno è un'interfaccia

La formula del danno è una **regola di bilanciamento**, non una proprietà del
combattente né del motore. Isolandola dietro `DamageCalculator` la si può
sostituire — per introdurre colpi critici, per esempio — senza toccare nient'altro.

### Perché l'abilità dichiara il proprio bersaglio

`Battle` deve sapere se una mossa colpisca l'avversario o chi la lancia. La
soluzione ingenua sarebbe controllare di che tipo di abilità si tratti; ma così
ogni nuovo tipo di mossa costringerebbe a modificare il motore.

Chiedendolo all'abilità tramite `getTargetType()`, `Battle` non cambia mai. È il
motivo per cui **non esiste un solo `instanceof` in tutto il progetto**.

### Perché l'abilità sa stimare il proprio effetto senza produrlo

`estimateEffect` permette alle strategie avversarie di confrontare fra loro le
mosse disponibili senza conoscerne il tipo. Senza questo metodo l'unica
alternativa sarebbe ispezionarne la classe, vanificando la loro sostituibilità.

Il valore restituito è teorico e ignora i punti vita residui del bersaglio, così
che due mosse molto potenti restino distinguibili anche contro un avversario
ormai allo stremo.

### Perché `TurnResult` contiene numeri e non frasi

Il resoconto descrive l'accaduto in termini di dominio — chi, con cosa, su chi,
con quale effetto — lasciando all'interfaccia il compito di renderlo leggibile.
Se il dominio producesse testo, una futura versione web o mobile si ritroverebbe
i messaggi in italiano incorporati nella logica di gioco.

---

## `domain.ai` — chi decide le mosse avversarie

| Tipo | Responsabilità | Non le compete |
|---|---|---|
| `EnemyAI` *(interfaccia)* | Scegliere una mossa fra quelle disponibili | Usarla |
| `AbstractEnemyAI` *(astratta)* | Validare gli argomenti e offrire la ricerca del colpo più efficace | Il criterio di scelta |
| `RandomAI` | Scegliere a sorte | — |
| `AggressiveAI` | Scegliere sempre il colpo più potente | — |
| `TacticalAI` | Curarsi quando è in condizioni critiche, altrimenti attaccare | — |

`AbstractEnemyAI` applica il **Template Method**: `chooseAbility` è `final` e
racchiude la parte invariante — i controlli sugli argomenti — mentre le
sottoclassi implementano solo `select`. Nessuna strategia futura può dimenticare
un controllo.

`RandomAI` **riceve il generatore casuale dall'esterno** invece di crearlo:
fornendone uno inizializzato con un seme noto, le partite diventano
riproducibili e il comportamento verificabile con dei test.

Il motore di battaglia **non sa che gli avversari siano governati da una
strategia**: riceve due mosse già scelte. Alzare la difficoltà del torneo
significa quindi aggiungere una classe, non inserire condizioni in `Battle`.

---

## `application` — i casi d'uso

| Tipo | Responsabilità | Non le compete |
|---|---|---|
| `TournamentStage` *(record)* | Descrivere una tappa: avversario e strategia | Giocarla |
| `Tournament` *(classe)* | Gestire l'avanzamento fra le tappe, la vittoria, la sconfitta, il recupero | Le regole di combattimento |
| `GameContent` *(interfaccia)* | Fornire squadra e tappe di una partita | Come si giochi |
| `DefaultGameContent` | Realizzare la campagna predefinita | — |
| `GameProgress` *(record)* | Descrivere lo stato salvabile con soli valori elementari | Come venga memorizzato |
| `GameService` *(classe)* | Offrire in un punto solo i casi d'uso: avvia, riprendi, gioca un turno, salva | Presentare alcunché |
| `GameRepository` *(interfaccia)* | Dichiarare di che cosa il gioco ha bisogno per salvare | Come lo si faccia |
| `PersistenceException` | Segnalare un guasto di salvataggio senza rivelarne la natura | — |

**La strategia sta nella tappa, non nel torneo.** Comporre scale di difficoltà
diverse — crescente, alternata, a tema — non richiede di modificare `Tournament`,
che usa soltanto ciò che la tappa dichiara.

**`GameService` esiste per tenere sottile l'interfaccia grafica.** Il giocatore
dichiara la propria mossa, e il servizio si occupa del resto: sceglie quella
avversaria tramite la strategia della tappa, esegue il turno, registra l'esito e
fa avanzare il torneo. Grazie a questa facciata, nell'interfaccia non è possibile
infilare regole nemmeno volendo.

---

## `persistence` — un fornitore

| Tipo | Responsabilità |
|---|---|
| `JsonGameRepository` | Conservare e recuperare l'avanzamento in un file JSON |

Nessun guasto della libreria di serializzazione trapela verso l'esterno: viene
tradotto in `PersistenceException`, così chi ha salvato non deve sapere in che
formato lo si sia fatto per poter gestire un errore.

---

## `ui` — la presentazione

| Tipo | Responsabilità | Non le compete |
|---|---|---|
| `ArenaApplication` | Comporre le parti del gioco all'avvio e mostrare una schermata alla volta | Qualunque regola |
| `ScreenNavigator` *(interfaccia)* | Consentire a una schermata di chiederne un'altra | Sapere come si passi da una all'altra |
| `TitleView` | Offrire nuova partita o ripresa | — |
| `BattleView` | Mostrare la battaglia, inoltrare la mossa scelta, tradurre i resoconti in frasi | Calcolare, ordinare, decidere |
| `OutcomeView` | Annunciare l'esito del torneo | — |
| `FighterPanel` | Mostrare nome, elemento e punti vita di un combattente | — |

**`ArenaApplication` è l'unico punto che nomina le implementazioni concrete**
(`DefaultGameContent`, `JsonGameRepository`, `SpeedTurnOrder`). Tutte le altre
classi conoscono soltanto interfacce, quindi cambiare persistenza, contenuti o
regole d'ordine significa modificare una classe sola.

**`FighterPanel` non conserva stato**: a ogni aggiornamento rilegge il
combattente. Un'interfaccia che duplica i dati del modello finisce prima o poi
per mostrarne una versione divergente.
