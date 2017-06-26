## Server.java
The core listener. 
It starts a single instance of DBupdate instance and listen for connections on an IP-port (default is 1956).
When a new connection is made it is transferred to a new instance of the ServerThread which from now on handle the communication while the server is waiting for new connections. 

## DBupdate.java
DBupdate is meant to be the single instance to handle the update logic.
It is syncronized which means the update of the database will be made one update after anohter.

## ServerThread.java
ServerThread parses the message from the client. Then it disconnects from the client and sends the message as an object to the DBupdate instance and waits until it has finished.
A number of ServerThread's might be active at the same time waiting for the DBupdate to finish.
 
## CheckStatus.java
CheckStatus keeps the console up to date.
it checks for timeouts. i.e. where the agents has failed to report the status in time.
It checks for reported errors where the accepted number of errors has been exceeded.
If an OK has been received any corresponding errors in the console is removed.
It triggers a plugin for the agent is such is registered.
 