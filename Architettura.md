# Architettura

## Il principio che governa tutto: le dipendenze puntano verso l'interno

Il progetto è diviso in quattro strati. La regola è una sola e non ha eccezioni:
**uno strato può conoscere solo quelli più interni di sé.**

```
┌──────────────────────────────────────────────────────────┐
│  ui                                    JavaFX            │
│  ArenaApplication, TitleView, BattleView, OutcomeView    │
│  FighterPanel, ScreenNavigator                           │
└───────────────────────────┬──────────────────────────────┘
                            │ conosce
                            ▼
┌──────────────────────────────────────────────────────────┐
│  application                     nessuna dipendenza      │
│  GameService, Tournament, TournamentStage                │  ◄── persistence
│  GameContent, DefaultGameContent, GameProgress           │     implementa
│  port/ GameRepository, PersistenceException              │     la porta
└───────────────────────────┬──────────────────────────────┘
                            │ conosce
                            ▼
┌──────────────────────────────────────────────────────────┐
│  domain                          nessuna dipendenza      │
│  character/ Fighter, Stats, Team                         │
│  combat/    Battle, Ability, DamageCalculator, TurnOrder │
│  ai/        EnemyAI e le sue strategie                   │
└──────────────────────────────────────────────────────────┘
```

`persistence` sta a lato e non sopra: non è uno strato che gli altri usano, ma
un fornitore che *implementa* un'interfaccia dichiarata da `application`.

## Che cosa garantisce questa disposizione

**Nessuna classe di `domain` o di `application` importa JavaFX.** È verificabile
in un secondo:

```bash
grep -r "javafx" src/main/java/it/unicam/cs/mpgc/rpg125949/domain \
                 src/main/java/it/unicam/cs/mpgc/rpg125949/application
# nessun risultato
```

Di conseguenza, affiancare un'interfaccia web o mobile significa **scrivere un
nuovo package accanto a `ui`**, riutilizzando integralmente regole di
combattimento, avanzamento del torneo e salvataggio. È esattamente la richiesta
della specifica di progetto: garantire possibili future estensioni su più
dispositivi.

Allo stesso modo, **una sola classe dell'intero progetto sa cosa sia JSON**:
`JsonGameRepository`. Il nome compare in un secondo punto, `ArenaApplication`,
ma soltanto per *sceglierla* all'avvio: è il punto di composizione, dove si
decide quali implementazioni usare, e non usa la libreria di serializzazione.
Sostituire il formato di salvataggio significa quindi scrivere una nuova classe
e cambiare una riga in `ArenaApplication`.

---

## I quattro strati, uno per uno

### `domain` — le regole del gioco

Contiene il modello e le regole, e non dipende da nulla. È diviso in tre aree:

- **`character`** — chi combatte: `Fighter`, le sue `Stats`, la sua `Team`.
- **`combat`** — come si combatte: il motore `Battle`, le `Ability`, il calcolo
  del danno, l'ordine dei turni, gli elementi.
- **`ai`** — chi decide le mosse degli avversari.

### `application` — i casi d'uso

Coordina gli oggetti di dominio per realizzare ciò che il giocatore vuole fare:
giocare un turno, avanzare nel torneo, salvare, riprendere. Non contiene regole
di combattimento; le **usa**.

Contiene anche il sottopackage `port`, dove è dichiarato di che cosa lo strato
ha bisogno dal mondo esterno.

### `persistence` — un fornitore

Implementa le porte dichiarate da `application`. Oggi con un file JSON, domani
con quello che serve.

### `ui` — la presentazione

Mostra lo stato e inoltra i comandi. 643 righe che non contengono **nessuna
regola di gioco**: nessun calcolo di danno, nessuna decisione su chi agisca per
primo, nessun controllo su quando una battaglia sia conclusa.

L'unica cosa che le compete davvero è tradurre i resoconti in frasi: il dominio
restituisce numeri, la lingua italiana vive soltanto qui. Se il dominio
producesse "Kael infligge 38 danni", una futura versione web si porterebbe
dietro l'italiano incorporato nella logica di gioco.

---

## I principi SOLID, dove si vedono nel codice

### Responsabilità singola (SRP)

Il caso più evidente è il combattimento, che avrebbe potuto benissimo stare in
un'unica classe e invece è diviso fra quattro:

| Classe | Fa **soltanto** questo |
|---|---|
| `Battle` | stabilisce chi agisce, su chi, e quando lo scontro finisce |
| `DamageCalculator` | calcola quanto danno infligge un colpo |
| `TurnOrder` | stabilisce l'ordine in cui si agisce |
| `Ability` | produce il proprio effetto |

`Battle` non sa come si calcola un danno; `DamageCalculator` non sa che esistano
i turni. È questa divisione a impedire la nascita di una classe che sa tutto.

### Aperto/chiuso (OCP)

Le estensioni previste si realizzano **aggiungendo classi**, mai modificandone:

- una mossa nuova → una classe che estende `AbstractAbility`;
- un avversario più scaltro → una classe che estende `AbstractEnemyAI`;
- un bilanciamento diverso → un'altra `EffectivenessChart` o un altro
  `DamageCalculator`;
- un formato di salvataggio diverso → un'altra implementazione di
  `GameRepository`.

In nessuno di questi casi si tocca `Battle`, `Tournament` o l'interfaccia
grafica.

### Sostituzione di Liskov (LSP)

`HealAbility` fa l'opposto di `DamageAbility`, eppure `Battle` le usa allo stesso
modo senza mai distinguerle. Non c'è un solo `instanceof` in tutto il progetto:
quando il motore deve sapere chi colpire, **lo chiede all'abilità** tramite
`getTargetType()`.

### Segregazione delle interfacce (ISP)

Le interfacce hanno un metodo, al massimo tre: `TurnOrder` ne dichiara uno,
`EffectivenessChart` uno, `DamageCalculator` uno, `EnemyAI` uno. Nessuna classe
è costretta a implementare metodi che non la riguardano.

### Inversione delle dipendenze (DIP)

`GameRepository` è dichiarata in `application/port`, cioè **accanto a chi la
usa** e non insieme all'implementazione. Lo strato applicativo dichiara di che
cosa ha bisogno e sono le implementazioni ad adeguarsi.

Lo stesso vale per `DamageCalculator`, che le abilità ricevono dall'esterno, e
per il generatore casuale, che `RandomAI` non crea ma riceve — scelta che rende
le partite riproducibili e i test deterministici.

---

## Una scelta discutibile, dichiarata

Fra i package `domain.character` e `domain.combat` esiste una **dipendenza
circolare**: `Fighter` conosce `Ability` (possiede un repertorio di mosse) e
`Ability` conosce `Fighter` (agisce su combattenti).

È deliberata. Un combattente e le sue mosse sono concetti mutuamente dipendenti
dello stesso modello: spezzare il ciclo richiederebbe interfacce ponte o un
sistema a eventi, aggiungendo complessità senza alcun beneficio concreto. Il
ciclo resta confinato all'interno del dominio e non attraversa gli strati, che
è il vincolo che conta davvero per l'estendibilità.
