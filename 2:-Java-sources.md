## Server.java
The core listener. 
It starts DBupdate instance and listen for connections on an IP-port (default is 1956).
When a new connection is made it is transferred to a new instance of the ServerThread which from now handle the communication while the server is waiting for new connections. 
