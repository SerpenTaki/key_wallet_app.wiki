# 1 Introduzione
## 1.1 Scopo del documento

Questo documento fornisce una panoramica dettagliata del prodotto. L'obiettivo primario è identificare in modo chiaro i requisiti e gli attori coinvolti nel sistema software. Si intende fornire una descrizione accurata delle componenti del programma e una visione strutturata delle attività da svolgere.

## 1.2 Scopo del prodotto

Il prodotto consiste in un'applicazione per la generazione e gestione di wallet crittografici, incluse le relative coppie di chiavi private e pubbliche. Il sistema sarà sviluppato adottando standard crittografici robusti per assicurare integrità e riservatezza delle chiavi

## 1.3 Approccio incrementale

Questo documento è stato sviluppato con un approccio incrementale permettendo modifiche agili e tempestive in base alle necessità che emergeranno.

## 1.4 Riferimenti
### 1.4.1 Riferimenti normativi
- Piano di Lavoro

# 2 Descrizione del prodotto
## 2.1 Obiettivi del Prodotto

Il progetto si propone di sviluppare un'applicazione per la generazione e gestione di wallet crittografici, inclusivi di coppie di chiavi private e pubbliche. In prospettiva di future implementazioni per lo scambio di denaro tramite *blockchain*, e in linea con gli obiettivi dello stage, si prevede di dotare ogni wallet di una chat integrata. Quest'ultima utilizzerà algoritmi di crittografia simili a quelli impiegati nelle blockchain, al fine di garantire la sicurezza e la riservatezza delle comunicazioni.

