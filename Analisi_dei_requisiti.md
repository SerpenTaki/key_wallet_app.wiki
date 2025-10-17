# 1 Introduzione
## 1.1 Scopo del documento

Questo documento fornisce una panoramica dettagliata del prodotto. L'obiettivo primario è identificare in modo chiaro i requisiti e gli attori coinvolti nel sistema software. Si intende fornire una descrizione accurata delle componenti del programma e una visione strutturata delle attività da svolgere.

## 1.2 Scopo del prodotto

Il prodotto consiste in un'applicazione per la generazione e gestione di wallet crittografici, incluse le relative coppie di chiavi private e pubbliche. Il sistema sarà sviluppato adottando standard crittografici robusti per assicurare integrità e riservatezza delle chiavi

## 1.3 Approccio incrementale

Questo documento è stato sviluppato con un approccio incrementale permettendo modifiche agili e tempestive in base alle necessità che emergeranno.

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

## 2.5 Utenti finali
Gli utenti finali sono definiti come individui che necessitano di una piattaforma **sicura e privata** per la gestione delle proprie risorse crittografiche e per la comunicazione.

# 3 Casi d'uso
## 3.1 Introduzione
In questa sezione vengono presentati i casi d'uso individuati durante l'attività di analisi. Gli attori vengono identificati in base alla gerarchia trovata e alle funzionalità potenziali rilevate.

### 3.1.1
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

![U.C.1](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/CasiUso/UseCaseImg/UC1.png)
<div align="center">
<i>U.C.1 Registrazione</i>
</div>

### 3.2.2 U.C.1.1 Inserisci email
- **Attore**: Utente
- **Precondizioni**: L'utente non è registrato nel sistema e non ha inserito il campo email
- **Postcondizioni**: L'utente non registrato ha inserito il campo email
- **Scenario principale**: L'utente apre l'applicazione sul suo dispositivo e vuole registrare un nuovo account inserendo una nuova email per la registrazione

![U.C.1.1](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/CasiUso/UseCaseImg/UC1_1.png)
<div align="center">
<i>U.C.1.1 Inserisci Email</i>
</div>

### 3.2.3 U.C.1.2 Inserisci password
- **Attore**: Utente
- **Precondizioni**: L'utente non è registrato nel sistema e non ha inserito il campo password
- **Postcondizioni**: L'utente non registrato ha inserito il campo password
- **Scenario principale**: L'utente apre l'applicazione sul suo dispositivo e vuole registrare un nuovo account inserendo una nuova password per la registrazione

![U.C.1.2](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/CasiUso/UseCaseImg/UC1_2.png)
<div align="center">
<i>U.C.1.2 Inserisci Password</i>
</div>

### 3.2.4 U.C.1.3 Visualizza errore durante la registrazione
- **Attore**: Utente
- **Precondizioni**: L'utente non è registrato nel sistema
- **Postcondizioni**: L'utente non registrato rimane non registrato
- **Scenario principale**: L'utente apre l'applicazione sul suo dispositivo e vuole registrare un nuovo account inserendo una nuova email e password per la registrazione ma avviene un errore

![U.C.1.3](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/CasiUso/UseCaseImg/UC1_3.png)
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

![U.C.2](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/CasiUso/UseCaseImg/UC2.png)
<div align="center">
<i>U.C.2 Login</i>
</div>

### 3.2.6 U.C.2.1 Inserisci email
- **Attore**: Utente
- **Precondizioni**: L'utente è registrato nel sistema vuole eseguire l'accesso ma non ha inserito l'indirizzo email
- **Postcondizioni**: L'utente registrato che non ha effettuato l'accesso ha inserito l'indirizzo email
- **Scenario principale**: L'utente apre l'applicazione sul suo dispositivo e vuole accedere al suo profilo inserendo l'indirizzo email

![U.C.2.1](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/CasiUso/UseCaseImg/UC2_1.png)
<div align="center">
<i>U.C.2.1 Inserisci Email</i>
</div>

### 3.2.7 U.C.2.2 Inserisci password
- **Attore**: Utente
- **Precondizioni**: L'utente è registrato nel sistema vuole eseguire l'accesso ma non ha inserito la password
- **Postcondizioni**: L'utente registrato che non ha effettuato l'accesso ha inserito la password
- **Scenario principale**: L'utente apre l'applicazione sul suo dispositivo e vuole accedere al suo profilo inserendo la password

![U.C.2.2](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/CasiUso/UseCaseImg/UC2_2.png)
<div align="center">
<i>U.C.2.2 Inserisci password</i>
</div>

