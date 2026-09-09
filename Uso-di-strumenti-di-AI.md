# Dichiarazione sull'uso di strumenti di AI

Questa pagina descrive in dettaglio quali strumenti di intelligenza artificiale
sono stati impiegati nella realizzazione del progetto, per quali attività e con
quale metodo di lavoro, come richiesto dalla specifica.

---

## Strumento impiegato

**Claude (Anthropic)**, utilizzato attraverso **Claude Code**, un'interfaccia da
riga di comando che consente al modello di leggere e scrivere i file del
progetto ed eseguire comandi sulla macchina di sviluppo.

Non sono stati utilizzati altri strumenti di AI.

---

## Sintesi

Lo strumento è stato usato **estesamente**, per l'intera durata dello sviluppo e
su tutte le attività tecniche: progettazione dell'architettura, scrittura del
codice sorgente, scrittura dei test, diagnosi di problemi dell'ambiente e stesura
della documentazione.

Le decisioni progettuali sono state discusse e approvate volta per volta; la
verifica del funzionamento, l'esecuzione dell'applicazione e la gestione del
repository sono state svolte manualmente.

---

## Metodo di lavoro adottato

Lo sviluppo ha seguito il ciclo **test-driven development**, applicato in modo
sistematico a ogni classe del dominio e del livello applicativo:

1. **Rosso** — viene scritto il test della funzionalità desiderata, insieme a una
   implementazione minima e volutamente incompleta della classe.
2. **Verifica del rosso** — il test viene eseguito e **si controlla che fallisca
   per il motivo giusto**, cioè per l'assenza della funzionalità e non per un
   errore di compilazione o di scrittura.
3. **Verde** — si scrive il codice necessario a farlo passare, e lo si esegue.
4. **Rifattorizzazione** — si ripulisce il codice verificando che i test restino
   tutti superati.

Il passaggio 2 è stato applicato con rigore, ed è la ragione per cui in più
occasioni sono stati corretti i **test** anziché il codice: un test che passa
contro un'implementazione vuota non sta verificando nulla. Alcuni esempi
concreti sono riportati più avanti.

Il risultato sono **134 test automatici** e un rapporto quasi paritario fra
righe di codice sorgente (2 387) e righe di test (2 075).

---

## Attività svolte con l'ausilio dell'AI

### Definizione del progetto

Sono state proposte quattro possibili tipologie di gioco di ruolo, confrontate
rispetto ai criteri di valutazione del corso — ricchezza del modello di dominio,
occasioni di applicare i principi SOLID, realizzabilità dell'interfaccia grafica
nei tempi disponibili. **La scelta finale è stata mia**, così come l'ambientazione
e l'impostazione del torneo.

### Progettazione dell'architettura

La suddivisione in quattro strati (`domain`, `application`, `persistence`, `ui`)
con dipendenze rivolte verso l'interno è stata proposta e motivata dallo
strumento, discussa e approvata. Le motivazioni delle singole scelte sono
riportate nelle pagine [Architettura](Architettura) e
[Responsabilità delle classi](Responsabilita).

### Scrittura del codice sorgente

**Il codice Java del progetto è stato scritto dallo strumento**, seguendo il
ciclo descritto sopra e la mia approvazione preventiva delle scelte di
progettazione. Questo vale per le classi di dominio, il livello applicativo, la
persistenza e l'interfaccia grafica.

### Scrittura dei test

Tutti i test automatici sono stati scritti dallo strumento, **prima** del codice
che verificano.

### Diagnosi di problemi dell'ambiente di sviluppo

Il caso più rilevante: al primo tentativo di compilazione, Gradle non riusciva a
scaricare alcuna dipendenza. La causa è stata individuata nella funzione di
scansione SSL/TLS dell'antivirus installato sulla macchina, che intercetta il
traffico HTTPS e lo firma con un certificato proprio; Windows si fida di quel
certificato ma la macchina virtuale Java, che possiede un archivio separato, no.

Si tratta di una configurazione locale della macchina di sviluppo e **non fa
parte del repository**, che compila senza alcun accorgimento su un sistema privo
di quell'antivirus.

### Documentazione

I commenti Javadoc, il file README e le pagine di questa Wiki sono stati redatti
dallo strumento sulla base delle scelte progettuali discusse.

---

## Attività svolte senza l'ausilio dell'AI

- **Scelta del tipo di gioco**, dell'ambientazione e della struttura del torneo.
- **Approvazione di ogni scelta progettuale** prima della sua realizzazione.
- **Esecuzione e collaudo manuale** dell'applicazione grafica.
- **Gestione del repository**: tutti i commit sono stati creati e inviati da me.
- **Creazione e configurazione** del repository GitHub e della Wiki.

---

## Errori dello strumento individuati e corretti

Sono riportati perché documentano che il lavoro prodotto è stato verificato e
non accettato passivamente.

**Test formulati con dati incoerenti.** Nel test
`theSecondCompanionCanThenFightTheFollowingRound` le statistiche scelte facevano
sì che l'eroe eliminasse l'avversario prima che questi potesse agire: il test
avrebbe continuato a fallire anche con l'implementazione corretta. È stato
individuato ricalcolando a mano la formula del danno e corretto modificando le
statistiche, dopodiché si è verificato che fallisse ancora per il motivo giusto
prima di procedere.

**Test che non discriminavano.** Due test sul calcolo del danno confrontavano
soltanto rapporti fra valori (`neutro × 2`): con un'implementazione che
restituiva zero il rapporto reggeva banalmente e i test passavano senza
verificare nulla. Sono stati rinforzati aggiungendo la verifica che il danno di
riferimento fosse positivo.

**Un falso allarme sui fine riga.** Era stato segnalato che il file `gradlew`
risultasse salvato con terminatori di riga Windows, il che lo avrebbe reso
inservibile su Linux e macOS. L'ispezione byte per byte del contenuto
effettivamente registrato ha mostrato che il file era corretto e che il conteggio
precedente era un artefatto degli strumenti di analisi usati.

**Un'affermazione imprecisa nella documentazione.** Una prima stesura della
pagina [Architettura](Architettura) sosteneva che una sola classe dell'intero
progetto nominasse il formato JSON. La verifica ha mostrato che il nome compare
anche in `ArenaApplication`, sia pure per il solo scopo di scegliere quale
implementazione usare all'avvio. La frase è stata corretta.

---

## Considerazione conclusiva

Lo strumento è stato impiegato come un collaboratore tecnico esperto ma
fallibile: capace di produrre rapidamente codice di buona fattura, ma le cui
proposte richiedono di essere comprese e verificate prima di essere accettate.
La disciplina test-driven è stata lo strumento principale di quella verifica,
perché costringe a dichiarare in anticipo il comportamento atteso e a osservare
il fallimento prima di fidarsi del successo.
