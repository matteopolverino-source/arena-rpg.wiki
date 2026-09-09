# Organizzazione dei dati e persistenza

## Come sono organizzati i dati in memoria

I dati del gioco vivono come **oggetti di dominio**, non come righe o tabelle.
La struttura è ad albero e rispecchia il modello concettuale:

```
Tournament
├── Team (giocatore)
│   ├── Fighter ── Stats (immutabile)
│   │           └── List<Ability>
│   ├── Fighter …
│   └── Fighter …
├── List<TournamentStage>
│   └── TournamentStage ── Team (avversari) + EnemyAI
└── Battle (dello scontro in corso)
```

La distinzione che governa tutto è fra **ciò che cambia** e **ciò che non
cambia**:

| Non cambia mai durante una partita | Cambia |
|---|---|
| nome, elemento, statistiche di base | punti vita correnti |
| repertorio di mosse | chi è in campo |
| composizione delle squadre | tappa raggiunta |
| tappe del torneo e loro strategie | esito della battaglia in corso |

Questa distinzione non è una curiosità: **è ciò che determina che cosa venga
salvato.**

---

## Che cosa viene salvato, e che cosa no

Viene salvato **solo ciò che cambia**:

```json
{
  "stageIndex" : 2,
  "healthByFighter" : {
    "Kael" : 84,
    "Mira" : 105,
    "Toren" : 160
  }
}
```

Statistiche, elementi e abilità **non compaiono** nel salvataggio. Al
caricamento vengono ricostruiti dai contenuti di gioco, e dal file arrivano
soltanto la tappa raggiunta e i punti vita.

Il motivo è concreto: **salvare dati immutabili è duplicazione, e la
duplicazione prima o poi diverge.** Se un domani si ribilanciassero le
statistiche di Kael, un salvataggio che le contenesse continuerebbe a
reimporre i vecchi valori, e la partita ripresa si comporterebbe diversamente
da una nuova. Salvando solo lo stato mutevole il problema non si pone.

Il nome del combattente fa da chiave, motivo per cui i nomi della squadra devono
essere distinti — c'è un test che lo verifica.

---

## Come è garantita la persistenza

### La porta e la sua implementazione

```
   application                            persistence
   ┌────────────────────────┐             ┌──────────────────────┐
   │  GameService           │             │  JsonGameRepository  │
   │      │ usa             │             │        │             │
   │      ▼                 │  implementa │        │             │
   │  GameRepository  ◄─────┼─────────────┘        │             │
   │  (interfaccia)         │             │   Jackson + file     │
   └────────────────────────┘             └──────────────────────┘

        La freccia punta verso l'interno: è application a
        dettare il contratto, persistence ad adeguarsi.
```

`GameRepository` è dichiarata in `application/port`, cioè **accanto a chi la
usa** e non insieme all'implementazione. È l'inversione delle dipendenze
applicata: lo strato applicativo dichiara di che cosa ha bisogno, e sono le
implementazioni ad adeguarsi. Il gioco non sa se l'avanzamento finisca in un
file, in un database o su un servizio remoto.

Il contratto è di tre metodi:

| Metodo | Effetto |
|---|---|
| `save(GameProgress)` | Registra l'avanzamento, sostituendo il precedente |
| `load()` | Restituisce l'avanzamento salvato, o vuoto se non esiste |
| `clear()` | Elimina il salvataggio; ripeterlo su nulla non è un errore |

### Il formato di scambio

`GameProgress` contiene **soltanto valori elementari**: un numero intero e una
mappa da stringhe a numeri. Nessun oggetto di dominio.

È una scelta deliberata, e ha una conseguenza importante in due direzioni:

- il formato di memorizzazione **non deve conoscere** combattenti, abilità o
  strategie;
- il dominio **non deve deformarsi** per essere serializzabile.

Quest'ultimo punto è l'errore che si voleva evitare: annotare le classi di
dominio con marcatori della libreria di serializzazione le legherebbe per sempre
a quella libreria, facendo entrare una scelta tecnica dentro il modello. Nel
progetto **nessuna classe di dominio ha annotazioni di serializzazione**, e un
test verifica che `GameProgress` continui a contenere solo tipi elementari.

### Dove finisce il file

```
<cartella personale dell'utente>/.arena-rpg/partita.json
```

Fuori dalla cartella del programma, così il salvataggio sopravvive a una
ricompilazione e non finisce mai nel repository. La cartella viene creata se
manca.

Il file è **impaginato e leggibile da una persona**: è il modo più semplice per
verificare un salvataggio senza avviare il gioco, e c'è un test che lo garantisce.

### Gestione degli errori

Nessuna eccezione della libreria di serializzazione trapela verso l'esterno:
file illeggibile, contenuto malformato o valori incoerenti vengono tutti
tradotti in `PersistenceException`. Chi ha chiesto di salvare non deve sapere
che sotto c'è del JSON per poter reagire a un guasto.

### Quando avviene il salvataggio

Il salvataggio è **esplicito**: avviene quando il giocatore preme *Salva
partita* durante una battaglia. Al termine del torneo il salvataggio viene
eliminato, perché una partita conclusa non è più riprendibile e lasciarne
traccia farebbe comparire un pulsante *Riprendi* che riporterebbe a uno scontro
già deciso.

---

## Come verificarlo

I dieci test di `JsonGameRepositoryTest` coprono salvataggio e rilettura,
sostituzione di un salvataggio precedente, cancellazione, creazione della
cartella mancante, leggibilità del file e traduzione di un salvataggio
danneggiato in `PersistenceException`.

`GameServiceTest` verifica inoltre il ciclo completo — salva, ricostruisci,
riprendi — usando un archivio **in memoria**: un'implementazione vera della
porta, non un simulacro, che è anche la dimostrazione pratica che la porta
funziona con implementazioni diverse.
