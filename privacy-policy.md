# Informativa Privacy / Privacy Policy

**Finanza Personale — bozza da completare e verificare prima dell'utilizzo come informativa definitiva**  
**Ultimo aggiornamento / Last updated:** 1 dicembre 2026

> **Nota:** questo documento descrive le funzioni e l'architettura documentate del progetto. Non costituisce consulenza legale. Prima di considerarlo definitivo occorre verificare ruoli privacy, fornitori, tempi di conservazione, basi giuridiche e informazioni mancanti.

## Italiano

### 1. Titolare e contatti
Il titolare del trattamento indicato per il progetto è **Mirco Gitto**, con recapito in **Sassuolo (MO), Italia**.  
Contatto per richieste privacy: **Mircogitto00@icloud.com**.

DPO: da verificare se la nomina sia necessaria; se non nominato, indicarlo espressamente dopo verifica.

### 2. Servizio
Finanza Personale è un'applicazione per organizzare entrate, uscite, movimenti, categorie, budget, statistiche e abbonamenti. La versione nativa può conservare dati sul dispositivo; la PWA utilizza un backend privato su Raspberry Pi, raggiungibile tramite rete Tailscale privata.

L'app non è una banca, non presta servizi di pagamento, non dispone bonifici e non fornisce consulenza finanziaria.

### 3. Dati trattati
A seconda delle funzioni utilizzate possono essere trattati:
- movimenti, importi, date, esercenti, categorie, note, budget, abbonamenti e saldo iniziale inseriti dall'utente;
- dati tecnici e di sicurezza necessari ad autenticazione, sessioni, token e log operativi;
- dati trasmessi volontariamente tramite Comandi Rapidi/Wallet, ad esempio importo, valuta, esercente, data/ora, nome della carta o pass e identificativo evento;
- se viene attivato il collegamento BPER, dati del conto e transazioni contabilizzate ottenuti tramite Enable Banking nei limiti dell'autorizzazione concessa.

L'app non richiede password bancarie, PIN o codici OTP: non inserirli né comunicarli all'app.

### 4. Finalità e basi giuridiche
I dati possono essere trattati per fornire le funzioni richieste, salvare e mostrare le informazioni, autenticare l'utente, proteggere l'accesso, gestire sessioni e token, ricevere eventi da Comandi Rapidi, importare movimenti bancari dopo autorizzazione e svolgere manutenzione, backup, ripristino, diagnosi e sicurezza.

Le basi giuridiche devono essere determinate e documentate dal titolare in relazione all'effettivo modello d'uso. Questo elenco non costituisce una determinazione legale definitiva.

### 5. Conservazione, infrastruttura e destinatari
- **App nativa:** può conservare i dati nel database locale del dispositivo.
- **PWA:** i dati sono letti e scritti tramite API su un database SQLite ospitato sul Raspberry Pi; la PWA non è progettata come archivio finanziario autonomo nel browser.
- **Accesso remoto:** il backend documentato è raggiunto tramite Tailscale Serve e limitato alla tailnet; non è previsto un endpoint pubblico per l'uso ordinario descritto.
- **Open Banking:** se attivato, Enable Banking tratta i dati necessari al servizio AIS e comunica al backend i dati autorizzati. Si applicano anche le condizioni e informative della banca e del provider.
- **Altri fornitori:** Apple/Comandi Rapidi e Tailscale possono intervenire secondo le piattaforme e configurazioni utilizzate.

Prima dell'uso definitivo occorre verificare l'elenco completo dei fornitori, i rispettivi ruoli privacy e gli eventuali trasferimenti internazionali.

### 6. Sicurezza
Le misure documentate comprendono autenticazione, gestione di sessioni e token, protezione dei segreti, accesso privato tramite Tailscale, permessi restrittivi sui file di configurazione e backup.

Per il collegamento bancario, i dati di sessione e l'identificativo del conto sono protetti a riposo con AES-256-CBC e HMAC-SHA256; la chiave è conservata separatamente dal database. La chiave privata per le richieste a Enable Banking deve restare sul server e non essere pubblicata.

**Il database SQLite non è cifrato a livello applicativo.** La sua protezione dipende anche dalla sicurezza del dispositivo/server, del filesystem, degli account amministrativi e dei backup. Non va descritto come cifrato end-to-end.

### 7. Conservazione e cancellazione
I dati sono conservati per il tempo necessario all'utilizzo e secondo le funzioni disponibili. I backup possono contenere copie fino alla rotazione o cancellazione.

