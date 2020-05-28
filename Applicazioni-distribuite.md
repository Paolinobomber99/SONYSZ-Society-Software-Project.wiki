Un'applicazione distribuita è costituita da due o più task eseguiti in contemporanea su due macchine separate, interconnesse fra loro.

Esistono 3 livelli applicativi:

- Livello di **presentazione**: si occupa di gestire la logica di presentazione che interagisce con l'utente **front-end**;
- Livello di **logica applicativa**: si occupa delle funzioni da mettere a disposizione all'utente, chiamata **middleware**;
- Livello di accesso **ai dati**: si occupa della gestione dell'informazione, chiamato comunemente **back-end**.

Questi livelli applicativi possono essere installati su macchine diverse, chiamate Tier, con diverse possibili configurazioni:

- Single Tiered: tutti e tre i livelli sono integrati in una singola macchina.
- Two Tiered: i tre livelli sono divisi fra una macchina utente, che ospita il front end, e la macchina server, che ospita la logica di accesso ai dati.
- Three Tiered: ogni livello ha una macchina dedicata. È possibile che l'utente non abbia nessun livello, accendendo al front-end tramite web (es. Dynamic website).

Il client si può distinguere in due categorie: **fat client**, si trova a livello utente bisogna e costruisce una logica per permettere all'utente di accedere ai dati; il **thin client**, dove l'applicazione può risparmiare sulla logica applicativa e migliorare le prestazioni anche per computer datati.