## monIpPorts.java
monIpPorts will check if the connection of a ip port is available.
The status will be sent to the server instance by use of the class sendMsg.
monIpPorts is meant to be executed on regular intervals e.g. every 5 minutes.
The input is read from text files with the text monIpPorts in its name and the suffix .csv.  
e.g monIpPorts_SAP.csv  
A row can look like this:   
_**Google;www.google.se;80;Mickes sdf telefon**_  
The first field (Google in this instance) is the ID.  
Second field is the hostname of the server. An IP-address is also okay.  
The third field is the port number to check.  
The third field is a descriptive field.
 