# Arena — RPG a squadre con combattimento a turni

Progetto per il corso di **Metodologie di Programmazione, Modellazione e Gestione
della Conoscenza** — A.A. 2025/26, Università di Camerino.
Matricola 125949 — package `it.unicam.cs.mpgc.rpg125949`.

---

## Che cos'è Arena

Arena è un gioco di ruolo a turni. Il giocatore schiera una squadra di tre
combattenti, ciascuno con statistiche, elemento di appartenenza e un proprio
repertorio di mosse, e affronta cinque sfide di difficoltà crescente fino allo
scontro con il Campione dell'Arena.

Ogni turno il giocatore sceglie quale mossa usare e quale compagno mandare in
campo; l'avversario è governato da una strategia che cambia a ogni tappa,
passando da scelte casuali a un comportamento tattico capace di curarsi quando
è in difficoltà. L'avanzamento può essere salvato e ripreso in un momento
successivo.

## Come eseguirlo

```bash
git clone <url-del-repository>
cd arena-rpg
./gradlew build
./gradlew run
```

Non è richiesta alcuna installazione oltre a un JDK 21: Gradle viene fornito dal
*wrapper* incluso nel repository e, se sulla macchina manca un JDK 21, lo scarica
automaticamente tramite il meccanismo delle *toolchain*.

---

## Indice della documentazione

| Pagina | Contenuto |
|---|---|
| [Funzionalità](Funzionalita) | Che cosa il gioco fa, dal punto di vista di chi ci gioca |
| [Architettura](Architettura) | Come è organizzato il progetto e perché |
| [Responsabilità delle classi](Responsabilita) | Ogni classe e interfaccia, con la responsabilità che le compete |
| [Organizzazione dei dati e persistenza](Persistenza) | Come sono organizzati i dati e come vengono conservati |
| [Estendere il progetto](Estensioni) | I meccanismi previsti per aggiungere funzionalità |
| [Uso di strumenti di AI](Uso-di-strumenti-di-AI) | Dichiarazione dettagliata |

---

## Il progetto in numeri

| | |
|---|---|
| Classi e interfacce | 38 |
| Righe di codice sorgente | 2 387 |
| Righe di codice di test | 2 075 |
| Test automatici | 134, tutti superati |
| Dipendenze esterne | JavaFX (interfaccia), Jackson (salvataggio), JUnit (test) |

Il rapporto quasi paritario fra codice e test non è casuale: l'intero progetto è
stato sviluppato scrivendo prima il test e poi l'implementazione, come descritto
in [Uso di strumenti di AI](Uso-di-strumenti-di-AI).