### 3.2.8 U.C.2.3 Visualizza errore durante login
- **Attore**: Utente
- **Precondizioni**: L'utente è registrato nel sistema vuole eseguire l'accesso
- **Postcondizioni**: L'utente registrato che non ha effettuato l'accesso rimane disconesso dal sistema
- **Scenario principale**: L'utente apre l'applicazione sul suo dispositivo e vuole accedere al suo profilo ma non ci riesce

![U.C.2.3](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/CasiUso/UseCaseImg/UC2_3.png)
<div align="center">
<i>U.C.2.3 Visualizza errore durante login</i>
</div>

### 3.2.9 U.C.3 Log out
- **Attore**: Utente
- **Precondizioni**: L'utente che ha effettuato l'accesso vuole disconettersi dal sistema
- **Postcondizioni**: L'utente che ha effettuato l'accesso viene disconesso dal sistema
- **Scenario principale**: L'utente che ha effettuato l'accesso vuole disconettersi dal sistema per cambiare account o per altri motivi

![U.C.3](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/CasiUso/UseCaseImg/UC3.png)
<div align="center">
<i>U.C.3 Log out</i>
</div>

### 3.2.10 U.C.4 Refresh page
- **Attore**: Utente
- **Precondizioni**: L'utente che ha effettuato l'accesso vuole aggiornare la pagina
- **Postcondizioni**: L'utente che ha effettuato l'accesso aggiorna la pagina
- **Scenario principale**: L'utente che ha effettuato l'accesso su molteplici dispositivi contemporaneamente vuole visualizzare tutti i wallet del suo account pertanto aggiorna la pagina

![U.C.4](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/CasiUso/UseCaseImg/UC4.png)
<div align="center">
<i>U.C.4 Refresh page</i>
</div>

### 3.2.11 U.C.5 Visualizza lista wallet
- **Attore**: Utente
- **Precondizioni**: L'utente che ha effettuato l'accesso vuole vedere tutti i suoi wallet
- **Postcondizioni**: L'utente che ha effettuato l'accesso vede i wallet registrati sul suo account
- **Scenario principale**: L'utente dopo che ha effettuato l'accesso visualizza tutti i wallet presenti sul suo account
- **Inclusioni**: U.C.5.1

![U.C.5](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/CasiUso/UseCaseImg/UC5.png)
<div align="center">
<i>U.C.5 Visualizza lista wallet</i>
</div>

### 3.2.12 U.C.5.1 Visualizza singolo elemento lista
- **Attore**: Utente
- **Precondizioni**: L'utente che ha effettuato l'accesso vuole vedere tutti i suoi wallet
- **Postcondizioni**: L'utente che ha effettuato l'accesso vede i wallet registrati sul suo account
- **Scenario principale**: L'utente dopo che ha effettuato l'accesso visualizza tutti i wallet presenti sul suo account
- **Inclusioni**: U.C.5.2, U.C.5.3, U.C.5.4

![U.C.5.1](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/CasiUso/UseCaseImg/UC5_1.png)
<div align="center">
<i>U.C.5.1 Visualizza singolo elemento lista</i>
</div>

### 3.2.13 U.C.5.2, U.C.5.3, U.5.4 Visualizza informazioni
- **Attore**: Utente
- **Precondizioni**: L'utente che ha effettuato l'accesso vuole vedere tutti i suoi wallet
- **Postcondizioni**: L'utente che ha effettuato l'accesso vede i wallet registrati sul suo account
- **Scenario principale**: L'utente dopo che ha effettuato l'accesso visualizza tutti i wallet presenti sul suo account

![U.C.5.2, U.C.5.3, U.C.5.4](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/CasiUso/UseCaseImg/UC5_2_3_4.png)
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

![U.C.6](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/CasiUso/UseCaseImg/UC6.png)
<div align="center">
<i>U.C.6 Crea nuovo wallet</i>
</div>

### 3.2.15 U.C.6.1 Inserisci nome wallet
- **Attore**: Utente
- **Precondizioni**: L'utente che ha effettuato l'accesso vuole creare un nuovo wallet da registrare sul suo account fornendo un nome da assegnare ad esso
- **Postcondizioni**: L'utente che ha effettuato l'accesso genera il nuovo wallet e lo registra sul suo account con il nome scelto
- **Scenario principale**: L'utente dopo che ha effettuato l'accesso vuole creare un nuovo wallet sul suo account

![U.C.6.1](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/CasiUso/UseCaseImg/UC6_1.png)
<div align="center">
<i>U.C.6.1 Inserisci nome wallet</i>
</div>

