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

### 3.2.3 Architettura a microservizi
L'architettura a microservizi suddivide il sistema in componenti indipendenti, ognuno responsabile di una funzionalità specifica. Ogni microservizio comunica con gli altri attraverso API, permettendo un alto grado di indipendenza e flessibilità.
#### Vantaggi
- **Scalabilità orizzontale**: Ogni microservizio può essere scalato indipendentemente.
- **Flessibilità nello sviluppo**: Permette l'adozione di tecnologie diverse per ciascun servizio.
- **Maggiore resilienza**: Un errore in un microservizio non compromette l'intero sistema
- **Facilità di manutenzione**:  È possibile distribuire gli aggiornamenti senza dover ripubblicare l'intera applicazione
#### Svantaggi
- **Maggiore complessità gestionale**: L'orchestrazione dei microservizi richiede strumenti avanzati.
- **Comunicazione tra servizi**: Introduce latenza e potenziali colli di bottiglia
- **Deployment più complesso**: Coordinare il rilascio di più servizi è più oneroso.
- **Costi di sviluppo più elevati**: La frammentazione del sistema richiede maggiore sforzo di progettazione e testing.

### 3.2.4 Architettura esagonale
L'architettura esagonale è un pattern architetturale con l'obiettivo di rendere il software più flessibile, testabile e indipendente dalle tecnologie esterne. Si enfatizza la separazione tra logica di business e le interfacce di comunicazione con il mondo esterno.
Si basa su tre concetti chiave:
- **Isolamento della logica di business**: Il *core* dell'applicazione è indipendente dai dettagli implementativi esterni.
- **Utilizzo di porte e adattatori**: Le *porte* definiscono le interfacce per la comunicazione tra il *core* e il mondo esterno, mentre gli *adattatori* implementano queste interfacce per specifiche tecnologie.
- **Sostituibilità delle dipendenze**: È possibile cambiare database, framework web o altre dipendenze senza impattare il core.

### 3.2.5 Conclusioni
La scelta definitiva per lo sviluppo del progetto è ricaduta sull'architettura monolitica, considerando la sua natura e i suoi requisiti specifici. Questa decisione è stata motivata dai seguenti fattori chiave, che supportano l'obiettivo primario di una rapida validazione dell'idea e di un'implementazione efficiente:
- **Priorità alla rapidità di sviluppo**: l'utilizzo di una codebase unica elimina la complessità della gestione di servizi distribuiti facilitando le iterazioni. Inoltre ci consente di convalidare le funzionalità fondamentali nel minor tempo possibile.
- **Ottimizzazione della gestione e manutenzione**: un sistema monolitico offre una maggiore semplicità operativa rispetto a una architettura a microservizi. La fase di *debugging, testing* e *deployment* è più diretta e questo riduce i costi e le complessità legate alla manutenzione.
- **Scalabilità controllata e requisiti di carico utente limitato**: dato che l'applicazione è destinata a servire un numero circoscritto e limitato di utenti, le sfide di scalabilità orizzontale complesse tipiche dei sistemi ad alto traffico sono mitigati. 

L'approccio monolitico è la soluzione più pragmatica ed efficiente per l'attuale fase progettuale, bilanciando in modo ottimale la velocità di implementazione con le esigenze operative del progetto.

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
### 3.4.1 Architettura monolitica a tre strati 
L'architettura selezionata per il sistema è di tipo **monolitico** con una stratificazione logica a **tre livelli (three-tier)**. Questa scelta progettuale mira a garantire una chiara **separazione delle responsabilità (Separation of Concerns - SoC)**. 
Mostriamo qui l'organizzazione delle cartelle del progetto:

<div align="center">

![Img](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/Diagrammi/Package/struttura.png)

*Img. Organizzazione cartelle progetto*
</div>

### 3.4.2 Strato di presentazione (**presentation layer**)
È il livello più esterno della nostra architettura e interagisce direttamente con il client ed è composto principalmente da **Widget**. In particolare nella cartella *screens* troviamo i widget che rappresentano intere schermate dell'applicazione. Nella cartella *widgets* troviamo invece componenti riutilizzabili in diversi punti dell'applicazione.

#### 3.4.2.1 Schema e logica di navigazione
La figura sottoesposta illustra lo schema di navigazione dell'applicazione definendo le transizioni tra le pagine e i punti di accesso per gli utenti autenticati e quelli non autenticati. Il vettore delle frecce rappresenta il punto d'ingresso della schermata andando a definire quindi anche i diversi punti di uscita.