Il titolare deve stabilire tempi concreti di conservazione per database, log, backup, sessioni, token revocati e dati bancari: la documentazione tecnica non definisce un periodo unico per tutte le categorie.

Scollegare il conto rimuove la connessione locale e, quando possibile, revoca la sessione presso il provider; i movimenti già importati restano nell'app finché non vengono eliminati separatamente.

### 8. Diritti
Nei casi previsti dal GDPR, l'interessato può esercitare i diritti di accesso, rettifica, cancellazione, limitazione, opposizione e portabilità e revocare il consenso quando applicabile. È possibile proporre reclamo al Garante per la protezione dei dati personali.

Contatto: **Mircogitto00@icloud.com**.  
Garante: https://www.garanteprivacy.it/

### 9. Minori
La regola sull'età minima e l'eventuale procedura per il consenso genitoriale devono essere definite dal titolare dopo verifica.

### 10. Modifiche
L'informativa può essere aggiornata per modifiche tecniche, funzionali o normative. La data di revisione è indicata in alto.

### 11. Riferimenti
Regolamento (UE) 2016/679 (GDPR), in particolare artt. 5, 6, 12–14 e 15–22.

---

## English

### 1. Data controller and contact
The project identifies **Mirco Gitto**, based in **Sassuolo (MO), Italy**, as its data controller.  
Privacy contact: **Mircogitto00@icloud.com**.

DPO status must be assessed; if no DPO is appointed, state this expressly after verification.

### 2. Service
Finanza Personale helps organise income, expenses, transactions, categories, budgets, statistics and subscriptions. The native version may store data on the device. The PWA uses a private Raspberry Pi backend reachable through a private Tailscale network.

The app is not a bank, does not provide payment services, does not initiate transfers and does not provide financial advice.

### 3. Data processed
Depending on the features used, data may include user-entered transactions, amounts, dates, merchants, categories, notes, budgets, subscriptions and opening balances; technical and security data required for authentication, sessions, tokens and operational logs; information voluntarily sent through Shortcuts/Wallet; and, if BPER Open Banking is enabled, account and booked-transaction data obtained through Enable Banking within the granted authorisation.

Never provide the app with bank passwords, PINs or one-time passcodes.

### 4. Purposes and legal bases
Data may be processed to provide requested features, store and display information, authenticate users, secure access, manage sessions and tokens, receive Shortcuts events, import bank transactions after authorisation, and maintain, back up, restore, diagnose and secure the service.

The controller must determine and document the applicable legal bases for the actual operating model. This section is not a final legal determination.

### 5. Storage and recipients
The native app may store data in its local database. The PWA reads and writes data through APIs to an SQLite database hosted on the Raspberry Pi. The documented remote access uses Tailscale Serve and is restricted to the tailnet. If Open Banking is enabled, Enable Banking processes data needed for AIS and communicates authorised data to the backend. Apple/Shortcuts and Tailscale may also process data according to the services and configurations used.

The controller must verify the complete list of providers, their privacy roles and any international transfers before treating this notice as final.

### 6. Security
Documented measures include authentication, session and token management, protection of secrets, private Tailscale access, restrictive configuration-file permissions and database backups.

For the bank connection, session data and the account identifier are protected at rest using AES-256-CBC and HMAC-SHA256, with the key stored separately from the database. The Enable Banking private signing key must remain on the server and must not be published.

**The SQLite database is not encrypted at application level.** Its protection also depends on the security of the device/server, filesystem, administrator accounts and backups. It should not be described as end-to-end encrypted.

### 7. Retention and deletion
Data is retained as long as needed for use of the app and according to available features. Backups may retain copies until rotated or deleted. The controller must define specific retention periods for databases, logs, backups, sessions, revoked tokens and bank data; the technical documentation does not specify one complete period for all categories.

Disconnecting a bank account removes the local connection and, where possible, revokes the provider session. Previously imported transactions remain until separately deleted.

### 8. Data subject rights
Where provided by the GDPR, individuals may request access, rectification, erasure, restriction, portability or object to processing, and withdraw consent where applicable. Complaints may be lodged with the Italian Data Protection Authority.

Contact: **Mircogitto00@icloud.com**.  
Authority: https://www.garanteprivacy.it/

### 9. Children
The controller must define the minimum-age rule and any parental-consent process after review.

### 10. Changes
This notice may be updated to reflect technical, functional or legal changes. The revision date appears above.

### 11. Legal reference
Regulation (EU) 2016/679 (GDPR).
