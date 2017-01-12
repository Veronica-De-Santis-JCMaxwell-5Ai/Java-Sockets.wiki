
**Server** - Device, di solito più potente degli altri, che si occupa di fornire un servizio agli elaboratori collegati. Il termine "server" può riferirsi sia ad hardware che a software.

**Client** - Indica una componente che accede ai sevizi di rete o alle risorse di un componente Server. Anche in questo caso il termine può far riferimento sia ad hardware che a software.

**Thread** - In informatica viene usato per indicare una suddivisione di un processo in due o più filoni o sotto processi, che vengono eseguiti concorrentemente da un sistema. Sebbene la specifica implementazione dei thread dipenda dal sistema operativo in generale si può dire che un thread è contenuto all'interno di un processo, e che diversi thread contenuti nello processo condividono alcune risorse. Gli stati che può assumere un <b>thread</b> sono <b><i>ready</i></b>, <b><i>running</b></i> e <b><i>blocked</b></i>.<br>
Ci sono quattro operazioni di base associate ai cambiamenti di stato di un thread:
- <b>Creazione</b>. Quando un processo viene creato, si crea automaticamente anche un thread. Successivamente un thread può creare un altro thread a cui deve fornire il puntatore delle istruzioni e gli argomenti. Il nuovo thread è messo nella coda dei <i>ready</i>.
- <b>Blocco</b>. Quando un thread deve aspettare un particolare evento entra in stato <i>blocked</i> (salvando registri utente, il program counter e lo stack pointer).
- <b>Sblocco</b>. Quando si verifica l'evento per cui il processo era stato posto in stato blocked, il thread passa allo stato ready.
- <b>Terminazione</b>. Quando un thread completa il suo compito, i suoi registri e i suoi stack vengono riallocati