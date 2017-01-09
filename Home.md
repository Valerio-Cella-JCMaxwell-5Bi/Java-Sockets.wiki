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

Abbiamo aggiunto la possibilità di inserire un nickname che viene richiesto ad ogni accesso all'utente, mediante l'utilizzo di un BufferedReader ed il comando ".readLine", che appunto legge la linea corrente(riga 30-35).
Questa parte di codice viene inserita prima della creazione del socket, appunto per far vedere in seguito grazie al comando " out.println(nick)" (riga 63).

#socketWorker.java

#serverTestoMultiThreaded.java
 ServerTesto MultiThreaded.java Server che attende per richieste di connessioni da Clients e li gestisce in modo contemporaneo generando un socket "worker" per ogni connessione.




