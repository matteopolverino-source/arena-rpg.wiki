# Funzionalità implementate

In questa pagina descrivo che cosa fa il gioco, dal punto di vista di chi ci
gioca.

## Il ciclo di gioco

```
   Schermata iniziale
   ├── Nuova partita ──┐
   └── Riprendi ───────┤
                       ▼
              ┌─── Battaglia ───┐
              │  scegli mossa   │
              │  cambia campione│
              │  salva partita  │
              └────────┬────────┘
                       │ avversario sconfitto
                       ▼
              squadra rimessa in forze
                       │
          ┌────────────┴────────────┐
          │ restano tappe           │ era l'ultima
          ▼                         ▼
    tappa successiva          schermata di esito
```

---

## Combattimento a turni

Ogni turno il giocatore sceglie una delle mosse note al combattente in campo;
l'avversario sceglie la propria tramite la strategia associata alla tappa. Le
due azioni vengono poi eseguite **in ordine di velocità**: agisce per primo chi
ha la statistica di velocità più alta.

Chi viene sconfitto prima del proprio turno **non agisce**: un combattente già
a terra non può colpire. A parità di velocità l'ordine resta quello di partenza:
l'ho scelto deliberatamente, per rendere le partite riproducibili.

## Elementi ed efficacia

Ogni combattente e ogni mossa appartengono a un elemento. Le relazioni formano
un ciclo:

```
        🔥 fuoco
        ↗        ↘
   💧 acqua  ←  🌿 natura
```

Il fuoco brucia la natura, la natura assorbe l'acqua, l'acqua spegne il fuoco.
Un attacco efficace vale **il doppio**, uno subito da un elemento in vantaggio
vale **la metà**. L'elemento neutro non partecipa al ciclo.

Ho alternato di proposito gli elementi degli avversari del torneo: **nessuno dei
tre combattenti della squadra è efficace contro tutti**, quindi per superare le
ultime tappe bisogna scegliere chi mandare in campo, non solo ripetere il colpo
più forte.

## Calcolo del danno

```
danno = (attacco × potenza della mossa) ÷ (difesa × 2) × efficacia elementare
```

Il danno di base viene calcolato per intero **prima** di applicare l'efficacia,
così un attacco superefficace vale esattamente il doppio di uno neutro, senza
scarti dovuti agli arrotondamenti. Ho stabilito che un attacco infligga sempre
**almeno un punto**: senza questa regola un difensore molto corazzato
diventerebbe invulnerabile e la battaglia non potrebbe concludersi.

## Squadre e sostituzioni

La squadra può contare fino a quattro combattenti; quella che ho preparato per
la campagna ne schiera tre:

| Combattente | Elemento | PV | Att | Dif | Vel | Ruolo |
|---|---|---:|---:|---:|---:|---|
| Kael | 🔥 fuoco | 130 | 48 | 32 | 42 | equilibrato |
| Mira | 💧 acqua | 105 | 52 | 24 | 65 | rapida e fragile |
| Toren | 🌿 natura | 160 | 38 | 45 | 25 | resistente e lento |

Il giocatore può mandare in campo un altro compagno in qualsiasi momento. Se il
combattente schierato viene sconfitto, la squadra ne schiera automaticamente un
altro fra quelli ancora in piedi; quando nessuno può più combattere, la squadra
è sconfitta.

## Tipi di mossa

Ho previsto due tipi di mossa, ed è l'abilità stessa a dichiarare su chi vada
applicata:

- **offensive**, che infliggono danno all'avversario;
- **curative**, che ripristinano punti vita a chi le usa.

Il valore mostrato al giocatore è sempre **l'effetto reale**: colpire un
avversario con 3 punti vita rimasti per 200 danni riporta 3, non 200.

## Il torneo

Il torneo ha cinque tappe di difficoltà crescente, con strategie avversarie
diverse:

| # | Tappa | Avversario | Strategia |
|---|---|---|---|
| 1 | Recluta della sabbia | Recluta ⬜ | casuale |
| 2 | Duellante del vicolo | Duellante 💧 | casuale |
| 3 | Sciamano delle radici | Sciamano 🌿 | aggressiva |
| 4 | Golem di ossidiana | Golem 🔥 | aggressiva |
| 5 | Campione dell'Arena | Campione ⬜ | tattica |

Le tre strategie si comportano così:

- **casuale** — sceglie una mossa a sorte, senza valutarla;
- **aggressiva** — sferra sempre il colpo più potente e non si cura mai, nemmeno
  in fin di vita: è prevedibile, e per questo battibile;
- **tattica** — attacca finché è in forze, ma si cura quando scende sotto il 35%
  dei punti vita; se è ferita e non ha cure disponibili, ripiega sull'attacco.

Fra una tappa e l'altra ho scelto di rimettere **completamente in forze** la
squadra del giocatore, compresi i compagni caduti: così ogni sfida si affronta a
parità di condizioni, e a decidere è la scelta delle mosse, non l'usura
accumulata.

## Salvataggio e ripresa

Il giocatore può salvare in qualsiasi momento durante una battaglia e riprendere
la partita in un'esecuzione successiva. Al termine del torneo il salvataggio
viene eliminato, perché una partita conclusa non è più riprendibile.

I dettagli sono in [Organizzazione dei dati e persistenza](Persistenza).

## Interfaccia grafica

L'ho realizzata con JavaFX; comprende tre schermate:

- **iniziale** — avvio di una nuova partita o ripresa di quella salvata;
- **battaglia** — barre dei punti vita con colore che cambia secondo la gravità
  delle ferite, pulsanti delle mosse del combattente in campo, pulsanti per
  cambiare campione, resoconto testuale dei colpi e indicatore di avanzamento
  nel torneo;
- **esito** — annuncio di vittoria o sconfitta.

---

## Funzionalità non implementate

Le ho escluse consapevolmente, per concentrare il lavoro sulla qualità della
struttura più che sulla quantità di contenuti. Nessuna richiede modifiche
all'architettura: in [Estendere il progetto](Estensioni) indico per ognuna il
punto di innesto previsto.

- effetti di stato prolungati (veleno, stordimento);
- avanzamento di livello e acquisizione di nuove mosse;
- oggetti consumabili e inventario;
- più salvataggi contemporanei.