<div align="center">

![Img](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/Diagrammi/Sitemap.png)

*Img. Sitemap*
</div>

**Instradamento**

Per gestire la transizione tra le diverse schermate dell'applicazione, il Livello presentazione adotta il pattern **Route Generation** di Flutter. Garantendo così che la logica di instradamento sia centralizzata.
La classe `RouteGenerator` è responsabile di instradare l'utente verso la pagina corretta in base alla rotta richiesta: il metodo `generateRoute(RouteSettings settings)` viene chiamato dal framework ogni volta che si utilizza il metodo `Navigator.pushNamed` restituendo la schermata corrispondente. Questa implementazione inoltre garantisce una robusta validazione del tipo di dato per gli argomenti richiesti da rotte specifiche assicurando che il dato necessario sia presente e del tipo corretto prima della creazione della pagina.

```Dart
class RouteGenerator{
  static Route<dynamic> generateRoute(RouteSettings settings){
    final args = settings.arguments; 

    switch (settings.name){
      case '\LandingPage':
        return MaterialPageRoute(builder: (context) => LandingPage());
      case '\AuthPage':
      // ... Implementazione
      // ...
      case 'WalletPage':
        if(args is Wallet){
          return MaterialPageRoute(builder: WalletPage(wallet: args));
        }
        return _errorRoute();
      //...
      default:
        return _errorRoute();
    }
  }
}
```

 **Gestione degli errori**

Per garantire una migliore esperienza utente è stato definito un metodo `_errorRoute()` che viene invocato in due circostanze:

1. **Rotta non definita**: se il nome della rotta non corrisponde a nessuna di quelle definite nella classe.
2. **Argomenti non corrispondenti**: se gli argomenti passati insieme alla rotta non superano il controllo esplicito sul dato atteso (`if(args is String)`).

In entrambi i casi il sistema non incorre a un *crash* ma indirizza l'utente verso una schermata di errore.

La schermata di errore è stata definita come segue: 

```Dart
static Route<dynamic> _errorRoute(){
  return MaterialPageRoute(
    builder: (_) => Scaffold(
      appBar: AppBar(title: Text('Errore')),
      body: Center(
        child: Text('Pagina non trovata o errore negli argomenti.'),
      ),
    )
  );
}
```

 **Vantaggi pattern di navigazione adottato**
- **Centralizzazione**: Tutta la logica di instradamento è contenuta in un unico file, facilitando la manutenzione.
- **Pulizia del codice**: Il codice di creazione delle rotte è rimosso dal widget principale e dai singoli widget delle pagine.
- **Sicurezza**: La validazione degli argomenti previene errori a *runtime* dovuti a dati mancanti o errati.

#### 3.4.2.2 Progettazione del livello di presentazione

![Img.1](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/Diagrammi/Classi/PresentationLayer.png)
<div align="center">
<i>Img. Diagramma delle classi dello strato di presentazione</i>
</div>

La figura illustra la struttura e le relazioni tra i componenti fondamentali del Front-End. Per massimizzare la chiarezza e facilitare la lettura delle dipendenze. 
Nella parte superiore sono presenti i collegamenti alle interfacce dei servizi di cui discuteremo dopo. Mentre il resto del diagramma si concentra sulla descrizione delle schermate e dei widget utilizzate. 

Ogni pagina viene instradata da `RouteGenerator` omesso nel diagramma in quando collegato a tutte le pagine furchè `KeyNotFound`che rappresenta un oggetto di ritorno per la costruzione dello scaffold di `WalletPage` una pagina che ha diversi stati in base al caricamento e recupero della chiave privata dal dispositivo.

**Convenzione cromatica**

Per delimitare le **unità funzionali** del sistema. I widget e gli state che sono **internamente contenuti e utilizzati** da una schermata padre condividono lo stesso colore di sfondo. Di seguito si riporta una tabella che associa il colore alle schermate.

<div align="center">

**Colore** | **Schermate** 
---|---
Blu | Autenticazione
Rosso | Pagina di navigazione iniziale
Verde | Pagina di creazione del Wallet
Azzurro | Pagina di recupero del Wallet
Giallo | Pagina riservata del wallet
Rosa | Pagina di ricerca e aggiunta contatti
Arancione | Pagina dedicata alla funzionalità di messaggistica


<i>Tabella convenzione cromatica</i>
</div>


