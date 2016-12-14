**LATO CLIENT**

**ClientTesto** - 
<p align="justify">ClientTesto.java e' il programma per connettersi ad un Server usando i socket ed inviare il testo ricevuto dalla linea di comando.
Utilizza un "Thread" per l'ascolto dei messaggi provenienti dal Server.
Verifica per prima cosa la correttezza dei parametri(ip server e numero di porta).
Dopo ciò permette all'utente di inserire il nickname (che non dev'essere uguale a uno precedentemente inserito). Prende poi l'indirizzo ip dalla riga di comando e crea il socket.
Dopo aver visualizzato le opzioni all'utente si connette al socket per ricevere i dati dal server, utilizzando un thread.
Spedisce al server la stringa digitata dall'utente e contemporaneamente la stampa a video su client. Infine chiude il socket.</p>

**Listener** - 
<p align="justify">Listener.java e' una classe "runnable" che serve ad agire quando il Client riceve testo dal Server. In questo caso il client riceve il testo e lo scrive su terminale, nel caso in cui riceva "Bye" chiude il socket e termina il client.
</p>