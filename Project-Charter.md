##  Descrizione del progetto
La richiesta è stato presa in considerazione in quanto risolve il problema fondamentale dell’organizzazione dei **componenti hardware** in una complessa catena di negozi. Si dovrà creare un server accessibile da qualsiasi sede per facilitare la prenotazione da parte del cliente, il quale avrà bisogno di sapere in quale sede andare il prelevare il prodotto oppure ordinarlo a casa, pagando la consegna.

Ogni prodotto dovrà essere registrato in quale sede appartiene.

Chi potrà accede al database:
- cliente: si registrerà tramite un account per vedere in quale sede risiede il prodotto desiderato;
- commesso: dovranno avere un account con credenziali speciali, verificato al primo accesso al server.

## Risultati attesi 
Uno dei componenti principali a cui dedicare tempo è l’interfaccia front-end. Il prodotto finale dovrà essere user-friendly e facile da utilizzare anche per i meno esperti. I dati di ogni componente hardware e la sua localizzazione sarà salvata in un database con: il tipo di hardware, azienda produttrice, prezzo, descrizione, sede in cui è presente e se è disponibile.

L'interfaccia user-friendly dovrà essere differente dal tipo di utente che che si considera:

- per i dipendenti, si prevede un login che permetterà di accedere a funzionalità più avanzate, come l'aggiunta, la modifica e la rimozione di un capo
- per i clienti non sarà necessario il login, sarà necessario farlo per un eventuale acquisto con spedizione, per inserire i dati di pagamento e consegna

## Obiettivi
### Gestione componenti hardware nel magazzino
1. Aggiunta di un prodotto nel sistema
- inserimento di un nuovo componente hardware, con attributi: tipo, aziendaProduttrice, prezzo, descrizione, sedeAppartenenza, disponibilità
2. Ricerca di un prodotto nel sistema
- ricerca con singolo elemento
- ricerca con elementi multipli
3. Rimozione di un prodotto dal sistema
- rimozione dalla ricerca
### Terminale
1. Componenti Hardware
- Touchscreen
- Scanner codice a barre
- Collegamento alla rete interna tramite scheda Wireless
2. Software
- Interfaccia front-end dedicata ai clienti
### Sito
1. Login -Tramite ID & password
- Tramite username & password
- Richiesta di recupero ID/username
- Richiesta di recupero password
1. Pagina di inserimento del prodotto
2. Pagina di ricerca del prodotto
- Ricerca prodotto
- Eliminazione prodotto (per gli utenti autorizzati)
- Prenotazione prodotto
## Attori principali e ruolo
1. Project Manager - Curuliuc Sebastian
2. Cliente - Azienda BBT SaS
3. Sviluppatori - Curuliuc Sebastian, Paolo Pedone
4. Autori documenti - Curuliuc Sebastian, Paolo Pedone
5. Utenti - Clienti che prenotano e comprano capi, amministratore sistema, dipendenti che gestiscono l'inserimento e la rimozione dei capi dal sistema DB, installatori e formatori (azienda SONYSZ Society)
6. Altri - Negozi che ospiteranno i terminali
## Ambito del progetto
I vincoli che ci sono stati dati dall'azienda BBT SaS, dopo le varie riunioni sono:

1. Terminali in ogni negozio
- dovranno essere collegati alla rete interna per collegarsi nel D, saper leggere i codici a barre
2. Sicurezza nel sito con firewall di ultima generazione
3. L'interfaccia
- l'interfaccia dovrà essere userfriendly, cosi che ogni utente si trova a suo agio mentre la usa e sia semplice
4. Autenticazione
- al login, che sia cliente o dipendente, si dovrà autentificarsi con un documento valido affinché ne dimostri l'autenticità della persona che è dietro lo schermo.
### Analisi dei rischi
I rischi in cui possiamo incorrere durante lo sviluppo e la progettazione di questo progetto sono:

- Imprevisti tecnici (errori, problemi o perdita di dati)
- Si supera il budget previsto, anche quello per gli imprevisti
- Superamento del tempo previsto, o per causa di uno sbaglio dei lavoratori o per un indecisione o un cambio di progetto all'ultimo da parte del cliente
- La qualità del risultato finale potrebbe non piacere al cliente
- Compromissioni della sicurezza nei sistemi

## Analisi Risorse Umane
La nostra azienda ha solo due persone disponibili, le quali avranno per forza più ruoli da svolgere:

- Project Manager - Curuliuc Sebastian
- Tech Manager - Curuliuc Sebastian
- Lead Designer - Curuliuc Sebastian, Paolo Pedone
- Documentation Developer - Curuliuc Seabstian, Paolo Pedone
- Tester - Paolo Pedone
- Back-end Developer - Paolo Pedone
- Full-Stack Developer - Curuliuc Seabstian, Paolo Pedone

![](https://github.com/CuruliucSebastian5CiPeano/GPO-Software-Project-SONYSZ-Society-/blob/master/RACI%20SONYSZ%20SOCIETY.PNG?raw=true)
## Piano dei costi
Si dovrà tenere conto di tre variabili dei costi:

- Costi di produzione
1. Si avranno due dipendenti da pagare per la durata di 3 mesi di lavoro con 1500 EURO al mese ognuno.
2. Il costo è di 9000 EURO
- Spese hardware
1. Costo del database Database: 4000 EURO
2. Firewall di ultima generazione richiesta dal cliente stesso: 3500 EURO
3. Costo terminali: 6000 EURO
- Budget imprevisti
1. Il budget degli imprevisti è di 4000 EURO.
2. Le previsioni dei costi in totale sono di 26500 EURO.

## Work Breakdownd Structure
![](https://raw.githubusercontent.com/CuruliucSebastian5CiPeano/GPO-Software-Project-SONYSZ-Society-/master/wbs.PNG)

## Piano logico temporale
![](https://raw.githubusercontent.com/Paolinobomber99/SONYSZ-Society-Software-Project/master/Planning%20Roadmap%20(2).png)
## Milestones
- Inizio pianificazione lavoro
- Generazione tabelle DataBase
- Installazione DB e Firewall
- Stesura HLD Document
- Completate pagine LOGIN e ricerca
- Completata User Interface per dipendenti e clienti
- Dimostrazione del terminale al cliente (DEMO)
- Installazione dei terminali
- Testing Alpha completato
- Testing Beta completato
- Stesura documentazione
- Installazione sito
- Formazione dei dipendenti
- FINE - lavoro