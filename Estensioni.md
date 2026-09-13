# Estendere il progetto

Ho costruito il progetto in modo che le aggiunte più prevedibili si facciano
**scrivendo classi nuove, non modificando quelle esistenti**. In questa pagina
elenco i punti di innesto che ho previsto e, per ciascuno, che cosa occorre
toccare.

La colonna che conta è l'ultima.

| Si vuole aggiungere… | Si scrive… | Si modifica… |
|---|---|---|
| Una nuova mossa | una classe che estende `AbstractAbility` | **nulla** |
| Un nuovo elemento | una voce in `Element` e una nella tabella | **nulla nel motore** |
| Un avversario più scaltro | una classe che estende `AbstractEnemyAI` | **nulla** |
| Un bilanciamento diverso | un'altra `EffectivenessChart` o `DamageCalculator` | **nulla** |
| Un altro ordine di turno | un'altra `TurnOrder` | **nulla** |
| Un altro torneo o altri personaggi | un'altra `GameContent` | **nulla** |
| Un altro formato di salvataggio | un'altra `GameRepository` | una riga in `ArenaApplication` |
| Un'interfaccia web o mobile | un package accanto a `ui` | **nulla** |

---

## Aggiungere una mossa

Le mosse sono lo Strategy più usato del progetto. Una nuova si scrive così:

```java
public class DrainAbility extends AbstractAbility {

    private final int power;
    private final DamageCalculator calculator;

    public DrainAbility(String name, Element element, int power, DamageCalculator calculator) {
        super(name, element);
        this.power = requirePositive(power, "power");
        this.calculator = Objects.requireNonNull(calculator);
    }

    @Override
    public TargetType getTargetType() {
        return TargetType.OPPONENT;
    }

    @Override
    public int estimateEffect(Fighter user, Fighter target) {
        return calculator.computeDamage(user, target, power, getElement());
    }

    @Override
    public int applyTo(Fighter user, Fighter target) {
        int before = target.getCurrentHp();
        target.takeDamage(estimateEffect(user, target));
        int inflicted = before - target.getCurrentHp();
        user.heal(inflicted / 2);          // assorbe metà del danno inflitto
        return inflicted;
    }
}
```

Basta poi assegnarla a un combattente in `DefaultGameContent`. **Non si tocca
`Battle`**, che individua il bersaglio chiedendolo all'abilità, né si toccano le
strategie avversarie, che la confronteranno automaticamente con le altre tramite
`estimateEffect`.

## Aggiungere un elemento

Si aggiunge la voce all'enumerazione e se ne dichiara la relazione nella tabella
di efficacia:

```java
public enum Element { FIRE, WATER, NATURE, LIGHTNING, NEUTRAL }
```

```java
cycle.put(Element.LIGHTNING, Element.WATER);   // il fulmine percorre l'acqua
```

Il calcolo del danno non cambia: la ricerca del moltiplicatore avviene su una
mappa, in tempo costante, e non dipende da quanti elementi esistano.

Un test già presente, `everyPairOfElementsHasAMultiplier`, **fallisce subito** se
si aggiunge un elemento senza dichiararne le relazioni, invece di produrre in
silenzio danni sbagliati durante una partita.

## Aggiungere una strategia avversaria

```java
public class CowardlyAI extends AbstractEnemyAI {

    @Override
    protected Ability select(Fighter self, Fighter opponent, List<Ability> available) {
        // attacca solo quando l'avversario è debole, altrimenti si cura
        ...
    }
}
```

Poi la si associa a una tappa. La validazione degli argomenti è già garantita
dalla classe base, che applica il Template Method: `chooseAbility` è `final`,
quindi nessuna strategia può dimenticare un controllo.

## Cambiare il bilanciamento

Formula di danno e tabella di efficacia sono entrambe dietro interfacce. Per
introdurre i colpi critici, per esempio:

```java
public class CriticalDamageCalculator implements DamageCalculator {
    // avvolge quello standard e ogni tanto raddoppia il danno
}
```

e si passa la nuova formula a `DefaultGameContent`. Il motore di battaglia non
se ne accorge.

## Cambiare contenuti e struttura del torneo

`GameContent` dichiara *cosa* si gioca, separatamente da *come* si gioca.
Un'implementazione diversa può leggere personaggi e tappe da un file di
configurazione, proporre più campagne o generarle a caso:

```java
public class FileBasedGameContent implements GameContent {
    // legge squadra e tappe da un file, senza toccare il resto del progetto
}
```

## Cambiare il modo di salvare

Si implementa la porta:

```java
public class SqliteGameRepository implements GameRepository {
    public void save(GameProgress progress) { ... }
    public Optional<GameProgress> load()   { ... }
    public void clear()                     { ... }
}
```

e si cambia **una riga** in `ArenaApplication`, l'unico punto in cui si decide
quali implementazioni usare. Nessuna regola di gioco viene toccata.

## Aggiungere un'interfaccia web o mobile

È l'estensione che la specifica di progetto chiede esplicitamente di rendere
possibile, e la garantisce la direzione delle dipendenze: **nessuna classe di
`domain` o di `application` importa JavaFX.**

Si verifica con un comando:

```bash
grep -r "javafx" src/main/java/it/unicam/cs/mpgc/rpg125949/domain \
                 src/main/java/it/unicam/cs/mpgc/rpg125949/application
# nessun risultato
```

Una nuova interfaccia deve quindi soltanto:

1. costruire un `GameService` come fa `ArenaApplication`;
2. chiamare `startNewGame()` o `resumeSavedGame()`;
3. mostrare lo stato leggendo `Tournament` e `Battle`;
4. inoltrare la mossa scelta con `playRound(ability)`.

Regole di combattimento, avanzamento del torneo e salvataggio si riutilizzano
per intero, perché **nessuna regola vive nell'interfaccia**: le 643 righe del
package `ui` non contengono un solo calcolo di danno né una sola decisione su
chi agisca per primo.

---

## Le estensioni non implementate, e dove si innesterebbero

| Funzionalità | Punto di innesto |
|---|---|
| Effetti di stato prolungati (veleno, stordimento) | Una `StatusEffect` applicata dalle abilità e consumata da `Battle` a fine turno |
| Avanzamento di livello | `Fighter` riceve esperienza; `Tournament` la assegna a fine tappa |
| Oggetti consumabili | Nuove implementazioni di `Ability`, gestite da un inventario in `Team` |
| Più salvataggi | `GameRepository` riceve un identificativo di partita |
| Squadre avversarie di più membri | Già possibile: `TournamentStage` accetta un `Team`, che ne ammette fino a quattro |

L'ultima riga merita una nota: **il supporto a squadre avversarie di più membri
esiste già ed è testato**, ma nella campagna predefinita non l'ho usato. Per
aggiungere un avversario con due combattenti basta elencarli in
`DefaultGameContent`.
