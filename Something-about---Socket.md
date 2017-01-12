**<i>Terminologia</i>**

**Server** - Device, di solito più potente degli altri, che si occupa di fornire un servizio agli elaboratori collegati. Il termine "server" può riferirsi sia ad hardware che a software.<br>
**Client** - Indica una componente che accede ai sevizi di rete o alle risorse di un componente Server. Anche in questo caso il termine può far riferimento sia ad hardware che a software.

**Socket** - Consente di comunicare attraverso la rete utilizzando la pila <b>TCP/IP</b> ed è quindi parte integrante del protocollo. Si tratta di un identificatore relativo a una porta, cioè a un punto di accesso/uscita: un processo che vuole inviare un  messaggio lo fa uscire dalla propria "interfaccia" sapendo che un infrastruttura esterna lo trasporterà attraverso la rete fino alla "interfaccia" del processo di destinazione. L'identificazione avviene conoscendo sia l'<i>indirizzo IP</i> che il <i>numero di porta</i> associato al processo in esecuzione su un host.<br>
Di seguito sono elencate le funzioni più utilizzate per il linguaggio <b><i>Java</i></b> e per il <b><i>linguaggio C</i></b> nelle lezioni seguenti:
- <b>socket/serversocket</b>: crea un nuovo socket;
- <b>close</b>: termina l’utilizzo di un socket;
- <b>bind</b>: collega un indirizzo di rete a un socket;
- <b>listen</b>: aspetta messaggi in ingresso;
- <b>accept</b>: comincia a utilizzare una connessione in ingresso;
- <b>connect</b>: crea una connessione con un host remoto;
- <b>send</b>: trasmette dati su una connessione attiva;
- <b>recv</b>: riceve dati da una connessione attiva.

Java mette a disposizione diverse classi per l'implementazione dei socket su software

Classe **InetAddress**

Un indirizzo di rete IP v4 è costituito da 4 numeri (da 0 a 255) separati ciascuno da un punto. La classe <b><i>InetAddress</i></b> mette a disposizione diversi metodi per astrarre dal particolare tipo di indirizzo specificato (a numeri o a lettere), occupandosi essa stessa di effettuare le dovute traduzioni.
Non sono previsti costruttori e l’unico modo per creare un oggetto di classe InetAddress prevede l’utilizzo di metodi statici, e in particolare:
- <i>public static</i> <b>InetAddress getByName</b>(<i>String</i> host)<br>
restituisce un oggetto InetAddress rappresentante l’host specificato nel parametro host; l’host può essere specificato sia col nome sia con l’indirizzo numerico e se si specifica null come parametro, ci si riferisce all'indirizzo di default della macchina locale;
- <i>public static</i> <b>InetAddress getLocalHost</b>()<br>
viene restituito un InetAddress corrispondente alla macchina locale; se tale macchina non è registrata, oppure è protetta da un firewall, l’indirizzo è quello di loopback: 127.0.0.1.<br>
**Se l’indirizzo specificato non può essere risolto tramite il DNS; questi metodi possono sollevare l’eccezione <i>UnknownHostException</i>.**

Classe **ServerSocket**

La classe ServerSocket viene utilizzata per accettare connessioni da parte del <i>client</i>. Questa classe deve essere istanziata passando come parametro il numero di porta su cui il <i>server</i> sarà in ascolto. L'unico metodo realmente necessario è <b>accept()</b>: mediante tale metodo l'oggetto rimane in attesa di richiesta di connessioni da parte di un <i>client</i> sulla porta specificata nel costruttore. Quando una richiesta di connessione va a buon fine viene creato il canale di collegamento e il metodo restituisce un oggetto <b>Socket</b> connesso.

Classe **Socket**

La classe Socket permette di definire una connessione <i>client-server</i> via <b>TCP</b> su entrambi i lati, sia client che server.
La differenza tra client e server sta nella modalità di creazione di un oggetto di questo tipo:
- nel <i>server</i> l’oggetto Socket viene creato dal metodo <b>accept()</b> della classe <b>ServerSocket</b>;
- il <i>client</i> dovrà provvedere a creare un’istanza di Socket: per creare un socket con un server in esecuzione su un certo host è sufficiente creare un oggetto di classe Socket specificando nel costruttore l’indirizzo Internet dell’host e il numero di porta.
Dopo che l’oggetto Socket è stato istanziato, è possibile ottenere (tramite appositi metodi) due stream (uno di input e uno di output): tramite essi è possibile comunicare con l’host, e riceverne messaggi. 