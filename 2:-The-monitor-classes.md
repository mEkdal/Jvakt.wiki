## monIpPorts.java
monIpPorts will check if the connection of a IP port is available.
The status will be sent to the server instance by use of the class sendMsg.
monIpPorts is meant to be executed on regular intervals e.g. every 5 minutes.
The input is read from text files with the text monIpPorts in its name and the suffix .csv.  
e.g. **monIpPorts_01.csv**  
A row can look like this:   
_**Google;www.google.se;80;Check port of big search engine**_  
The first field (Google in this instance) is the ID.  
Second field is the host-name of the server. An IP-address is also okay.  
The third field is the port number to check.  
The fourth field is a descriptive field.

## monIpAddr.java
monIpAddr will check if the connection of a IP address is available.
It will first use the native java function isReachable.  
If it fail it will make a second try using the ping command found in the OS. 
The status will be sent to the server instance by use of the class sendMsg.
monIpAddr is meant to be executed on regular intervals e.g. every 5 minutes.
The input is read from text files with the text monIpAddr in its name and the suffix .csv.  
e.g. **monIpAddr_01.csv**  
A row can look like this:   
_**Google;www.google.se;Check access to search engine IP address**_  
The first field (Google in this instance) is the ID.  
Second field is the hostname of the server. An IP-address is also okay.  
The third field is a descriptive field.

## monHttp.java
monHttp will check if the connection of a web server is available.
The status will be sent to the server instance by use of the class sendMsg.
monHttp is meant to be executed on regular intervals e.g. every 5 minutes.
The input is read from text files with the text monHttp in its name and the suffix .csv.  
e.g. **monHttp_01.csv**  
A row can look like this:   
_**Google;www.google.se;80;;Google;Check access to search engine IP address**_  
The first field (Google in this instance) is the ID.  
Second field is the host name of the server. An IP-address is also okay.  
The third field is the port number to check.  
The fourth field is the webfile. (i.e. the part of the URL after the / )  
The fifth field is a an expected response test from the web-server.  
The sixth field is a descriptive field.
  