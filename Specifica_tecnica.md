# 1 Introduzione
## 1.1 Scopo della specifica tecnica
Questo documento è rivolto a tutti gli stakeholder coinvolti nel progetto **Key Wallet App**, una applicazione pensata per studiare gli algoritmi di crittografia attraverso la generazione di coppie di chiavi pubbliche/private e che simula lo scambio di denaro che avviene nelle blockchain attraverso l'invio di messaggi.Il documento fornisce una visione dettagliata sull'architettura di sistema, delle tecnologie implementate e delle scelte progettuali effettuate. Include anche i diagrammi UML delle classi e delle attività per descrivere il funzionamento del sistema in modo chiaro e strutturato.
## 1.2 Scopo del prodotto
Il prodotto consiste in un'applicazione per la generazione e gestione di wallet crittografici, incluse le relative coppie di chiavi private e pubbliche. Il sistema è stato sviluppato adottando standard crittografici robusti per assicurare integrità e riservatezza delle chiavi. Inoltre il prodotto è studiato anche per vederne il funzionamento infatti è stato sviluppato un sistema di chat end-to-end che utilizza le chiavi pubbliche e private degli utenti per proteggere le loro conversazioni da attacchi esterni.
# 2 Tecnologie
Questa sezione fornisce una panoramica dettagliata delle tecnologie impiegate nello sviluppo del sistema software. Vengono esaminate le piattaforme, gli strumenti, i linguaggi, i framework e le risorse utilizzate nel corso del progetto.

## 2.1 Linguaggi di programmazione
### 2.1.1 Dart
Per la realizzazione del progetto è stato utilizzato il linguaggio di programmazione **[Dart](https://dart.dev/)** nella sua versione 3.9.2 (stabile). Dart è un linguaggio orientato agli oggetti sviluppato da Google nel 2011, noto per la sua versatilità e le sue prestazioni.

#### Vantaggi:

*   **Sviluppo cross-platform:** Dart, in combinazione con Flutter, consente di creare applicazioni native per Android, iOS, desktop e server, a partire da un'unica codebase.
*   **Sintassi intuitiva:** Dart presenta una sintassi chiara e semplice, ispirata a linguaggi come Java e JavaScript, facilitando la curva di apprendimento.
*   **Compilazione AOT e JIT:** La compilazione Ahead-of-Time (AOT) per la produzione e Just-in-Time (JIT) durante lo sviluppo accelerano il ciclo di sviluppo. La funzione di *hot-reload* è particolarmente utile in Flutter, permettendo di visualizzare immediatamente le modifiche all'interfaccia utente.
*   **Supporto alla programmazione asincrona:** Dart gestisce in modo efficiente le operazioni asincrone, consentendo la gestione di processi in background (come chiamate di rete) senza bloccare l'interfaccia utente.
*   **Null safety:** L'introduzione della null safety impone la dichiarazione esplicita delle variabili nullable, riducendo il rischio di errori a runtime.
*   **Tipizzazione forte:** Il controllo dei tipi in fase di compilazione previene errori a runtime, migliorando l'affidabilità del codice. L'uso di `var` e `dynamic` offre flessibilità quando necessario.

#### Svantaggi:

*   **Comunità e adozione:** Rispetto ad altri linguaggi, Dart ha una comunità di sviluppatori più contenuta. La disponibilità di pacchetti e librerie per funzionalità specifiche potrebbe essere limitata.
## 2.2 Database
L'applicazione necessita di memorizzare e recuperare informazioni relative a diversi dispositivi e utenti, consentendo la comunicazione tra gli utenti stessi, nonché la raccolta, la modifica e l'eliminazione di informazioni. In particolare, un utente deve poter recuperare una lista di wallet associati al proprio account, aggiungerne di nuovi ed eliminarli. Per gestire queste informazioni, ci avvaliamo di tre database esterni per le informazioni pubbliche e di uno interno per la memorizzazione sicura delle informazioni più sensibili.

### 2.2.1 Firebase
Per l'implementazione di un database di supporto all'applicazione, abbiamo scelto **[Firebase](https://firebase.google.com/)**.

#### Firebase Authentication
Per la gestione dell'interfaccia di registrazione/accesso, utilizziamo il servizio di autenticazione integrato in Firebase, fornito gratuitamente. Firebase Authentication offre servizi di backend e librerie UI pronte all'uso per autenticare gli utenti nell'applicazione, supportando diversi metodi di autenticazione.

#### Firebase Firestore
Cloud Firestore è un database NoSQL orientato ai documenti, scelto per la sua capacità di sincronizzazione in tempo reale e la sua struttura flessibile, adatta ai dati dell'applicazione. I documenti sono archiviati in raccolte, che fungono da contenitori per organizzare i dati e facilitare le query. Nel nostro caso, utilizzeremo due raccolte: una per la gestione dei wallet, in modo che ogni utente possa visualizzare i propri, e una seconda per la gestione delle chat, suddivise anch'esse in raccolte di messaggi.

## 2.3 Scelta Front-end
### 2.3.1 Framework Flutter
**[Flutter](https://flutter.dev/)** è un framework basato su Dart, utilizzato per creare applicazioni multi-piattaforma. Il suo principale vantaggio è la possibilità di sviluppare, con un'unica base di codice, applicazioni eseguibili su diverse piattaforme. Inoltre, la compilazione nativa garantisce prestazioni elevate.

#### Vantaggi:

*   **Sviluppo cross-platform:** Permette di scrivere codice una sola volta ed eseguirlo su più piattaforme (iOS, Android, Web, Desktop).
*   **Hot-reload:** La funzionalità di hot-reload consente di visualizzare immediatamente le modifiche al codice durante lo sviluppo, accelerando il processo di sviluppo.
*   **UI personalizzabile:** Offre un ricco set di widget personalizzabili per creare interfacce utente moderne e accattivanti.
*   **Prestazioni elevate:** Grazie alla compilazione nativa, le applicazioni Flutter offrono prestazioni paragonabili a quelle delle applicazioni native.
*   **Comunità attiva:** Flutter ha una vasta comunità di sviluppatori che contribuiscono con pacchetti e supporto.

#### Svantaggi:

*   **Dimensioni dell'app:** Le applicazioni Flutter possono avere dimensioni maggiori rispetto alle applicazioni native.
*   **Aggiornamenti del sistema operativo:** Potrebbe essere necessario aggiornare l'applicazione per supportare le nuove funzionalità del sistema operativo.
*   **Curva di apprendimento:** Anche se Dart è facile da imparare, Flutter ha una sua struttura e concetti che richiedono tempo per essere compresi appieno.

# 3 Architettura
## 3.1 Introduzione all'architettura
### 3.1.1 Scopo e obiettivi
## 3.2 Scelta dell'architettura di sistema
### 3.2.2. Architettura monolitica
## 3.3 Architettura di sistema
## 3.4 Moduli
# 4 Tracciamento dei requisiti
## 4.1 Tracciamento dei requisiti funzionali
## 4.2 Tracciamento dei requisiti di vincolo
## 4.3 Tracciamento dei requisiti di qualità
## 4.4 Soddisfazione totale dei requisiti