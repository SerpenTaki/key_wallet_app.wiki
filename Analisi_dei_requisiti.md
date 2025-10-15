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