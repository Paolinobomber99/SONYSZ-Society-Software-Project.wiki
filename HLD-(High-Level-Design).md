# Struttura Progetto

Verrà costruita un'architettura di tipo client/server.

Questa scelta rispetto alla più semplice pagina web dinamica permetterà di evitare attacchi da parte di malintenzionati presenti su Internet. La GUI verrà distribuita fra i manager di ogni filiale, a cui sarà affidata la responsabilità di distribuire fra i subordinati il software client.
![](https://github.com/Paolinobomber99/SONYSZ-Society-Software-Project/blob/master/struttura%20a%20blocchi.png?raw=true)
Abbiamo preso in considerazione la suddivisione **Two Tier**.

- Nelle macchine e nei terminali dei negozi verrà installato un thin client;
- A lato server verranno supportati i livelli di logica applicativa e di accesso ai dati.
## Front-end
Sarà diviso in due categorie: **clienti** e **dipendenti**;

Dovrà essere il più user friendly possibile, in modo che sia facile da usare da qualsiasi utente( che sia dipendente o cliente) ed essere il più leggero possibile, in termini di consumo e utilizzo dati. Si dovrà testare ogni sua funzionalità e dovrà essere supportato da ogni tipo di sistema operativo.

### Clienti
Gli scambi di informazioni con il database dovranno essere limitate alla sola pressione del tasto di prenotazione. È necessario comunque confermare l'ordine prima che l'utente proceda con la prenotazione, perciò prima della schermata di avvenuto ordine bisognerà progettare una pagina di conferma, dove l'utente può vedere l'ordine che sta effettuando (tutti i dettagli dei prodotti devono essere presenti) e possa ricontrollare le informazioni inserite.

Dovranno essere posti dei vincoli ai valori dell'email e del numero di telefono.

### Dipendenti
Questa sezione dovrà avere privilegi in più, perciò dovrà essere progettata in maniera minuziosa. Le credenziali di accesso al server dovranno essere criptate, ma si procede a parlarne nella sezione Protocolli di comunicazione. Le credenziale potranno essere recuperate attraverso un apposito link che ridirezione l'utente a una pagina dove saranno chieste delle informazioni riservate. Questa parte del front-end deve essere utilizzata solo connessi a una rete internet.

È necessario ricordare all'utente, qualora sia offline, di connettersi a una rete. Questo controllo è da fare all'avvio dell'applicazione.

## Back-end
### Middle tier
Il server dovrà essere disponibile negli orari lavorativi, e lo stesso dovrà ricevere molte richieste, quindi dovrà gestire molte richieste nello stesso momento. Lo sviluppo dovrà implementare perciò un sistema di multi-threading per compiere il lavoro simultaneamente. Allo stesso tempo, dovrà impedire alle molte richieste di generare inconsistenza dei dati, perciò dovrà implementare un sistema di lock delle risorse: la soluzione migliore sarebbe usare i monitor.

Inoltre, dovrà essere:

- Ottimizzato per un tempo di risposta veloce;
- Fare un backup dai dati ad un tot di periodo di tempo, e nell'eventuale ripristinarlo;
- Essere il più leggero possibile per per sfruttare tutte le funzionalità della macchhina;
- Sviluppato in java, per un eventuale modifica da parte di un sviluppatore.
### Database
Si preferisce un database relazionale, dato che il DBMS agevola il compito dello script, monitorando egli stesso l'integrità e la consistenza dei dati. Si presume che i dati non siano di grande dimensione.

Soltanto la creazione del database e delle tabelle saranno scritte a mano, per il resto l'inserimento, la cancellazione e la modifica dei dati sarà gestita dal server-side script.

## Protocolli
### Protocollo di comunicazione
Il **TCP** è la soluzione affidabile necessaria a questa architettura. Dato che si possono aprire più socket contemporaneamente, ed essi identificano univocamente il client con cui si parla, il server può registrare gli IP da cui provengono i pacchetti, e garantire la segretezza dei pacchetti attraverso un algoritmo simmetrico.

### Protocollo di sicurezza
Per poter permettere al client di comunicare con il server e viceversa, è necessario che si instauri una connessione sicura fra i due host. Oltre al protocollo affidabile TCP, è necessario cifrare i dati come credenziali e dati personali dei clienti. Per garantire la segretezza, verrà usata un algoritmo simmetrico (**AEs**), di cui la chiave unica verrà condivisa fra client e server tramite RSA.