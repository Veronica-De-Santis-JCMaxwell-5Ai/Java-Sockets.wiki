##LATO CLIENT

**ClientTesto** - ClientTesto.java e' il programma per connettersi ad un Server usando i socket ed inviare il testo ricevuto dalla linea di comando.
Utilizza un "Thread" per l'ascolto dei messaggi provenienti dal Server.
Verifica per prima cosa la correttezza dei parametri(ip server e numero di porta).
Dopo ciò permette all'utente di inserire il nickname (che non dev'essere uguale a uno precedentemente inserito). Prende poi l'indirizzo ip dalla riga di comando e crea il socket.
Dopo aver visualizzato le opzioni all'utente si connette al socket per ricevere i dati dal server, utilizzando un thread.
Spedisce al server la stringa digitata dall'utente e contemporaneamente la stampa a video su client. Infine chiude il socket.

**Listener** - Listener.java e' una classe "runnable" che serve ad agire quando il Client riceve testo dal Server. In questo caso il client riceve il testo e lo scrive su terminale, nel caso in cui riceva "Bye" chiude il socket e termina il client.
Si connette al socket per poter leggere i dati che arrivano al client e scrive sul terminale il testo ricevuto.
Controlla poi se il testo ricevuto dal Server contiene "Bye". Se cosi è, termina il client.

##LATO SERVER

**ServerTestoMultiThreaded** - Server che attende per richieste di connessioni da Clients e li gestisce in modo contemporaneo generando un socket "worker" per ogni connessione.
Inizialmente dichiara la lista contenente i nomi degli utenti. Poi controlla, come nel ClientTesto(gia commentato) che la stringa sia scritta in modo corretto. Se la stringa è univoca legge il numero di porta inserito e procede creando l'oggetto server di tipo server socket passandogli il numero della porta. Cicla di continuo affinché tutti i nuovi client vengano registrati nella lista ed eseguiti come thread

**socketWorker** - ha il compito di gestire la connessione del socket da parte di un Client. Elabora il testo ricevuto che in questo caso viene semplicemente mandato indietro con l'aggiunta di un'indicazione(il testo che viene dal Server).
Le prime righe del codice sono dedicate alla dichiarazione della variabile per controllare il primo stream di dati e al costruttore. All'interno della funzione inizializzata all'avvio del _Thread_ vi è la connessione con il socket per ricevere(in) e mandare(out) il testo. Un ciclo while si occupa di controllare che non ci sia una ripetizione del nickname, aiutato da un altro while annidato che scorre la lista dei nickname. Se il nickname esiste nella lista viene stampato un messaggio all'utente(client) che richiede l'inserimento di un nickname diverso, altrimenti inserisce il nuovo nicknama nella lista.
Poi, passando per un if, se il testo inserito da Client(utente) è _Nickname_ stampa tutta la lista degli stessi.
Infine si è aggiunto un metodo che ritorna il nickname per agevolare le operazioni.

**Gestione nickname** - Per la gestione dei nickname è stata scelta una _lista_ perché di facile manipolazione e senza restrizioni legate all'allocazione di spazio