### 3.2.16 U.C.6.2 Seleziona colore wallet
- **Attore**: Utente
- **Precondizioni**: L'utente che ha effettuato l'accesso vuole creare un nuovo wallet da registrare sul suo account scegliendo un colore da assegnare ad esso
- **Postcondizioni**: L'utente che ha effettuato l'accesso genera il nuovo wallet e lo registra sul suo account con il colore scelto
- **Scenario principale**: L'utente dopo che ha effettuato l'accesso vuole creare un nuovo wallet sul suo account

![U.C.6.1](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/CasiUso/UseCaseImg/UC6_2.png)
<div align="center">
<i>U.C.6.2 Seleziona colore wallet</i>
</div>

### 3.2.17 U.C.7 Scansiona documento
- **Attore**: Utente
- **Precondizioni**: L'utente che ha effettuato l'accesso vuole creare un nuovo wallet da registrare sul suo account associando un documento al wallet creato
- **Postcondizioni**: L'utente che ha effettuato l'accesso genera il nuovo wallet e lo registra sul suo account con il documento associato
- **Scenario principale**: L'utente dopo che ha effettuato l'accesso vuole creare un nuovo wallet sul suo account associando ad esso un documento che dovrà scansionare tramite l'applicazione
- **Estensioni**: U.C.7.1 

![U.C.6.1](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/CasiUso/UseCaseImg/UC7.png)
<div align="center">
<i>U.C.7 Scansiona documento</i>
</div>

### 3.2.18 U.C.7.1 Errore durante scansione
- **Attore**: Utente
- **Precondizioni**: L'utente che ha effettuato l'accesso vuole creare un nuovo wallet da registrare sul suo account associando un documento al wallet creato
- **Postcondizioni**: L'utente che ha effettuato l'accesso non genera il wallet
- **Scenario principale**: L'utente dopo che ha effettuato l'accesso vuole creare un nuovo wallet sul suo account associando ad esso un documento che dovrà scansionare tramite l'applicazione tuttavia il documento risulta non valido o non viene letto correttamente dal lettore NFC

![U.C.7.1](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/CasiUso/UseCaseImg/UC7_1.png)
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

![U.C.8](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/CasiUso/UseCaseImg/UC8.png)
<div align="center">
<i>U.C.8 Elimina wallet</i>
</div>

### 3.2.21 U.C.9 Visualizza chiavi generate
- **Attore**: Utente
- **Precondizioni**: L'utente che si trova nella pagina del suo wallet vuole guardare le chiavi che sono state genereate con la creazione del wallet
- **Postcondizioni**: L'utente visualizza le chiavi generate alla creazione del wallet
- **Scenario principale**: L'utente dopo essere entrato nella suo wallet personale visualizza le chiavi che sono state generate alla creazione del wallet stesso
- **Inclusioni**: U.C.9.1, U.C.9.2

![U.C.9](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/CasiUso/UseCaseImg/UC9.png)
<div align="center">
<i>U.C.9 Visualizza chiavi generate</i>
</div>

### 3.2.22 U.C.9.1 Visualizza chiave pubblica
- **Attore**: Utente
- **Precondizioni**: L'utente che si trova nella pagina del suo wallet vuole guardare la chiave pubblica genereata con la creazione del wallet
- **Postcondizioni**: L'utente visualizza le chiave pubblica generata alla creazione del wallet
- **Scenario principale**: L'utente dopo essere entrato nella suo wallet personale visualizza le chiavi che sono state generate alla creazione del wallet stesso

![U.C.9.1](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/CasiUso/UseCaseImg/UC9_1.png)
<div align="center">
<i>U.C.9.1 Visualizza chiave pubblica</i>
</div>

### 3.2.23 U.C.9.2 Visualizza chiave privata
- **Attore**: Utente
- **Precondizioni**: L'utente che si trova nella pagina del suo wallet vuole guardare la chiave privata genereata con la creazione del wallet
- **Postcondizioni**: L'utente visualizza le chiave privata generata alla creazione del wallet
- **Scenario principale**: L'utente dopo essere entrato nella suo wallet personale visualizza le chiavi che sono state generate alla creazione del wallet stesso. 
- **Commento sviluppatore**: *(Piccola nota, la chiave privata non va mostrata così facilmente tuttavia è stato fatto solo a scopo didattico)*

![U.C.9.2](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/CasiUso/UseCaseImg/UC9_2.png)
<div align="center">
<i>U.C.9.2 Visualizza chiave privata</i>
</div>

