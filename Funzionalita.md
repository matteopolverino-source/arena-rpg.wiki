# Funzionalità implementate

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
a terra non può colpire. A parità di velocità l'ordine resta quello di partenza,
scelta deliberata per rendere le partite riproducibili.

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

Il torneo alterna di proposito gli elementi degli avversari: **nessuno dei tre
combattenti della squadra è efficace contro tutti**, quindi superare le ultime
tappe richiede di scegliere chi mandare in campo, non solo di ripetere il colpo
più forte.

## Calcolo del danno

```
danno = (attacco × potenza della mossa) ÷ (difesa × 2) × efficacia elementare
```

Il danno di base è calcolato per intero **prima** di applicare l'efficacia, così
un attacco superefficace vale esattamente il doppio di uno neutro senza scarti
dovuti agli arrotondamenti. Un attacco infligge sempre **almeno un punto**:
senza questa regola un difensore molto corazzato diventerebbe invulnerabile e la
battaglia non potrebbe concludersi.

## Squadre e sostituzioni

La squadra può contare fino a quattro combattenti; quella predefinita ne
schiera tre:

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

Sono previsti due tipi di mossa, ed è l'abilità stessa a dichiarare su chi vada
applicata:

- **offensive**, che infliggono danno all'avversario;
- **curative**, che ripristinano punti vita a chi le usa.

Il valore riportato al giocatore è sempre **l'effetto reale**: colpire un
avversario con 3 punti vita rimasti per 200 danni riporta 3, non 200.

## Il torneo

Cinque tappe di difficoltà crescente, con strategie avversarie diverse:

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
  in fin di vita: è prevedibile e per questo battibile;
- **tattica** — attacca finché è in forze, ma si cura quando scende sotto il 35%
  dei punti vita; se è ferita e non ha cure disponibili, ripiega sull'attacco.

Fra una tappa e l'altra la squadra del giocatore viene **rimessa completamente
in forze**, compresi i compagni caduti: ogni sfida va affrontata a parità di
condizioni, così che a decidere sia la scelta delle mosse e non l'usura
accumulata.

## Salvataggio e ripresa

Il giocatore può salvare in qualsiasi momento durante una battaglia e riprendere
la partita in un'esecuzione successiva. Al termine del torneo il salvataggio
viene eliminato: una partita conclusa non è più riprendibile.

I dettagli sono descritti in [Organizzazione dei dati e persistenza](Persistenza).

## Interfaccia grafica

Realizzata con JavaFX, comprende tre schermate:

- **iniziale** — avvio di una nuova partita o ripresa di quella salvata;
- **battaglia** — barre dei punti vita con colore variabile secondo la gravità
  delle ferite, pulsanti delle mosse del combattente in campo, pulsanti per
  cambiare campione, resoconto testuale dei colpi e indicatore di avanzamento
  nel torneo;
- **esito** — annuncio di vittoria o sconfitta.

---

## Funzionalità non implementate

Sono state escluse consapevolmente, per concentrare il lavoro sulla qualità
della struttura anziché sulla quantità di contenuti. Nessuna di esse richiede
modifiche all'architettura: [Estendere il progetto](Estensioni) descrive per
ognuna il punto di innesto previsto.

- effetti di stato prolungati (veleno, stordimento);
- avanzamento di livello e acquisizione di nuove mosse;
- oggetti consumabili e inventario;
- più salvataggi contemporanei.