### 3.4.3 Strato di logica (**logic layer**)
In questo livello risiede la **logica di business**, ovvero l’implementazione delle regole di dominio, dei processi applicativi e della gestione dei flussi operativi tra lo **strato di presentazione** e quello di **accesso ai dati**.

Nel presente progetto, ogni servizio è progettato con una responsabilità chiara e ben definita, in conformità ai principi di **Single Responsibility** e **Separation of Concerns**.

### 3.4.3.1 Astrazione tramite Interfacce
L’utilizzo di **interfacce** consente di disaccoppiare i componenti della UI dalle implementazioni concrete dei servizi, esponendo soltanto il contratto che ciascun servizio deve rispettare.
```Dart
//i_secure_storage.dart
abstract class ISecureStorage {

  Future<void> writeSecureData(String key, String value);

  Future<String?> readSecureData(String key);

  Future<void> deleteSecureData(String key);
}

//wallet_page.dart
ISecureStorage? _secureStorage;
    // ...
_secureStorage = Provider.of<ISecureStorage>(context);
```
Questo approccio ci offre diversi vantaggi:
- **Disaccoppiamento:** l’interfaccia utente non dipende dalle implementazioni concrete della logica, permettendo di sostituirle o modificarle senza impatti sul livello di presentazione.
- **Testabilità**:è possibile utilizzare implementazioni *mock* per testare il comportamento dei componenti in modo isolato.

### 3.4.3.2 Service Locator tramite provider
L’iniezione delle dipendenze è gestita tramite il package provider, che funge da **Service Locator** per l’intero progetto. In questo modo, la UI non istanzia direttamente i servizi, ma li ottiene tramite il contesto fornito dal provider.

```Dart
//wallet_page.dart
ISecureStorage? _secureStorage;
    // ...
_secureStorage = Provider.of<ISecureStorage>(context);
```
In questo caso invece di creare un istanza nella UI del servizio possiamo direttamente richiederla al provider dichiarato nel main
```Dart
// main.dart
runApp(
    MultiProvider(
        providers: [
          Provider<ISecureStorage>(create: (_) => SecureStorage()),
          ChangeNotifierProvider<IWalletService>(create: (_) => WalletService()),
          Provider<IAuth>(create: (_) => Auth()),
          Provider<IChatService>(create: (_) => ChatService()),
          Provider<IContactService>(create: (_) => ContactService()),
          Provider<IRecoverService>(create: (_) => RecoverService()),
          Provider<INfcService>(create: (_) => NfcServices()),
        ],
        child: const  MyApp(),
    )
  );
```
Questa configurazione permette di:
- **Centralizzare** la definizione delle dipendenze;
- **Semplificare** la sostituzione dei servizi;

### 3.4.3.3 Progettazione del livello di logica;
*Inserisci diagramma*

### 3.4.4 Strato di persistenza (**data layer**)
Lo **strato di persistenza** è responsabile della gestione, memorizzazione e recupero dei dati dell'applicazione.
Per questa applicazione lo strato di persistenza è composto da due fonti di dati principali:

1. **Storage locale sicuro**
   - Usato principalmente dal servizio di `SecureStorage`;
   - Ha lo scopo di salvare i dati nel **KeyStore** di *Android* e nel **Keychain** di *iOS* garantendo che le chiavi private non lascino il dispositivo e siano protette da accessi non autorizzati.
2. **Database remoto**
   - Firebase viene usato per salvare i metadati dei wallet: il nome, il colore, la chiave pubblica, l'ID dell'utente associato. Questo permette a un utente di vedere la propria lista di wallet su più dispositivi dopo aver effettuato il login.

![Img schema concettuale degli storage per il salvataggio dei wallet](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/Diagrammi/SchemaAltoLivelloWallet.png)

<div align="center">
<i>schema concettuale degli storage per il salvataggio dei wallet</i>
</div>

### 3.4.4.1 Wallet
La classe Wallet definisce la struttura dei dati di un wallet. Ognuno di questi è composto da un proprio id, da alcuni dati inseriti dall'utente come nome e colore e da campi dati del creatore del wallet quali: email e userId. Sono stati inseriti anche dei campi dati per il documento scansionato alla creazione quali hBytes e standard.

Per aumentare il numero di informazioni in quanto in futuro si potrebbe pensare di fornire un suggerimento all'utente per andare a recuperare la chiave privata è stato creato il campo device che al momento indica il sistema operativo del dispositivo usato alla creazione. Il campo "balance" è stato inserito anche per questo per una funzione futura di scambio di denaro al momento non implementata. 