### 3.2.24 U.C.10 Visualizza lista chat
- **Attore**: Utente
- **Precondizioni**: L'utente che si trova nella pagina del suo wallet vuole visualizzare altri wallet con cui avere una interazione
- **Postcondizioni**: L'utente visualizza una lista di wallet con cui poter interagire
- **Scenario principale**: L'utente dopo essere entrato nella suo wallet personale visualizza visualizza una lista di wallet con cui poter interagire
- **Inclusioni**: U.C.10.1

![U.C.10](https://github.com/SerpenTaki/key_wallet_app/blob/main/CasiUso/UseCaseImg/UC10.png?raw=true)
<div align="center">
<i>U.C.10 Visualizza lista chat</i>
</div>

### 3.2.25 U.C.10.1 Visualizza nome wallet contatto
- **Attore**: Utente
- **Precondizioni**: L'utente che si trova nella pagina del suo wallet vuole visualizzare altri wallet con cui avere una interazione
- **Postcondizioni**: L'utente visualizza una lista di wallet con cui poter interagire
- **Scenario principale**: L'utente dopo essere entrato nella suo wallet personale visualizza visualizza una lista di wallet con cui poter interagire

![U.C.10.1](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/CasiUso/UseCaseImg/UC10_1.png)
<div align="center">
<i>U.C.10.1 Visualizza nome wallet contatto</i>
</div>

### 3.2.26 U.C.11 Visualizza conversazione
- **Attore**: Utente
- **Precondizioni**: L'utente che seleziona un wallet con cui interagire
- **Postcondizioni**: L'utente visualizza una schermata di conversazione con un altro wallet
- **Scenario principale**: L'utente dopo aver selezionato un wallet con cui interagire avvia una conversazione con quest'ultimo

![U.C.11](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/CasiUso/UseCaseImg/UC11.png)
<div align="center">
<i>U.C.11 Visualizza conversazione</i>
</div>

### 3.2.27 U.C.11.1, U.C.11.2 Visualizza messaggi inviati/ricevuti
- **Attore**: Utente
- **Precondizioni**: L'utente che seleziona un wallet con cui interagire
- **Postcondizioni**: L'utente visualizza una schermata di conversazione con un altro wallet in cui sono presenti sia i messaggi che l'utente stesso invia sia quelli che esso riceve
- **Scenario principale**: L'utente dopo aver selezionato un wallet con cui interagire avvia una conversazione con quest'ultimo

![U.C.11.1, U.C.11.2](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/CasiUso/UseCaseImg/UC11_1_2.png)
<div align="center">
<i>U.C.11.1, U.C.11.2 Visualizza messaggi inviati/ricevuti</i>
</div>

### 3.2.28 U.C.12 Scrivi messaggio
- **Attore**: Utente
- **Precondizioni**: L'utente che seleziona un wallet con cui interagire e vuole scrivere un messaggio
- **Postcondizioni**: L'utente scrive un messaggio che può visualizzare in tempo reale
- **Scenario principale**: L'utente dopo aver selezionato un wallet con cui interagire avvia una conversazione con quest'ultimo

![U.C.12](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/CasiUso/UseCaseImg/UC12.png)
<div align="center">
<i>U.C.12 Scrivi messaggio</i>
</div>

### 3.2.29 U.C.13 Invia messaggio
- **Attore**: Utente
- **Precondizioni**: L'utente che seleziona un wallet con cui interagire e vuole inviare un messaggio
- **Postcondizioni**: L'utente invia un messaggio all'altro wallet
- **Scenario principale**: L'utente dopo aver selezionato un wallet con cui interagire avvia una conversazione con quest'ultimo

![U.C.13](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/CasiUso/UseCaseImg/UC13.png)
<div align="center">
<i>U.C.13 Invia messaggio</i>
</div>

### 3.2.30 U.C.14 Visualizza pagina errore
- **Attore**: Utente
- **Precondizioni**: L'utente che prova a selezionare un wallet del quale non possiede la chiave privata salvata in modo sicuro sul dispositivo
- **Postcondizioni**: L'utente viene avvisato che non possedendo la chiave privata non può accedere al wallet
- **Scenario principale**: L'utente guardando la sua lista di wallet ne seleziona uno di cui non possiede la chiave privata e viene invitato a usare il dispositivo dove la creazione del wallet è avvenuta

![U.C.14](https://raw.githubusercontent.com/SerpenTaki/key_wallet_app/refs/heads/main/CasiUso/UseCaseImg/UC14.png)
<div align="center">
<i>U.C.14 Visualizza pagina errore</i>
</div>