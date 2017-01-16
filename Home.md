A cura di Andrea Ientile 5°BI

##Java Sockets 

Il sockets è composto da 5 file:
* ClientTesto.java dedicato alla parte Client,
* listener.java dedicato alla parte Client,
* ServerTestoMultiThreaded.java dedicato alla parte Server,
* socketWorker.java dedicato alla parte Server,
* README.md file dedicato alla spiegazione delle funzioni del Socket.

Adesso andremo ad analizzarli nello specifico:

#ClientTesto.java
ClientTesto.java e' il programma per connettersi ad un Server usando i socket ed inviare il testo ricevuto dalla linea di comando, utilizza una "Thread" per l'ascolto dei messaggi provenienti dal Server.
Abbiamo aggiunto la possibilità di inserire un nickname che viene richiesto ad ogni accesso all'utente, mediante l'utilizzo di un BufferedReader ed il comando ".readLine", che appunto legge la linea corrente(riga 30-35).
Questa parte di codice viene inserita prima della creazione del socket, appunto per far vedere in seguito grazie al comando " out.println(nick)" (riga 63).

#socketWorker.java
 socketWorker.java ha il compito di gestire la connessione al socket da parte di un Client.
 Elabora il testo ricevuto che in questo caso viene semplicemente mandato indietro con l'aggiunta 
 di una indicazione che e' il testo che viene dal Server.
 Possibilità di richiedere la lista utenti mediante il comando "ListaUtenti" riga(74).

#serverTestoMultiThreaded.java
 ServerTesto MultiThreaded.java Server che attende per richieste di connessioni da Clients e li gestisce in modo contemporaneo generando un socket "worker" per ogni connessione.
La variabile lista è stata dichiara static perchè una variabile statica e' locale ad una particolare funzione. 
E' inizializzata una sola volta, la prima volta che tale funzione viene chiamata e il suo valore resta inalterato quando si esce dalla funzione, per cui quando si richiama nuovamente la funzione tale variabile ha ancora il valore
assegnatogli precedentemente 

#listener.java
Listener.java e' una classe "runnable" che serve ad agire quando il Client riceve testo dal Server.
In questo caso il client riceve il testo e lo scrive su terminale, nel caso in cui riceva "Bye." chiude il socket e termina il client