La classe Wallet possiede altri campi dati in particolare una publicKey passata come stringa che verrà salvata sul Database e che permetterà di criptare i messaggi, e una localKeyIdentifier generata tramite la libreria [Uuid](https://pub.dev/packages/uuid) che ci permetterà di salvare in maniera sicura la chiave privata sul dispositivo.

### 3.4.4.2 SecureStorage
Per gestire il salvataggio sicuro della chiave privata sul dispositivo utilizziamo la libreria di [flutter_secure_storage](https://pub.dev/packages/flutter_secure_storage) questa libreria ci offre la possibilità di interagire con il [KeyStore](https://developer.android.com/privacy-and-security/keystore?hl=it) di Android e il [KeyChain](https://developer.apple.com/documentation/security/keychain-services#//apple_ref/doc/uid/TP30000897-CH203-TP1) di iOS. 
Pertanto è stata creata una classe `SecureStorage`:
```Dart
class SecureStorage implements ISecureStorage {
  final FlutterSecureStorage storage;

  SecureStorage({FlutterSecureStorage? storage}) : storage = storage ?? const FlutterSecureStorage();

  @override
  Future<void> writeSecureData(String key, String value) async {
    await storage.write(key: key, value: value);
  }

  @override
  Future<String?> readSecureData(String key) async {
    final value = await storage.read(key: key);
    return value;
  }

  @override
  Future<void> deleteSecureData(String key) async {
    await storage.delete(key: key);
  }
}
```

Come è possibile leggere dal codice i metodi *write/delete/read* richiedono tutti il campo dati *key*. 
Questo campo dati non è altro che il nostro *localKeyIdentifier* salvato sul database Firestore che fornisce la chiave al dispositivo di rintracciare sul suo spazio sicuro la **chiave privata** e di usarla per **decriptare** i messaggi **criptati** con la nostra chiave pubblica.

L'applicazione fornisce anche un metodo per eliminare la chiave privata, questo si attiva in due casi specifici:

1. L'**eliminazione definitiva del wallet**, che elimina il wallet sia dal database firebase, che la chiave privata dal dispositivo;

2. L'**eliminazione della chiave privata** dal dispositivo in modo da passarla su un altro dispositivo;

*Al momento per questioni temporali è stato implementato un sistema che permette di copiare la stringa della chiave privata ma si potrebbero utilizzare i servizi di scrittura su un tag nfc che permeterrebe all'utente di salvare la chiave privata su un tag Nfc facile da nascondere, e tramite lettura di recuperarlo in seguito.*

### 3.4.4.3 Flusso di dati (ciclo di vita di wallet)
In questa sezione tramite l'utilizzo di **diagrammi di attività** verrà mostrato il ciclo di vita di Wallet e l'interazione tra i vari layer.

**Creazione di un nuovo wallet**

![Img. ](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/Diagrammi/attivita/newWallet.png)

<div align="center">
<i>Img. Diagramma delle attività creazione di un nuovo wallet</i>
</div>

**Eliminazione totale del wallet**

![Img.](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/Diagrammi/attivita/deleteWallet.png)

<div align="center">
<i>Img. Diagramma delle attività eliminazione totale del wallet</i>
</div>

**Eliminazione chiave privata dal wallet**

![Img.](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/Diagrammi/attivita/deletePrivateKeyWallet.png)

<div align="center">
<i>Img. Diagramma delle attività eliminazione chiave privata dal wallet</i>
</div>

**Recupero del wallet sul dispositivo**

![Img.](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/Diagrammi/attivita/recoverWallet.png)

<div align="center">
<i>Img. Diagramma delle attività recupero del wallet sul dispositivo</i>
</div>

### 3.4.4.4 Repository Pattern
Il progetto adotta un'architettura simile al **Repository pattern** dove:
- La UI non è a conoscenza di come o dove i dati vengano salvati;
- Le interazioni avvengono tramite **interfacce astratte** `IWalletService` o `ISecureStorage`;

Questa architettura offre dei vantaggi come **disaccoppiamento** e **scalabilità** ma ci permette anche di ottenere una netta separazione tra **dati sensibili** e **metadati**.

# 4 Scelta dell'algoritmo di crittografia

# 5 Modulo Nfc

# 6 Tracciamento dei requisiti
## 6.1 Tracciamento dei requisiti funzionali
## 6.2 Tracciamento dei requisiti di vincolo
## 6.3 Tracciamento dei requisiti di qualità
## 6.4 Soddisfazione totale dei requisiti

