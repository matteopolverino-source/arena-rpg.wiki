# Dichiarazione sull'uso di strumenti di AI

In questa pagina descrivo quali strumenti di intelligenza artificiale ho usato
per realizzare il progetto, per quali attività e con quale metodo di lavoro,
come richiesto dalla specifica.

---

## Strumento

Ho usato **Claude (Anthropic)** attraverso **Claude Code**, un'interfaccia da
riga di comando che permette al modello di leggere e scrivere i file del
progetto ed eseguire comandi sulla macchina di sviluppo.

Non ho usato altri strumenti di AI.

---

## In sintesi

Ho usato Claude Code in modo esteso, per tutta la durata dello sviluppo, come
assistente di programmazione. Il lavoro si è diviso così:

| Io | Claude Code |
|---|---|
| Ho raccolto i requisiti: specifica del corso e checklist di consegna | Ha analizzato i requisiti e proposto come soddisfarli |
| Ho scelto il tipo di gioco e le tecnologie fra le alternative proposte | Ha proposto le alternative, confrontandole con i criteri di valutazione |
| Ho discusso e approvato ogni scelta progettuale prima che venisse realizzata | Ha proposto l'architettura e ha generato il codice sorgente e i test che la realizzano |
| Ho eseguito build e test e ho collaudato l'applicazione | Ha eseguito i test durante lo sviluppo e diagnosticato i problemi dell'ambiente |
| Ho creato e gestito il repository ed eseguito tutti i commit | Ha proposto come suddividere il lavoro in commit e i relativi messaggi |
| Ho rivisto e pubblicato README e Wiki | Ha redatto la documentazione |

---

## Il metodo di lavoro

Il lavoro ha seguito un ciclo **test-driven**, applicato a ogni classe del
dominio e del livello applicativo:

1. **Rosso** — si scrive il test della funzionalità desiderata, insieme a una
   versione minima e volutamente incompleta della classe.
2. **Verifica del rosso** — si esegue il test e **si controlla che fallisca per
   il motivo giusto**, cioè per l'assenza della funzionalità e non per un errore
   di scrittura.
3. **Verde** — si scrive il codice necessario a farlo passare, e lo si esegue.
4. **Rifattorizzazione** — si ripulisce il codice verificando che i test restino
   tutti superati.

Il secondo passaggio è quello che conta di più: un test che passa contro
un'implementazione vuota non verifica nulla. In più occasioni, infatti, sono
stati corretti i **test** e non il codice; alcuni esempi sono riportati più
avanti.

Il risultato sono **134 test automatici** e un rapporto quasi paritario fra
righe di codice sorgente (2 387) e righe di test (2 075).

Ogni unità di lavoro completata l'ho registrata con un commit, così che la
cronologia del repository rispecchi lo sviluppo passo per passo.

---

## Uso dell'AI, fase per fase

### Definizione del progetto

Claude Code mi ha proposto quattro possibili tipologie di gioco di ruolo,
confrontate con i criteri di valutazione del corso: ricchezza del modello di
dominio, occasioni di applicare i principi SOLID, realizzabilità
dell'interfaccia grafica nei tempi disponibili. **Ho scelto io** il gioco a
squadre con combattimento a turni, e fra le opzioni proposte ho scelto Java 21
e JavaFX.

### Architettura

La suddivisione in quattro strati (`domain`, `application`, `persistence`, `ui`)
con dipendenze rivolte verso l'interno me l'ha proposta e motivata Claude Code;
l'ho discussa e approvata prima di procedere, e lo stesso vale per le scelte
successive. Le motivazioni sono riportate nelle pagine
[Architettura](Architettura) e [Responsabilità delle classi](Responsabilita).

### Codice sorgente e test

Il codice Java e i test automatici sono stati generati con Claude Code, una
classe alla volta, a partire dalle scelte progettuali che avevo approvato e
seguendo il ciclo descritto sopra. Questo vale per il dominio, il livello
applicativo, la persistenza e l'interfaccia grafica.

Durante lo sviluppo ho eseguito build e test per verificare il funzionamento,
e alla fine ho collaudato a mano l'applicazione, giocando il torneo e provando
salvataggio e ripresa della partita.

### Diagnosi di problemi dell'ambiente di sviluppo

Il caso più rilevante: al primo tentativo di compilazione Gradle non riusciva a
scaricare alcuna dipendenza. Claude Code ha individuato la causa nella scansione
SSL/TLS dell'antivirus installato sul mio computer, che intercetta il traffico
HTTPS e lo firma con un certificato proprio: Windows si fida di quel
certificato, la macchina virtuale Java — che ha un archivio separato — no.

Si tratta di una configurazione locale del mio computer e **non fa parte del
repository**, che compila senza alcun accorgimento su un sistema privo di
quell'antivirus.

### Gestione del repository

Claude Code mi ha proposto come suddividere il lavoro in commit e i relativi
messaggi. Il repository l'ho creato e gestito io, e tutti i commit li ho
eseguiti e pubblicati io dal mio account.

### Documentazione

I commenti Javadoc, il README e le pagine di questa Wiki sono stati redatti con
Claude Code a partire dalle scelte progettuali discusse; li ho rivisti prima di
pubblicarli.

---

## Errori emersi e corretti durante lo sviluppo

Li riporto perché documentano che le proposte dello strumento sono state
verificate e non accettate passivamente.

**Un test con dati incoerenti.** Nel test
`theSecondCompanionCanThenFightTheFollowingRound` le statistiche erano tali che
l'eroe eliminava l'avversario prima che questi potesse agire: il test avrebbe
continuato a fallire anche con l'implementazione corretta. È emerso ricalcolando
la formula del danno; le statistiche sono state corrette e si è verificato che
il test fallisse ancora per il motivo giusto prima di proseguire.

**Test che non discriminavano.** Due test sul calcolo del danno confrontavano
soltanto rapporti fra valori (`neutro × 2`): con un'implementazione che
restituiva zero il rapporto reggeva comunque, e i test passavano senza
verificare nulla. Sono stati rinforzati aggiungendo la verifica che il danno di
riferimento fosse positivo.

**Un falso allarme sui fine riga.** Era stato segnalato che il file `gradlew`
risultasse salvato con terminatori di riga Windows, cosa che lo avrebbe reso
inservibile su Linux e macOS. L'ispezione byte per byte del contenuto registrato
ha mostrato che il file era corretto e che il conteggio precedente era un
artefatto degli strumenti di analisi.

**Il permesso di esecuzione di `gradlew`.** Controllando la checklist di
consegna è emerso che il wrapper era registrato in Git senza il permesso di
esecuzione: su Windows non si nota, ma su Linux e macOS `./gradlew` sarebbe
fallito. L'ho corretto con un commit dedicato.

**Un'affermazione imprecisa nella documentazione.** Una prima stesura della
pagina [Architettura](Architettura) sosteneva che una sola classe nominasse il
formato JSON; la verifica ha mostrato che il nome compare anche in
`ArenaApplication`, sia pure solo per scegliere l'implementazione all'avvio. La
frase è stata corretta.

---

## Considerazione conclusiva

Ho usato Claude Code come un collaboratore tecnico esperto ma fallibile: rapido
nel produrre codice di buona fattura, ma con proposte da capire e verificare
prima di accettarle. La disciplina test-driven è stata il principale strumento
di quella verifica, perché obbliga a dichiarare in anticipo il comportamento
atteso e a osservare il fallimento prima di fidarsi del successo.
