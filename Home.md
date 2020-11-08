
Il programma richiede una connessione Internet stabile (ad esempio se il PC va in sospensione si disconnette) in quanto scarica a intervalli regolari le informazioni in formato GTFS Realtime dal server di Roma Servizi per la Mobilità (Società partecipata al 100% dal Comune di Roma).

A questi dati certificati, il programma associa poi altri dati: la rimessa da cui escono i mezzi ed il modello di autobus o tram, aggiunti dai blogger di [Odissea Quotidiana](https://www.odisseaquotidiana.com/) nel database del programma, sulla base delle segnalazioni di appassionati (quindi tra questi ultimi dati potrebbe esserci qualcosa da modificare o aggiornare).

Per lanciare il programma bisogna cliccare sul file AtacFeed.exe, si aprirà questa schermata:
![Immagine 2020-09-29 225003](https://user-images.githubusercontent.com/48106183/94614958-3fe99a00-02a7-11eb-8b2c-894565ce04d9.png)


### **Tab Impostazioni**
Feed Trip e Feed Vehicle sono le sorgenti dati, alla voce “Linea” c’è un menù a tendina dove si può selezionare una singola linea da monitorare o tutte.

“Includi più volte la stessa vettura se è rilevata su TripID diversi” permette di registrare il bus ogni volta che comincia una nuova corsa. Se deselezionato, il programma registra solo la prima corsa da Capolinea A→Capolinea B. Se è selezionata, registra invece tutte le corse (e lo stesso identico autobus comparirà più volte nel database)

“Escludi le vetture con TripID vuoto” una vettura ferma a capolinea potrebbe non avere ancora assegnato il TripID (ovvero il codice univoco della singola corsa da Capolinea X a →Capolinea Y). Quindi finché non ha un codice assegnato, non si sa se partirà da capolinea, e su che linea.

“Esporta come *.xlsx” permette di registrare tutti i dati in un file Excel con nome nel formato Feed*data*(*ora*).xlsx, salvato nella sottocartella OUTPUT (è possibile includere anche il grafico del monitoraggio). E' possibile aprire questo file mentre il programma è in esecuzione, in questa situazione il programma non potrà aggiornarlo in tempo reale con i nuovi dati letti e sarà usato un file temporaneo: **ricordarsi** sempre di chiudere il file excel prima di uscire dal programma.

“Ripeti ogni”: si può impostare l'intervallo di scansione, considerando comunque che RSM aggiorna ogni 30 secondi i files GTFS

In basso ci sono delle finestre che riportano dei dati, nella prima a sinistra le vetture totali rilevate (con alcuni dati di verifica – per esperti). Nel “finestrone” centrale sono riportati tutti gli autobus e tram che entrano per la prima volta nel monitoraggio, nell’ultimo finestrone a destra sono riportate le vetture che, nella “scansione” successiva, “spariscono” dal monitoraggio→potrebbero essere vetture che rientrano a Deposito, o che per qualche minuto non risultano monitorabili.

Nella colonna grigia tutta a destra sono riportati dei dati riepilogativi:

**Ultimo feed letto**: indica quanti mezzi circolano in quell’istante, ovvero in tempo reale.

**Dati aggregati**: somma in maniera incrementali tutti i mezzi rilevati dall’inizio del monitoraggio (quindi ad esempio se un bus entra in servizio e si guasta subito, rimarrà comunque in questo insieme per tutta la durata del monitoraggio).

Per avviare il monitoraggio si deve cliccare sul triangolino di “play” sulla destra

### Tab Grafico
Nel programma i 2 gestori sono monitorati separatamente. Ciascuno grafico ha 2 linee, una riporta i dati istantanei del monitoraggio, un’altra i dati aggregati, cioè la somma incrementale di tutti i mezzi via via rilevati. I picchi negativi indicano problemi di trasmissione dati, gli stessi che poi ci sono nelle app per smartphone (quando vi trovate “a sorpresa” un autobus alla fermata).
>**NOTA**: Roma TPL è il gestore privato che per volontà del Comune usa bus pressoché identici ad ATAC → https://www.diarioromano.it/atac-e-linganno-del-privato-costretti-a-fare-un-esposto/

![grafico](https://user-images.githubusercontent.com/48106183/94615504-2f85ef00-02a8-11eb-9fff-5a4864e089e2.jpg)

Per il gestore Roma TPL c’è una particolarità: vengono considerate in servizio gli autobus effettivamente in viaggio da un capolinea all’altro. Per ATAC invece sono considerati in servizio anche gli autobus fermi a capolinea. È così da sempre, e dipende da come i gestori trasmettono i dati. Di massima per Roma TPL gli autobus in servizio al cittadino sono un numero prossimo alla curva “Aggregate”, mentre per ATAC sono le vetture (bus+tram) “Istantanee”, salvo una piccola percentuale non monitorata per problemi ai GPS o problemi di caricamento sul server di monitoraggio.

### **Tab Grigila**
In questa schermata potete vedere tutte le informazioni che vengono registrate anche nel file Excel


* IdVettura: codice assegnato nel DB (non ci interessa)
* Matricola: è il numerino solitamente di 4 cifre che vedete scritto sugli autobus, davanti, dietro, sui lati, ed anche all’interno (dove c’è la cabina autista)
* LicensePlate: la targa del mezzo, dato non trasmesso da RSM
* RouteId: codice che identifica il percorso di una linea. Se cambia il percorso, cambia RouteId
* Linea: la linea assegnata al mezzo
* Gestore: ATAC o Roma TPL
* DirectionID: i possibili valori sono 0 o 1 ed indicano la direzione della corsa (andata o ritorno) ~dato non trasmesso da RSM~
* CurrentStop: numero progressivo di fermata a cui si trova il bus
* Congestion: dato non trasmesso da RSM
* OccupancyStatus: quanto è pieno l’autobus (non tutti i mezzi trasmettono questo dato)
* TripId: è un codice univoco che indica la singola corsa del mezzo, intesa come linea+data+ora
* PrimaVolta: data e ora in cui il mezzo viene rilevato per la prima volta, intesa come singola corsa, cioè come TripID. Quando lo stesso bus arriva a capolinea e cambia TripID per la corsa successiva, viene di nuovo rilevato come “prima volta”
* UltimaVolta: data e ora in cui il mezzo viene rilevato per l’ultima volta, intesa come singola corsa, cioè come TripID. Quando l’autobus arriva a capolinea e cambia TripID per la corsa successiva, la corsa viene “chiusa”
* Rimessa: è il deposito da cui è uscito il bus. ACL sta per Acilia, GRT Grottarossa, MGL Magliana, MSC Monte Sacro, PRM Porta Maggiore, PRT Portonaccio, TPG Tor Pagnotta e TPG1 per i filobus, TRA Trastevere, TRS Tor Sapienza, TRV Tor Vergata
* Euro: tipo di motorizzazione, E2, E3, etc. significa autobus DIESEL Euro2, Euro3 etc. M4, M5 etc significa autobus a Metano_Euro4 etc.
* Modello: modello di autobus o tram
* Latitude / Longitude: sono le coordinate GPS


> _Il database con tutti i dati aggiuntivi sulle rimesse di provenienza ed i modelli di bus viene aggiornato periodicamente dai blogger di **[Odissea Quotidiana](https://www.odisseaquotidiana.com/)**_.