## 2.2 Architettura del prodotto
I componenti del prodotto sono:
- **Database NoSQL**: Questo componente memorizza i dati relativi ai wallet degli utenti, alle chiavi pubbliche crittografiche e ai metadati associati. L'utilizzo di un database NoSQL offre flessibilità nello schema e scalabilità orizzontale, adatte a gestire un volume crescente di dati e utenti.
- **Interfaccia Utente (UI)**: L'interfaccia utente permette agli utenti di interagire con l'applicazione. Attraverso di essa, gli utenti possono generare nuovi wallet, visualizzare le proprie chiavi e utilizzare la chat integrata.
- **Modulo di Crittografia**: Questo modulo implementa gli algoritmi crittografici tramite la liberia di [pointycastle](https://pub.dev/packages/pointycastle) necessari per la generazione delle chiavi e la cifratura delle comunicazioni nella chat. 
- **Chat Integrata**: La chat integrata consente agli utenti di scambiare messaggi in modo sicuro e privato, sfruttando tecniche di crittografia avanzate [RSA](https://it.wikipedia.org/wiki/RSA_(crittografia)) e [OAEP](https://it.wikipedia.org/wiki/Optimal_Asymmetric_Encryption_Padding) per proteggere la riservatezza delle conversazioni.
- **Secure Storage**: Questo componente si occupa di proteggere le chiavi private degli utenti. Implementa meccanismi di archiviazione sicura per prevenire accessi non autorizzati e garantire la riservatezza delle chiavi.
- **Modulo NFC**: Questo componente implementato tramite [Flutter_nfc_kit](https://pub.dev/packages/flutter_nfc_kit) consentirà agli utenti di creare un portafolio tramite la tecnologia **NFC** (Near Field Communication).

## 2.3 Implementazione e scelta
### 2.3.1 Scelte frontend
Per lo sviluppo dell'applicazione si è deciso di utilizzare il linguaggio [Dart](https://dart.dev/) in quanto oltre ad essere veloce supporta anche il framework [Flutter](https://flutter.dev/) che offre un ambiente di sviluppo efficiente e consente di creare applicazioni multi-piattaforma (*iOS e Android nel nostro caso*) con un'unica base di codice. 
### 2.3.2 Scelta backend e database
Per la scelta del database e del servizio di (Baas) backend as-a-service abbiamo optato per la suite di servizi di **Firebase** di Google. Questa scelta è motivata dalla necessità di una soluzione che garantisca:
- **Sviluppo rapido**: Firebase offre un'infrastruttura già pronta che riduce il tempo necessario per configurare backend.
- **Scalabilità Automatica**: I servizi di Firebase sono gestiti da Google e scalano automaticamente per gestire un numero elevato di utenti e carichi di traffico variabili, soddisfacendo i requisiti non funzionali di **alta disponibilità** e **scalabilità**.
- **Integrazine nativa**: Firebase offre SDK nativi per iOS e Android. Facilitando l'integrazione e la sincronizzazione in tempo reale dei dati tra le diverse piattaforme.
### 2.3.3 Servizi Firebase selezionati
1. **Firebase Authentication**: In quanto permette di avere una **gestione sicura degli utenti** in modo conforme agli standard di sicurezza attuali, e minimizzare il codice di backend necessario
2. **Firestore**: è il nostro Database NoSQL orientato ai documenti. È stato scelto per la sua capacità di sincronizzare in tempo reale la sua struttura flessibili che si adatta ai dati dell'applicazione.

## 2.4 Funzionalità del prodotto
Il prodotto avrà il compito di offrire una piattaforma **self-custodial** per la gestione del **wallet crittografico** e lo **scambio di messaggi crittografati end-to-end** tra wallet di utenti.
### 2.4.1 Funzionalità chiave
- **Creazione wallet e generazione chiavi**: il sistema deve consentire all'utente di creare un nuovo wallet crittografico.
Contestualemente verranno generate una coppia di chiavi:
  - **Chiave pubblica**: Salvata su [Cloud Firestore](https://firebase.google.com/docs/firestore?hl=it) e utilizzata per cifrare i messaggi.
  - **Chiave privata**: Salvata in modo sicuro e che non deve essere mai divulgata.
- **Gestione sicura delle chiavi private**: Le chiavi private sono classificate come dati sensibili e devono essere salvate esclusivamente nello **spazio sicuro del dispositivo mobile** (*KeyStore su Android o Keychain su iOS*).
- **Accesso alla lista Wallet**: Ogni utente deve poter accedere e visualizzare l'elenco dei wallet da lui gestiti.
### 2.4.2 Funzionalità di comunicazione
- **Scambio di messaggi**: L'applicazione deve facilitare lo scambio di messaggi tra gli utenti che possiedono un wallet
- **Crittografia End-to-End**: Tutte le comunicazioni inviate devono essere cifrate utilizzando la chiave pubblica del destinatario. 
- **Decrittazione Locale**: il messaggio cifrato ricevuto potrà essere *decrittato* solo dal destinatario, utilizzando la propria chiave privata salvata in sicurezza sul dispositivo.
### 2.4.3 Funzionalità Qualitative
- **Interfaccia utente interattiva**: L'applicazione deve garantire un'esperienza d'uso **fluida e intuitiva**. E dovrà essere ottimizzata per il dispositivo mobile.
- **Compatibilità multi-dispositivo**: La piattaforma deve essere pienamente **disponibile e funzionale** sui dispositivi mobili con sistema operativo **Android** e **iOS** garantendo un'esperienza coerente su entrambe le piattaforme.

## 2.5 Design delle schermate e sketch
La prima fase di progettazione è stata dedicata all'esperienza utente e all'interfaccia utente **(UX, UI)**.
Per garantire un'interfaccia intuitiva per il target di riferimento è stato adottato un approccio iterativo basato sulla creazione di disegni schematici. I disegni sono stati realizzati direttamente su tablet permettendo una prototipazione rapida. Inoltre la progettazione è stata orientata prioritamente ai dispositivi mobili.

<div align="center">

![Img](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/Diagrammi/SketchApplicazione.jpeg)

*Img. Sketch iniziale dell'applicazione*
</div>

## 2.6 Utenti finali
Gli utenti finali sono definiti come individui che necessitano di una piattaforma **sicura e privata** per la gestione delle proprie risorse crittografiche e per la comunicazione.

# 3 Casi d'uso
## 3.1 Introduzione
In questa sezione vengono presentati i casi d'uso individuati durante l'attività di analisi. Gli attori vengono identificati in base alla gerarchia trovata e alle funzionalità potenziali rilevate.

### 3.1.1 Codifica dei casi d'uso
I casi d'uso sono codificati secondo la seguente notazione:
- **UC[ID-Principale][ID-Sottocaso]**: Identificativo univoco del caso d'uso, composto da un ID principale che identifica il caso principale e, se necessario, da un ID del sottocaso.
- **Titolo**: Breve descrizione del caso d'uso.
- **Attori**: Elenco degli attori coinvolti nel caso d'uso.
- **Precondizioni**: Condizioni che devono essere vere prima che il caso d'uso possa iniziare.
- **Postcondizioni**: Condizioni che devono essere vere dopo che il caso d'uso è stato completato con successo.
- **Scenario principale**: Descrizione dettagliata del flusso di eventi principale del caso d'uso.
- **Generalizzazioni**: Eventuali casi d'uso generalizzati.
- **Estensioni**: Eventuali casi d'uso estesi.
- **Inclusione**: Eventuali inclusioni.

## 3.2 Elenco dei casi d'uso
### 3.2.1 U.C.1 Registrazione
- **Attore**: Utente
- **Precondizioni**: L'utente non è registrato nel sistema
- **Postcondizioni**: L'utente è registrato correttamente nel sistema
- **Scenario principale**: L'utente apre l'applicazione sul suo dispositivo e vuole registrare un nuovo account
- **Inclusioni**: U.C.1.1, U.C.1.2
- **Estensioni**: U.C.1.3

![U.C.1](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/Diagrammi/CasiUso/UseCaseImg/UC1.png)
<div align="center">
<i>U.C.1 Registrazione</i>
</div>

### 3.2.2 U.C.1.1 Inserisci email
- **Attore**: Utente
- **Precondizioni**: L'utente non è registrato nel sistema e non ha inserito il campo email
- **Postcondizioni**: L'utente non registrato ha inserito il campo email
- **Scenario principale**: L'utente apre l'applicazione sul suo dispositivo e vuole registrare un nuovo account inserendo una nuova email per la registrazione

![U.C.1.1](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/Diagrammi/CasiUso/UseCaseImg/UC1_1.png)
<div align="center">
<i>U.C.1.1 Inserisci Email</i>
</div>

### 3.2.3 U.C.1.2 Inserisci password
- **Attore**: Utente
- **Precondizioni**: L'utente non è registrato nel sistema e non ha inserito il campo password
- **Postcondizioni**: L'utente non registrato ha inserito il campo password
- **Scenario principale**: L'utente apre l'applicazione sul suo dispositivo e vuole registrare un nuovo account inserendo una nuova password per la registrazione

![U.C.1.2](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/Diagrammi/CasiUso/UseCaseImg/UC1_2.png)
<div align="center">
<i>U.C.1.2 Inserisci Password</i>
</div>

### 3.2.4 U.C.1.3 Visualizza errore durante la registrazione
- **Attore**: Utente
- **Precondizioni**: L'utente non è registrato nel sistema
- **Postcondizioni**: L'utente non registrato rimane non registrato
- **Scenario principale**: L'utente apre l'applicazione sul suo dispositivo e vuole registrare un nuovo account inserendo una nuova email e password per la registrazione ma avviene un errore

![U.C.1.3](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/Diagrammi/CasiUso/UseCaseImg/UC1_3.png)
<div align="center">
<i>U.C.1.3 Visualizza errore durante la registrazione</i>
</div>

### 3.2.5 U.C.2 Login
- **Attore**: Utente
- **Precondizioni**: L'utente è registrato nel sistema ma non ha eseguito l'accesso
- **Postcondizioni**: L'utente registrato ha eseguito l'accesso
- **Scenario principale**: L'utente apre l'applicazione sul suo dispositivo e vuole accedere al suo profilo
- **Inclusioni**: U.C.2.1, U.C.2.2
- **Esclusioni**: U.C.2.3

![U.C.2](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/Diagrammi/CasiUso/UseCaseImg/UC2.png)
<div align="center">
<i>U.C.2 Login</i>
</div>

### 3.2.6 U.C.2.1 Inserisci email
- **Attore**: Utente
- **Precondizioni**: L'utente è registrato nel sistema vuole eseguire l'accesso ma non ha inserito l'indirizzo email
- **Postcondizioni**: L'utente registrato che non ha effettuato l'accesso ha inserito l'indirizzo email
- **Scenario principale**: L'utente apre l'applicazione sul suo dispositivo e vuole accedere al suo profilo inserendo l'indirizzo email

![U.C.2.1](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/Diagrammi/CasiUso/UseCaseImg/UC2_1.png)
<div align="center">
<i>U.C.2.1 Inserisci Email</i>
</div>

### 3.2.7 U.C.2.2 Inserisci password
- **Attore**: Utente
- **Precondizioni**: L'utente è registrato nel sistema vuole eseguire l'accesso ma non ha inserito la password
- **Postcondizioni**: L'utente registrato che non ha effettuato l'accesso ha inserito la password
- **Scenario principale**: L'utente apre l'applicazione sul suo dispositivo e vuole accedere al suo profilo inserendo la password

![U.C.2.2](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/Diagrammi/CasiUso/UseCaseImg/UC2_2.png)
<div align="center">
<i>U.C.2.2 Inserisci password</i>
</div>

### 3.2.8 U.C.2.3 Visualizza errore durante login
- **Attore**: Utente
- **Precondizioni**: L'utente è registrato nel sistema vuole eseguire l'accesso
- **Postcondizioni**: L'utente registrato che non ha effettuato l'accesso rimane disconesso dal sistema
- **Scenario principale**: L'utente apre l'applicazione sul suo dispositivo e vuole accedere al suo profilo ma non ci riesce

![U.C.2.3](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/Diagrammi/CasiUso/UseCaseImg/UC2_3.png)
<div align="center">
<i>U.C.2.3 Visualizza errore durante login</i>
</div>

### 3.2.9 U.C.3 Log out
- **Attore**: Utente
- **Precondizioni**: L'utente che ha effettuato l'accesso vuole disconettersi dal sistema
- **Postcondizioni**: L'utente che ha effettuato l'accesso viene disconesso dal sistema
- **Scenario principale**: L'utente che ha effettuato l'accesso vuole disconettersi dal sistema per cambiare account o per altri motivi

![U.C.3](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/Diagrammi/CasiUso/UseCaseImg/UC3.png)
<div align="center">
<i>U.C.3 Log out</i>
</div>

### 3.2.10 U.C.4 Refresh page
- **Attore**: Utente
- **Precondizioni**: L'utente che ha effettuato l'accesso vuole aggiornare la pagina
- **Postcondizioni**: L'utente che ha effettuato l'accesso aggiorna la pagina
- **Scenario principale**: L'utente che ha effettuato l'accesso su molteplici dispositivi contemporaneamente vuole visualizzare tutti i wallet del suo account pertanto aggiorna la pagina

![U.C.4](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/Diagrammi/CasiUso/UseCaseImg/UC4.png)
<div align="center">
<i>U.C.4 Refresh page</i>
</div>

### 3.2.11 U.C.5 Visualizza lista wallet
- **Attore**: Utente
- **Precondizioni**: L'utente che ha effettuato l'accesso vuole vedere tutti i suoi wallet
- **Postcondizioni**: L'utente che ha effettuato l'accesso vede i wallet registrati sul suo account
- **Scenario principale**: L'utente dopo che ha effettuato l'accesso visualizza tutti i wallet presenti sul suo account
- **Inclusioni**: U.C.5.1

![U.C.5](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/Diagrammi/CasiUso/UseCaseImg/UC5.png)
<div align="center">
<i>U.C.5 Visualizza lista wallet</i>
</div>

### 3.2.12 U.C.5.1 Visualizza singolo elemento lista
- **Attore**: Utente
- **Precondizioni**: L'utente che ha effettuato l'accesso vuole vedere tutti i suoi wallet
- **Postcondizioni**: L'utente che ha effettuato l'accesso vede i wallet registrati sul suo account
- **Scenario principale**: L'utente dopo che ha effettuato l'accesso visualizza tutti i wallet presenti sul suo account
- **Inclusioni**: U.C.5.2, U.C.5.3, U.C.5.4

![U.C.5.1](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/Diagrammi/CasiUso/UseCaseImg/UC5_1.png)
<div align="center">
<i>U.C.5.1 Visualizza singolo elemento lista</i>
</div>

### 3.2.13 U.C.5.2, U.C.5.3, U.5.4 Visualizza informazioni
- **Attore**: Utente
- **Precondizioni**: L'utente che ha effettuato l'accesso vuole vedere tutti i suoi wallet
- **Postcondizioni**: L'utente che ha effettuato l'accesso vede i wallet registrati sul suo account
- **Scenario principale**: L'utente dopo che ha effettuato l'accesso visualizza tutti i wallet presenti sul suo account

![U.C.5.2, U.C.5.3, U.C.5.4](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/Diagrammi/CasiUso/UseCaseImg/UC5_2_3_4.png)
<div align="center">
<i>
U.C.5.2 Visualizza informazioni documento usato per la creazione
U.C.5.3 Visualizza informazioni dispositivo usato per la creazione
U.C.5.4 Visualizza colorewallet scelto alla creazione
</i>
</div>

### 3.2.14 U.C.6 Crea nuovo wallet
- **Attore**: Utente
- **Precondizioni**: L'utente che ha effettuato l'accesso vuole creare un nuovo wallet da registrare sul suo account
- **Postcondizioni**: L'utente che ha effettuato l'accesso genera il nuovo wallet e lo registra sul suo account
- **Scenario principale**: L'utente dopo che ha effettuato l'accesso vuole creare un nuovo wallet sul suo account
- **Inclusioni**: U.C.6.1, U.C.6.2, U.C.7
- **Estensioni**: U.C.7.2

![U.C.6](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/Diagrammi/CasiUso/UseCaseImg/UC6.png)
<div align="center">
<i>U.C.6 Crea nuovo wallet</i>
</div>

### 3.2.15 U.C.6.1 Inserisci nome wallet
- **Attore**: Utente
- **Precondizioni**: L'utente che ha effettuato l'accesso vuole creare un nuovo wallet da registrare sul suo account fornendo un nome da assegnare ad esso
- **Postcondizioni**: L'utente che ha effettuato l'accesso genera il nuovo wallet e lo registra sul suo account con il nome scelto
- **Scenario principale**: L'utente dopo che ha effettuato l'accesso vuole creare un nuovo wallet sul suo account

![U.C.6.1](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/Diagrammi/CasiUso/UseCaseImg/UC6_1.png)
<div align="center">
<i>U.C.6.1 Inserisci nome wallet</i>
</div>

### 3.2.16 U.C.6.2 Seleziona colore wallet
- **Attore**: Utente
- **Precondizioni**: L'utente che ha effettuato l'accesso vuole creare un nuovo wallet da registrare sul suo account scegliendo un colore da assegnare ad esso
- **Postcondizioni**: L'utente che ha effettuato l'accesso genera il nuovo wallet e lo registra sul suo account con il colore scelto
- **Scenario principale**: L'utente dopo che ha effettuato l'accesso vuole creare un nuovo wallet sul suo account

![U.C.6.1](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/Diagrammi/CasiUso/UseCaseImg/UC6_2.png)
<div align="center">
<i>U.C.6.2 Seleziona colore wallet</i>
</div>

### 3.2.17 U.C.7 Scansiona documento
- **Attore**: Utente
- **Precondizioni**: L'utente che ha effettuato l'accesso vuole creare un nuovo wallet da registrare sul suo account associando un documento al wallet creato
- **Postcondizioni**: L'utente che ha effettuato l'accesso genera il nuovo wallet e lo registra sul suo account con il documento associato
- **Scenario principale**: L'utente dopo che ha effettuato l'accesso vuole creare un nuovo wallet sul suo account associando ad esso un documento che dovrà scansionare tramite l'applicazione
- **Estensioni**: U.C.7.1 

![U.C.6.1](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/Diagrammi/CasiUso/UseCaseImg/UC7.png)
<div align="center">
<i>U.C.7 Scansiona documento</i>
</div>

### 3.2.18 U.C.7.1 Errore durante scansione
- **Attore**: Utente
- **Precondizioni**: L'utente che ha effettuato l'accesso vuole creare un nuovo wallet da registrare sul suo account associando un documento al wallet creato
- **Postcondizioni**: L'utente che ha effettuato l'accesso non genera il wallet
- **Scenario principale**: L'utente dopo che ha effettuato l'accesso vuole creare un nuovo wallet sul suo account associando ad esso un documento che dovrà scansionare tramite l'applicazione tuttavia il documento risulta non valido o non viene letto correttamente dal lettore NFC

![U.C.7.1](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/Diagrammi/CasiUso/UseCaseImg/UC7_1.png)
<div align="center">
<i>U.C.7.1 Errore durante scansione</i>
</div>

### 3.2.19 U.C.7.2 NFC non disponibile
- **Attore**: Utente
- **Precondizioni**: L'utente che ha effettuato l'accesso vuole creare un nuovo wallet da registrare sul suo account associando un documento al wallet creato
- **Postcondizioni**: L'utente che ha effettuato l'accesso non genera il wallet
- **Scenario principale**: L'utente dopo che ha effettuato l'accesso vuole creare un nuovo wallet sul suo account associando ad esso un documento che dovrà scansionare tramite l'applicazione tuttavia sul suo dispositivo il lettore NFC non risulta disponibile

![U.C.7.2](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/40f577b0e133c16fa95acfe0cfeb0f3f09aafeb9/CasiUso/UseCaseImg/UC7_2.png)
<div align="center">
<i>U.C.7.2 NFC non disponibile</i>
</div>

### 3.2.20 U.C.8 Elimina wallet
- **Attore**: Utente
- **Precondizioni**: L'utente che si trova nella pagina del suo wallet vuole eliminarlo
- **Postcondizioni**: L'utente elimina il wallet
- **Scenario principale**: L'utente dopo essere entrato nella suo wallet personale elimina il suo wallet dopo che il sistema gli mostra un dialog di conferma dato che questa operazione comporterà la perdita delle chiavi e del wallet stesso

![U.C.8](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/Diagrammi/CasiUso/UseCaseImg/UC8.png)
<div align="center">
<i>U.C.8 Elimina wallet</i>
</div>

### 3.2.21 U.C.9 Visualizza chiavi generate
- **Attore**: Utente
- **Precondizioni**: L'utente che si trova nella pagina del suo wallet vuole guardare le chiavi che sono state genereate con la creazione del wallet
- **Postcondizioni**: L'utente visualizza le chiavi generate alla creazione del wallet
- **Scenario principale**: L'utente dopo essere entrato nella suo wallet personale visualizza le chiavi che sono state generate alla creazione del wallet stesso
- **Inclusioni**: U.C.9.1, U.C.9.2

![U.C.9](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/Diagrammi/CasiUso/UseCaseImg/UC9.png)
<div align="center">
<i>U.C.9 Visualizza chiavi generate</i>
</div>

### 3.2.22 U.C.9.1 Visualizza chiave pubblica
- **Attore**: Utente
- **Precondizioni**: L'utente che si trova nella pagina del suo wallet vuole guardare la chiave pubblica genereata con la creazione del wallet
- **Postcondizioni**: L'utente visualizza le chiave pubblica generata alla creazione del wallet
- **Scenario principale**: L'utente dopo essere entrato nella suo wallet personale visualizza le chiavi che sono state generate alla creazione del wallet stesso

![U.C.9.1](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/Diagrammi/CasiUso/UseCaseImg/UC9_1.png)
<div align="center">
<i>U.C.9.1 Visualizza chiave pubblica</i>
</div>

### 3.2.23 U.C.9.2 Visualizza chiave privata
- **Attore**: Utente
- **Precondizioni**: L'utente che si trova nella pagina del suo wallet vuole guardare la chiave privata genereata con la creazione del wallet
- **Postcondizioni**: L'utente visualizza le chiave privata generata alla creazione del wallet
- **Scenario principale**: L'utente dopo essere entrato nella suo wallet personale visualizza le chiavi che sono state generate alla creazione del wallet stesso. 
- **Commento sviluppatore**: *(Piccola nota, la chiave privata non va mostrata così facilmente tuttavia è stato fatto solo a scopo didattico)*

![U.C.9.2](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/Diagrammi/CasiUso/UseCaseImg/UC9_2.png)
<div align="center">
<i>U.C.9.2 Visualizza chiave privata</i>
</div>

### 3.2.24 U.C.10 Visualizza lista chat
- **Attore**: Utente
- **Precondizioni**: L'utente che si trova nella pagina del suo wallet vuole visualizzare altri wallet con cui avere una interazione
- **Postcondizioni**: L'utente visualizza una lista di wallet con cui poter interagire
- **Scenario principale**: L'utente dopo essere entrato nella suo wallet personale visualizza visualizza una lista di wallet con cui poter interagire
- **Inclusioni**: U.C.10.1

![U.C.10](https://github.com/SerpenTaki/key_wallet_app/blob/main/Diagrammi/CasiUso/UseCaseImg/UC10.png?raw=true)
<div align="center">
<i>U.C.10 Visualizza lista chat</i>
</div>

### 3.2.25 U.C.10.1 Visualizza nome wallet contatto
- **Attore**: Utente
- **Precondizioni**: L'utente che si trova nella pagina del suo wallet vuole visualizzare altri wallet con cui avere una interazione
- **Postcondizioni**: L'utente visualizza una lista di wallet con cui poter interagire
- **Scenario principale**: L'utente dopo essere entrato nella suo wallet personale visualizza visualizza una lista di wallet con cui poter interagire

![U.C.10.1](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/Diagrammi/CasiUso/UseCaseImg/UC10_1.png)
<div align="center">
<i>U.C.10.1 Visualizza nome wallet contatto</i>
</div>

### 3.2.26 U.C.11 Visualizza conversazione
- **Attore**: Utente
- **Precondizioni**: L'utente che seleziona un wallet con cui interagire
- **Postcondizioni**: L'utente visualizza una schermata di conversazione con un altro wallet
- **Scenario principale**: L'utente dopo aver selezionato un wallet con cui interagire avvia una conversazione con quest'ultimo

![U.C.11](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/Diagrammi/CasiUso/UseCaseImg/UC11.png)
<div align="center">
<i>U.C.11 Visualizza conversazione</i>
</div>

### 3.2.27 U.C.11.1, U.C.11.2 Visualizza messaggi inviati/ricevuti
- **Attore**: Utente
- **Precondizioni**: L'utente che seleziona un wallet con cui interagire
- **Postcondizioni**: L'utente visualizza una schermata di conversazione con un altro wallet in cui sono presenti sia i messaggi che l'utente stesso invia sia quelli che esso riceve
- **Scenario principale**: L'utente dopo aver selezionato un wallet con cui interagire avvia una conversazione con quest'ultimo

![U.C.11.1, U.C.11.2](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/Diagrammi/CasiUso/UseCaseImg/U.C.11_1_2.png)
<div align="center">
<i>U.C.11.1, U.C.11.2 Visualizza messaggi inviati/ricevuti</i>
</div>

### 3.2.28 U.C.12 Scrivi messaggio
- **Attore**: Utente
- **Precondizioni**: L'utente che seleziona un wallet con cui interagire e vuole scrivere un messaggio
- **Postcondizioni**: L'utente scrive un messaggio che può visualizzare in tempo reale
- **Scenario principale**: L'utente dopo aver selezionato un wallet con cui interagire avvia una conversazione con quest'ultimo

![U.C.12](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/Diagrammi/CasiUso/UseCaseImg/UC12.png)
<div align="center">
<i>U.C.12 Scrivi messaggio</i>
</div>

### 3.2.29 U.C.13 Invia messaggio
- **Attore**: Utente
- **Precondizioni**: L'utente che seleziona un wallet con cui interagire e vuole inviare un messaggio
- **Postcondizioni**: L'utente invia un messaggio all'altro wallet
- **Scenario principale**: L'utente dopo aver selezionato un wallet con cui interagire avvia una conversazione con quest'ultimo

![U.C.13](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/Diagrammi/CasiUso/UseCaseImg/UC13.png)
<div align="center">
<i>U.C.13 Invia messaggio</i>
</div>

### 3.2.30 U.C.14 Visualizza pagina errore
- **Attore**: Utente
- **Precondizioni**: L'utente che prova a selezionare un wallet del quale non possiede la chiave privata salvata in modo sicuro sul dispositivo
- **Postcondizioni**: L'utente viene avvisato che non possedendo la chiave privata non può accedere al wallet
- **Scenario principale**: L'utente guardando la sua lista di wallet ne seleziona uno di cui non possiede la chiave privata e viene invitato a usare il dispositivo dove la creazione del wallet è avvenuta

![U.C.14](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/Diagrammi/CasiUso/UseCaseImg/UC14.png)
<div align="center">
<i>U.C.14 Visualizza pagina errore</i>
</div>

### 3.2.31 U.C.15 Elimina chiave privata dal dispositivo
- **Attore**: Utente 
- **Precondizioni**: L'utente che si trova nella sua sezione privata del wallet
- **Postcondizioni**: L'utente elimina la chiave privata dal wallet selezionato e esce dalla sezione privata
- **Scenario principale**: L'utente desidera eliminare la chiave privata dal dispositivo, quindi viene avvertito dei rischi e dopo una seconda conferma torna alla schermata della lista wallet

![U.C.15](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/Diagrammi/CasiUso/UseCaseImg/UC15.png)
<div align="center">
<i>U.C.15 Elimina chiave privata dal dispositivo</i>
</div>

### 3.2.32 U.C.16 Ricerca Wallet
- **Attore**: Utente 
- **Precondizioni**: L'utente che si trova nella sua sezione privata del wallet e che desidera interagire con un altro wallet
- **Postcondizioni**: L'utente ricerca il wallet desiderato e ottiene ciò che desidera
- **Scenario principale**: L'utente desidera interagire con un altro wallet pertanto lo ricerca e inizia ad interagire con questo

![U.C.16](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/Diagrammi/CasiUso/UseCaseImg/UC16.png)
<div align="center">
<i>U.C.16 Ricerca Wallet</i>
</div>

### 3.2.33 U.C.16.1 e U.C.16.2 Ricerca Wallet tramite email/password
- **Attore**: Utente 
- **Precondizioni**: L'utente che si trova nella sua sezione privata del wallet e che desidera interagire con un altro wallet
- **Postcondizioni**: L'utente ricerca il wallet desiderato e ottiene ciò che desidera
- **Scenario principale**: L'utente desidera interagire con un altro wallet pertanto lo ricerca inserendo una mail oppure lo ricerca scansionando un documento tramite lettore NFC e inizia ad interagire con questo

![U.C.16.1 U.C,16.2](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/Diagrammi/CasiUso/UseCaseImg/UC16_1_2.png)
<div align="center">
<i>U.C.16.1 e U.C.16.2 Ricerca Wallet tramite email/password</i>
</div>

### 3.2.34 U.C.17 Visualizza lista wallet ricercati
- **Attore**: Utente 
- **Precondizioni**: L'utente ha effettuato la ricerca del wallet con il quale desidera interagira
- **Postcondizioni**: L'utente visualizza i wallet che stava cercando
- **Scenario principale**: L'utente che ha effettuato la ricerca visualizza una lista di wallet desiderati

![U.C.17](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/Diagrammi/CasiUso/UseCaseImg/UC17.png)
<div align="center">
<i>U.C.17 Visualizza lista wallet ricercati</i>
</div>

### 3.2.35 U.C.17.1 Visualizza singolo wallet trovato
- **Attore**: Utente 
- **Precondizioni**: L'utente ha effettuato la ricerca del wallet con il quale desidera interagira
- **Postcondizioni**: L'utente visualizza il wallet che stava cercando
- **Scenario principale**: L'utente che ha effettuato la ricerca visualizza nella lista di wallet desiderati il wallet singolo da lui cercato

![U.C.17](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/Diagrammi/CasiUso/UseCaseImg/UC17_1.png)
<div align="center">
<i>U.C.17.1 Visualizza singolo wallet trovato</i>
</div>

### 3.2.36 U.C.18 Recupera Wallet
- **Attore**: Utente 
- **Precondizioni**: L'utente possiede un wallet ma non ha la chiave privata salvata sul dispositivo
- **Postcondizioni**: L'utente recupera il wallet e lo riesce ad usare sul dispositivo
- **Scenario principale**: L'utente che possiede un wallet ma non ha la chiave privata salvata sul dispositivo riesce a recuperare il wallet e a riutilizzarlo

![U.C.18](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/Diagrammi/CasiUso/UseCaseImg/UC18.png)
<div align="center">
<i>U.C.18 Visualizza singolo wallet trovato</i>
</div>

### 3.2.37 U.C.18.1 Inserisci chiave privata
- **Attore**: Utente 
- **Precondizioni**: L'utente possiede un wallet ma non ha la chiave privata salvata sul dispositivo
- **Postcondizioni**: L'utente recupera il wallet inserendo la chiave privata e lo riesce ad usare sul dispositivo
- **Scenario principale**: L'utente che possiede un wallet ma non ha la chiave privata salvata sul dispositivo riesce a recuperare il wallet e a riutilizzarlo

![U.C.18.1](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/Diagrammi/CasiUso/UseCaseImg/UC18_1.png)
<div align="center">
<i>U.C.18 Visualizza singolo wallet trovato</i>
</div>

# 4 Requisiti 
In questa sezione vengono presentati i requisiti emersi durante l'attività di analisi e dal documento piano di lavoro.
## 4.1 Classificazione dei requisti
I requisiti sono classificati in tre categorie principali:
- **Funzionali**: riguardano l'usabilità del prodotto finale;
- **Di qualità**: includono gli strumenti e la documentazione da fornire;
- **Di vincolo** fanno riferimento alle tecnologie da utilizzare;

Ciascun requisito è indicato da:
- **Codice identificativo**: codice univoco che identifica il requisito;
- **Descrizione**: breve spiegazione del requisito;
- **Fonte**: origine del requisito;
- **Priorità**: importanza del requisito rispetto ad altri;

## 4.2 Codifica dei requisiti
I requisiti sono codificati come segue: **R[Tipo][Importanza][Numero]**:
- Dove **Tipo** può essere:
  - **F (funzionale)**
  - **Q (di qualità)**
  - **V (di vincolo)**
- **Importanza** può essere:
  - **O (obbligatorio)**
  - **D (desiderabile)**
  - **F (facoltativo)**
- **Numero** è un identificativo unico del requisito ad esempio:
  - **RFO1**: requisito funzionale obbligatorio numero 1
  - **RQD2**: requisito di qualità desiderabile numero 2
  - **RVF3**: requisito di vincolo facoltativo numero 3

## 4.3 Requisiti funzionali 
**Codice**|**Fonte**|**Descrizione**
---|---|---
**RFO1** | Piano di lavoro | Sviluppo dell'applicazione per piattaforma mobile
**RFO2** | Piano di lavoro | Implementazione di un'applicazione in grado di generare coppie di chiavi pubbliche e private
**RFO3** | Piano di lavoro | Generazione ed Eliminazione di Wallet contenenti le coppie di chiavi
**RFO4** | Piano di lavoro | Implementazione della parte di login/registrazione usando come appoggio un database *(Firebase)*.
**RFD5** | Piano di lavoro | Riuscire a criptare un messaggio inserito nell'applicazione dall'utente tramite la chiave pubblica contenuta nel wallet
**RFD6** | Piano di lavoro | Riuscire a decriptare un messaggio tramite una chiave privata personale
**RFF7** | Piano di lavoro, riunioni interne, studio comunicazione tra dispositivi NFC | Implementazione di un meccanismo di lettura dei chip RFID contenuto nei passaporti e nelle CIE
**RFO8** | Riunioni interne, analisi, studio di flutter | Implementazione di un database che gestisca le informazioni pubbliche dei wallet
**RFO9** | Riunioni interne, analisi, studio di flutter | Implementazione di un meccanismo di storage sicuro che permetta agli utenti di salvare le chiavi private in modo sicuro sul dispositivo
**RFD10** | Riunioni interne | Implementazione di una chat in tempo reale che permetta lo scambio di messaggi tra wallet di cui si condividono le chiavi pubbliche
**RFD11** | studio firebase, studio flutter | Crittografare le conversazioni in modo tale che non vengano visualizzate in caso di leak
**RFD12** | Riunioni interne | Implementazione di un meccanismo di recupero wallet
**RFD13** | Riunioni interne | Ricerca utente per le conversazioni

<div align="center">
<i>Tabella 1. Requisiti funzionali</i>
</div>

## 4.4 Requisiti qualitativi
**Codice**|**Fonte**|**Descrizione**
---|---|---
**RQO1** | Piano di lavoro | Codice prodotto in formato sorgente reso disponibile tramite repository pubblici
**RQO2** | Piano di lavoro | Documento che descriva nel dettaglio le maschere realizzate e le scelte progettuali effettuate e le funzionalità implementate per ciascuna interfaccia con relativa motivazione delle soluzioni adottate
**RQO3** | Piano di lavoro | Assicurare un'accuratezza nella generazione e crittografia delle chiavi superiore al 95%
**RQO4** | Piano di lavoro | Mantenere il tempo di risposta per la generazione del wallet al di sotto dei 2 secondi;
**RQO5** | Piano di lavoro | Raggiungere una copertura dei test automatici del 70% per le funzionalità principali

<div align="center">
<i>Tabella 2. Requisiti qualitativi</i>
</div>

## 4.5 Requisiti di vincolo
**Codice**|**Fonte**|**Descrizione**
---|---|---
**RVO1** | Piano di lavoro | L'applicazione deve poter essere eseguita su dispositivo mobile
**RVO2** | Piano di lavoro | L'applicazione deve essere scritta utilizzando il linguaggio dart e il framework Flutter
**RVO3** | Piano di lavoro | L'applicazione deve potersi appoggiare a un database come *(Firebase)*
**RVO4** | Piano di lavoro, studio di dart | L'applicazione deve poter usare la libreria di secure storage per poter salvare le chiavi private in modo sicuro sul dispositivo
**RVO5** | Riunione interna, studio di dart | L'applicazione deve poter usare la libreria di pointycastle per la generazione delle chiavi
**RVF6** | Riunione interna | L'applicazione deve poter girare su dispositivi iOS
**RVO7** | Riunione interna | L'applicazione deve poter respingere l'uso dello stesso documento per creare un wallet sullo stesso account
**RVF8** | Riunione interna, Piano di lavoro | L'applicazione deve poter respingere l'uso di tag nfc senza valenza legale come tessera palestra o bus
**RVO9** | Riunione interna | L'applicazione deve utilizzare la libreria [flutter_nfc_kit](https://pub.dev/packages/flutter_nfc_kit) per la lettura del tag nfc

<div align="center">
<i>Tabella 3. Requisiti di vincolo</i>
</div>

## 4.6 Tracciamento
### 4.6.1 Requisito - Fonte


**Requisito** | **Fonte**
---|---
**RFO1** | Piano di lavoro
**RFO2** | Piano di lavoro
**RFO3** | Piano di lavoro
**RFO4** | Piano di lavoro
**RFD5** | Piano di lavoro
**RFD6** | Piano di lavoro
**RFF7** | Piano di lavoro, riunioni interne, studio comunicazione tra dispositivi NFC
**RFO8** | Riunioni interne, analisi, studio di flutter
**RFO9** | Riunioni interne, analisi, studio di flutter
**RFD10** | Riunioni interne
**RFD11** | studio firebase, studio flutter
**RFD12** | Riunioni interne
**RFD13** | Riunioni interne
**RFD11** | studio firebase, studio flutter
**RQO1** | Piano di lavoro
**RQO2** | Piano di lavoro
**RQO3** | Piano di lavoro
**RQO4** | Piano di lavoro
**RQO5** | Piano di lavoro
**RVO1** | Piano di lavoro
**RVO2** | Piano di lavoro
**RVO3** | Piano di lavoro
**RVO4** | Piano di lavoro, studio di dart
**RVO5** | Riunione interna, studio di datt
**RVF6** | Riunione interna
**RVO7** | Riunione interna
**RVF8** | Riunione interna, Piano di lavoro
**RVO9** | Riunione interna

<div align="center">
<i>Tabella 4. Requisito - Fonte</i>
</div>

## 4.6.2 Caso d'uso - Requsito
**Caso d'uso** | **Requisito**
---|---
**U.C.1** | **RFO4, RVO3**
**U.C.1.1** | **RFO4, RVO3**
**U.C.1.2** | **RFO4, RVO3**
**U.C.1.3** | **RFO4, RVO3**
**U.C.2** | **RFO4, RVO3**
**U.C.2.1** | **RFO4, RVO3**
**U.C.2.2** | **RFO4, RVO3**
**U.C.2.3** | **RFO4, RVO3**
**U.C.3** | **RFO4, RVO3**
**U.C.4** | **RVO10**
**U.C.5** | **RFO2, RFO3, RFD5, RFD6, RFO8, RFO9, RFD10, RVO3**
**U.C.5.1** | **RFO2, RFO3, RFD5, RFD6, RFO8, RFO9, RFD10, RVO3**
**U.C.5.2** | **RFO2, RFO3, RFD5, RFD6, RFO8, RFO9, RFD10, RVO3, RFF7**
**U.C.5.3** | **RFO2, RFO3, RFD5, RFD6, RFO8, RFO9, RFD10, RVO3**
**U.C.5.4** | **RFO2, RFO3, RFD5, RFD6, RFO8, RFO9, RFD10, RVO3**
**U.C.6** | **RFO2, RFO3, RFD5, RFD6, RFO8, RFO9, RFD10, RVO3**
**U.C.6.1** | **RFO2, RFO3, RFD5, RFD6, RFO8, RFO9, RFD10, RVO3**
**U.C.6.2** | **RFO2, RFO3, RFD5, RFD6, RFO8, RFO9, RFD10, RVO3**
**U.C.7** | **RFO2, RFO3, RFD5, RFD6, RFO8, RFO9, RFD10, RVO3, RFF7, RVO7, RVF8, RVO9**
**U.C.7.1** | **RVO7, RVF8, RVO9**
**U.C.7.2** | **RVO7, RVF8, RVO9**
**U.C.8** | **RFO3, RFO8, RFO9, RVO3, RVO4**
**U.C.9** | **RFO2, RFD5, RFD6, RFO8, RFO9, RFD10, RQO3, RQO4, RVO4, RVO5**
**U.C.9.1** | **RFO2, RFD5, RFD6, RFO8, RFO9, RFD10, RQO3, RQO4, RVO4, RVO5**
**U.C.9.2** | **RFO2, RFD5, RFD6, RFO8, RFO9, RFD10, RQO3, RQO4, RVO4, RVO5**
**U.C.10** | **RFD5, RFD6, RFO8, RFD11, RVO5, RVO3**
**U.C.11** | **RFD5, RFD6, RFO8, RFD11, RVO5, RVO3**
**U.C.12** | **RFD5, RFD6, RFO8, RFD11, RVO5, RVO3**
**U.C.13** | **RFD5, RFD6, RFO8, RFD11, RVO5, RVO3**
**U.C.14** | **RFO9,RVO4**
**U.C.15** | **RFO2, RFO3, RFO9, RFD12**
**U.C.16** | **RFF7, RFO8, RFD13**
**U.C.16.1** | **RFF7, RFO8, RFD13**
**U.C.16.2** | **RFF7, RFO8, RFD13**
**U.C.17** |  **RFF7, RFO8, RFD13**
**U.C.17.1** |  **RFF7, RFO8, RFD13**
**U.C.18** | **RFO2, RFO3, RFD5, RFD6, RFF7, RFO8, RFD12**
**U.C.18.1** |  **RFO2, RFO3, RFD5, RFD6, RFF7, RFO8, RFD12**

<div align="center">
<i>Tabella 5. Caso d'uso - Requisito</i>
</div>

## 4.7 Riepilogo

**Tipologia** | **Obbligatori** | **Desiderabili** | **Facoltativi** | **Totali**
---|---|---|---|---
Funzionali | 6 | 6 | 1 | 13
Qualitativi | 5 | 0 | 0 | 5
Vincolo | 7 | 0 | 2 | 9

<div align="center">
<i>Tabella 6. Riepilogo</i>
</div>