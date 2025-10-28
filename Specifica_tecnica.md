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

#### Vantaggi
Firebase è consigliato per accelerare lo sviluppo grazie alle funzionalità di backend già pronte come database e autenticazioni che consentono di concentrarsi sullo sviluppo frontend, ed è ben integrato con Flutter usato per lo sviluppo del Front-end.

#### Svantaggi
Alcune funzionalità di firebase risultano essere a pagamento, e il modello di pricing basato sull'utilizzo rende difficile prevedere i costi finali. Inoltre il sistema è **closed-source** pertanto il codice sorgente non è liberamente accessibile e limita la possibilità di apportare estensioni o modifiche profonde al sistema.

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

### 2.3.2 Plugin Flutter
**Nome** | **Versione** | **Impiego**
---|---|---
`cupertino_icons`| 1.0.0 | Plugin usato per usare le icone in stile iOS su diversi dispositivi
`firebase_core`| 4.1.1 | Un plugin Flutter per utilizzare l'API Firebase Core, che consente la connessione a più app Firebase.
`firebase_auth`| 6.1.0 | Un plugin Flutter per utilizzare il API di autenticazione Firebase.
`cloud_firestore` | 6.0.2 | Un plugin Flutter per utilizzare il API di Cloud Firestore
`uuid`| 4.5.1 | Per la generazione di Unique User ID (Importata direttamente da `firebase_auth`)
`pointycastele`| 3.9.1 | Un plugin dart per la crittografia, porting della libereia di Bouncy Castle da Java
`convert`| 3.1.2 | Plugin per la conversione tra diverse rappresentazione di dati
`provider`| 6.1.5+1 | Plugin per gestire lo State Management rendendo più facile la modifica dello stato
`flutter_secure_storage` | 10.0.0-beta.4 | Un plugin per archiviare i dati in una archivio sicuro, [keychain](https://developer.apple.com/documentation/security/keychain-services#//apple_ref/doc/uid/TP30000897-CH203-TP1) su iOS e [keystore](https://developer.android.com/privacy-and-security/keystore?hl=it) su android.
`flutter_launcher_icons` | 0.14.4 | Uno strumento da riga di comando che semplifica l'attività di aggiornamento dell'icona di avvio dell'app Flutter.
`flutter_nfc_kit`| 3.6.0 | Plugin per fornire funzionalità NFC su Android, iOS 
`ndef`| 0.3.4 | Plugin importato da `flutter_nfc_kit`che consente di codificare e decodificare i record NDEF (Near Field Communication Data Exchange Format) usato per scambiare i dati tramite NFC
`flutter_colorpicker` | 1.1.0 | Plugin usato per il dialog di scelta del colore
# 3 Architettura
## 3.1 Introduzione all'architettura
### 3.1.1 Scopo e obiettivi
La presente sezione ha lo scopo di fornire una visione d'insieme dell'architettura del sistema, evidenziandone i principi guida e le scelte progettuali che ne hanno determinato la struttura. In particolare, si intende:
- Definire il contesto in cui opera il sistema, evidenziando i requisiti funzionali e non funzionali che hanno condotto alla scelta di una specifica architettura.
- Orientare i lettori verso una comprensione chiara delle componenti principali e delle interazioni che caratterizzano il sistema.
- Porre le basi per la discussione delle scelte di design, evidenziando come queste possano rispondere alle esigenze di scalabilità, sicureza, manutenibilità e performance
- Descrivere le motivazioni alla base delle scelte tecnologiche e dei modelli architetturali adottati.
## 3.2 Scelta dell'architettura di sistema
La progettazione dell'architettura è stata guidata da una serie di fattori, tra cui la natura dell'applicazione, il volume di traffico previsto, i costi di sviluppo e manutenzione e la necessità di scalabilità.
### 3.2.1 Analisi delle architetture
L'analisi delle possibili architetture di sistema ha portato alla valutazione di diversi approcci, con particolare focus sull'architettura monolitica, che meglio si adatta alle caratteristiche e ai requisiti del progetto.

### 3.2.2 Architettura monolitica
Una architettura monolitica si basa su un'unica codebase che incorpora tutti i componenti dell'applicazione, tra cui interfaccia utente, logica di business e livello di accesso ai dati. Questo approccio tradizionalmente adottato nello sviluppo software, è indicato per applicazioni di piccola e media complessità, in cui i costi di separazione dei componenti in unità indipendenti non sono giustificati.

#### Vantaggi
- **Semplicità di sviluppo e gestione**: Un'unica codebase permette di mantenere una visione centralizzata del sistema, semplificando lo sviluppo, il testing e il debugging.
- **Deployment più semplice**: L'intero sistema viene distribuito come un'unica unità evitando problemi di coordinamento.
- **Test e debug più facili**: Essendo un'unica unità i test end-to-end sono più rapidi e il debug è più semplice.
- **Prestazioni iniziali**: Può offrire prestazioni migliori inizialmente perché le chiamate tra le funzioni non richiedono la comunicazione di rete come avviene nei microservizi.
- **Ideale per progetti semplici e piccoli**: L'applicazione richiesta al momento non aveva lo scopo di essere complessa in quanto le transazioni bancarie e controllo di documenti digitali richiedono chiamate a enti o circuiti esterni, pertanto non è stata sviluppata una logica di business complessa.

#### Svantaggi
- **Scalabilità limitata**: Non è possibile scalare singole componenti separatamente.
- **Maggiore impatto degli errori**: Un bug in una parte dell'applicazione può compromettere l'intero sistema.
- **Difficoltà nell'adozione di nuove tecnologie**: L'aggiornamento di singole parti è complesso poiché l'intero stack è integrato.

### 3.2.3 Conclusioni
La scelta finale è ricaduta sull'architettura monolitica, considerando la natura del progetto e i suoi requisiti specifici. Questa decisione è supportata dalla necessità di validare rapidamente l'idea e dalla relativa semplicità del sistema da implementare. 

## 3.3 Particolarità del linguaggio Dart
Prima di presentare i diagrammi dei vari livelli dell'architettura monolitica, è utile chiarire alcuni concetti di **programmazione orientata agli oggetti (OOP)** in **Dart**, che differiscono dal comportamento di linguaggi come Java, in particolare per quanto riguarda interfacce e classi astratte.

### 3.3.1 Il Concetto di interfaccia Implicita in Dart
In **Dart**, ogni classe definita genera implicitamente un'interfaccia che include tutti i suoi metodi e proprietà pubbliche.

Una classe può quindi utilizzare la parola chiave `implements` per aderire a questa interfaccia implicita, obbligandosi a fornire la propria implementazione (override) di tutti i membri pubblici. Questo consente l'implementazione del meccanismo di ereditarietà multipla di tipo interfaccia (una classe può implementare più interfacce implicite/esplicite).

```Dart
void main() {
  var obj = B(); //Creo un istanza di B
  obj.display1(); 
  obj.display2();
  obj.display3();
}

class A { 
  void display1() {
    print('Metodo A1');
  }
  void display2() {
    print('Metodo A2');
  }
}

class C { 
  void display3() {
    print('Metodo C1');
  }
}
 class B implements A, C{
  void display1() {
    print('Ovveride di B su A1');
  }
  void display2() { 
    print('Ovveride di B su A2');
  }
  void display3() {
    print('Ovveride di B su C');
  }
}

/*. OUTPUT:
Ovveride di B su A1
Ovveride di B su A2
Ovveride di B su C
*/
```

### 3.3.2 Interfacce e classi astratte
In Dart sia le interfacce esplicite che le classi astratte sono dichiarate utilizzando la parola chiave `abstract class`. La distinzione dei due concetti risiede nel modo in cui vengono utilizzate le classi derivate:
- **Interfaccia Esplicita** (Contratto)
   - Si utilizza la keyword `implements` per aderire al contratto
   - Una classe può implementare molteplici interfacce sia implicite che esplicite
   - Ideale per definire contratti trasversali che possono essere implementati da classi in rami diversi
- **Classe Astratta**: 
  - Si utilizza la keyword `extends` per ereditare l'implementazione e la struttura.
  - Una classe può estendere **una sola** classe per **ereditarietà singola** di Dart

```Dart
abstract class ContrattoDiConnessione { 
  void connetti();
  void disconetti();
}

class B{
    void bMethod() {}
}

abstract class BaseScreen {
  void logicaComune() {}
}

class GestoreServizio implements ContrattoDiConnessione, B {
  @override
  void connetti() { /* implementazione */ }
  @override
  void disconetti() { /* implementazione */ }
  @override
  void bMethod() {/* implementazione */}
}

class HomePage extends BaseScreen { 
  void init() {
    super.logicaComune();
  }
}
```

### 3.3.3 Scelte architetturali
Nell'applicazione applichiamo queste distinzioni in modo mirato:
- **Logica di Business**
 - Utilizziamo **interfacce esplicite** garantendo **disaccoppiamento** delle componenti che la gestiscono, che sono le parti del sistema più soggette a potenziali cambiamenti
- **Presentazione (UI)**
 - Sfruttiamo l'astrazione e la composizione del framework **Flutter** che è basato sulla gerarchia di classi `Widget` con stato e senza stato.

## 3.4 Architettura di sistema

## 3.5 Moduli

## 4 Scelta dell'algoritmo di Crittografia
## 4.2 Scopo
## 4.3 Analisi
## 4.4 Scelta

# 5 Obiettivi di qualità

# 6 Tracciamento dei requisiti
## 6.1 Tracciamento dei requisiti funzionali
## 6.2 Tracciamento dei requisiti di vincolo
## 6.3 Tracciamento dei requisiti di qualità
## 6.4 Soddisfazione totale dei requisiti

