## monIpPorts
monIpPorts will check if the connection of a IP port is available.
The status will be sent to the server instance by use of the class sendMsg.
monIpPorts is meant to be executed on regular intervals, like every minute.      

java -cp c:\Jvakt Jvakt.monIpPorts -run -config C:\Jvakt       

The command line parameters are:      
**-config**   The directory of the input files. Like: "-dir c:\Jvakt"     
**-run**      To actually update the status on the server side. Without it you can test it without update the Jvakt server.        
**-host**     Check a single host. This is useful if you don't want to use the csv file. Mainly used for test purposes.        
**-port**     The port of a single host. This is useful if you don't want to use the csv file. Mainly used for test purposes.        
**-stat**     The directory of the output statistics file, like "-dir c:\Jvakt\Stats". This also triggers the statistics functionality.           
**-show**     Show a more verbose log.         

The input is read from text files with the text monIpPorts in its name and the suffix .csv.  
e.g. **monIpPorts_01.csv**  
A row can look like this:   
_**Google;www.google.se;80;Check port of big search engine**_  
**The first field** (Google in this example) is the ID.  
**The second field** is the host name of the server. An IP-address is also okay.  
**The third field** is the port number to check.   
**The fourth field** is a descriptive field.

## monIpAddr
java -cp c:\Jvakt Jvakt.monIPAddr -noloop -norun -config C:\Jvakt       

The parameters and their meaning are:
**-config**         The dir of the input files. Like: "-dir c:\Temp"       
**-run**            To actually update the status on the server side.       
**-loop**           To ping every second. The program continues to run untill forced to stop.           
**-host**           Check a single host.     
**-show**           Show a verboose log.     
**-tracert**        To make a traceroute when a check fails.      
**-stat**           The dir of the statistics files.       
**-sleep**          In seconds. Used with loop to sleep between checks. The default is one second.        
 
monIpAddr will check if the connection of a IP address is available.
It will first use the native java function isReachable (echo).  
If it fails it will make a second try using the ping command found in the OS. 
The status will be sent to the server instance by use of the class sendMsg.
monIpAddr is meant to be executed on regular intervals, like every minute.
The input is read from text files with the text monIpAddr in its name and the suffix .csv.  
e.g. **monIpAddr_01.csv**  
A row can look like this:   
_**Google;www.google.se;Check access to search engine IP address**_      
_**Google;www.google.se;Check access to search engine IP address;10.12.13.14**_     
**The first field** (Google in this example) is the ID.  
**The second field** is the host name of the server. An IP-address is also okay.  
**The third field** is a descriptive field.      
**The fourth field** is an IP-address and it's optional. If the connection to the host fails, the connection to this alternate IP-address is tried. 
This address is mainly intended for a gateway address to a remote location.
If the connection to it succeeds, the monitor will report a fail, if it not succeeds it will report a success.
This means that a host in a remote location will be reported as OK if the second address fails. The remote host is probable up and running even though the remote connection is down.      
A separate test to the gateway address is recommended to get the warning of a lost connection.

## monHttp
java -cp c:\Jvakt Jvakt.monHttp -run -config C:\Jvakt       

The parameters and their meaning are:
**-config**         The dir of the input files. Like: "-dir c:\Temp"       
**-run**            To actually update the status on the server side.        
**-host**           Check a single host.      
**-port**           Default is 80.     
**-web**            Like "-web /index.html"     
**-webcontent**     String in the response to check for.     
**-stat**           The dir of the statistics files.     
**-show**           Show the response from the server.       

monHttp will check if the connection of a web server is available.
The status will be sent to the server instance by use of the class sendMsg.
monHttp is meant to be executed on regular intervals e.g. every minute.
The input is read from text files with the text monHttp in its name and the suffix .csv.  
e.g. **monHttp_01.csv**  
A row can look like this:   
_**Google;www.google.se;80;;Google;Check access to search engine IP address**_  
**The first field** (Google in this example) is the ID.  
**The second field** is the host name of the server. An IP-address is also okay.  
**The third field** is the port number to check.  
**The fourth field** is the webfile. (i.e. the part of the URL after the / )  
**The fifth field** is a an expected response string from the web-server.  
**The sixth field** is a descriptive field which will be sent to the body field in the Jvakt server.    
  

## monHttps
java -cp c:\Jvakt Jvakt.monHttps -run -config C:\Jvakt       

The parameters and their meaning are:
**-config**         The dir of the input files. Like: "-dir c:\Temp"       
**-run**            To actually update the status on the server side.        
**-host**           Check a single host.      
**-port**           Default is 443.     
**-web**            Like "-web /index.html"     
**-webcontent**     String in the response to check for. (optional and RC 401 is accepted).     
**-stat**           The dir of the statistics files.     
**-show**           Show the response from the server.       

monHttps will check if the connection of a web server is available.     
It will also check if the **certificate** of the server will expire within 10 days or according to the CertAgeDays variable in the Jvakt properties file.    
The status will be sent to the server instance by use of the class sendMsg.
monHttps is meant to be executed on regular intervals e.g. every 5 minutes.
The input is read from text files with the text monHttps in its name and the suffix .csv.  
e.g. **monHttps_01.csv**  
A row can look like this:   
_**Google;www.google.se;443;;Google;Check access to search engine IP address**_  
**The first field** (Google in this example) is the ID.  
**The second field** is the host name of the server. An IP-address is also okay.  
**The third field** is the port number to check.  
**The fourth field** is the webfile. (i.e. the part of the URL after the / )  
**The fifth field** is an expected response string from the web-server. You might want to leave this field empty if you don't want this test, because some servers will not sent a file unless you are authorized.       You can use any text string to trigger the test anyway (e.g the string 401). This will probably cause a 401 return code (Unauthorized) from the server. The 401 code is accepted by Jvakt though. It indicates that the server is not allowing any non authorized access (which is good!).       
**The sixth field** is a descriptive field which will be sent to the body field in the Jvakt server.
  

## monDB_Oracle
monDB_Oracle will check if an Oracle database is available.
monDB_Oracle is meant to be executed on regular intervals e.g. every 5 minutes.
The input parameters is read from the arguments line:       
       
**java -cp c:\JavaSrc;c:\JavaSrc\ojdbc6.jar Jvakt.MonDB_Oracle -run -host host.domain.com -port 1521 -sid xx -user ORAUSER -pw orapw -table PRD.LEVELS -where "level = 0"**     
     
**-config** The dir of the input files. Like: -dir c:\Temp\    
**-run**    To actually update the status in Jvakt.    
**-host**   The host name or IP address of the Oracle server      
**-port**   The port number of the Oracle server. The default is 1521.     
**-sid**    The sid of the Oracle database.     
**-user**   The username in the Oracle database.      
**-pw**     The password.     
**-table**  The table to query.      
**-where**  The where statement of the query.      
**-show**   Show the response from the server.      
**-list**   List the result from the query.     
  
## monDB_SQL
monDB_SQL will check if an Microsoft SQL server database is available.
monDB_SQL is meant to be executed on regular intervals e.g. every 5 minutes.
The input parameters is sent from the arguments line:       
      
**java -Djava.library.path=C:\JavaSrc -cp c:\JavaSrc;c:\JavaSrc\mssql-jdbc.jar Jvakt.MonDB_SQL -run -noshow -nolist -host host.domain.com -inst  default -coll PCW -table pcw.TBTCO -where " [JOBNAME] like 'EU_R%' and  STATUS = 'A' "**     

The **java -Djava.library.path=C:\JavaSrc** is when to use single logon to the SQL database. When you use this feature you don't need to enter -user and -pw.
The **sqljdbc_auth.dll** file must reside in the C:\JavaSrc in the example above. You must use the 32 or 64 bit version depending on which version of java you use. 
When you download a suitable mssql-jdbc.jar from Microsoft you will get an archive file where you will find both the jar file and the dll files inside.
You might have to use _elevated mode_ in Windows to make it work.
      
**-config** The dir of the input files. Like: -dir c:\Temp\    
**-run**    To actually update the status in Jvakt.    
**-host**   The host name or IP address of the Oracle server      
**-port**   The port number of the SQL server. The default is 1433.     
**-inst**   The instance of the SQL database.     
**-coll**   The collection of the SQL database.     
**-user**   The username in the Oracle database.      
**-pw**     The password.     
**-table**  The table to query.      
**-where**  The where statement of the query.      
**-show**   Show the response from the server.      
**-list**   List the result from the query.     

## monPingdom
monPingdom will use your Pingdom account to fetch status of all resources and report to the Jvakt server.  
The Pingdom 3.1 API is used to check the resources.    

A status of **up**, **paused** or **unknown** is considered OK, any other generates an error.     

**-config** The dir of the input files. Like: -dir c:\Temp\    
**-run**    To actually update the status in Jvakt.    
**-host**   The host name or IP address of the Pingdom server. (api.pingdom.com ).  
**-web**    The part of the URL after the host name. (/api/3.1/checks).  
**-port**   The port number of the pingdom server. The default is 443.     
**-show**   Show the response from the server. i.e more verbose.   
**-auth**   The authentication string (API-token) identifying you at Pingdom. (https://my.pingdom.com/app/api-tokens)   
  
## monSolarEdge
monSolarEdge will monitor use the SolarEdge cloud checking thet your solar panel installation has connected as supposed and your panels is delivering power.  
Read [https://www.solaredge.com/sites/default/files//se_monitoring_api.pdf](https://www.solaredge.com/sites/default/files//se_monitoring_api.pdf) to find out how the rest API works.    

**-config** The dir of the input files. Like: -dir c:\Temp\    
**-run**    To actually update the status in Jvakt.    
**-host**   The host name or IP address of the SolarEdge server. (monitoringapi.solaredge.com).  
**-port**   The port number of the pingdom server. The default is 443.     
**-show**   Show the response from the server. i.e more verbose.   
**-site**   The SolarEdge site id identifying your solar panel site.   
**-auth**   The SolarEdge API key identifying your user id.   
**-from**   From which hour the power is checked. default is 09.   
**-to**     To which hour the power is checked.   default is 14.   

java -cp C:\Jvakt\Jvakt.jar Jvakt.monSolarEdge -run -show -host monitoringapi.solaredge.com -site 212121211 -auth QWQWQWQWQWQWQWQW      
  
## MonAS400msgq   
MonAS400msgq will monitor an AS400 message queue and report to the Jvakt server.  
The jt400.jar is used to access As400 and the message queue.      
**java c:\JavaSrc;\JavaSrc\jt400.jar Jvakt.monIPAddr Jvakt.MonAS400msgq -ah ashost -us asuser -pw aspw -jh jvhost -q /qsys.lib/qsysmsg.msgq -config /Jvakt/**    

**-config**  The dir of the input files. Like: -dir c:\Temp\    
**-ah**      The host-name of the AS400 server.    
**-us**      The as400 user name.  
**-pw**      The as400 password.  
**-jh**      The host-name of the Jvakt server.     
**-jp**      The port of the Jvakt server. ( default 1956).   
**-dormant** Overrides the filter and sets all priorities below 30 to 51. Used to avoid SMS and mail when the filter is incomplete. When in dormant         mode autoanswer is disabled.      

It can be included in an AS400 CL program like this:    

**QSH CMD('JAVA -cp /JavaSrc:/JavaSrc/jt400.jar Jvakt.MonAS400msgq +**     
**-ah ashost -us asuser -pw aspw -jh jvhost +**         
**-q /qsys.lib/qsysmsg.msgq +**    
**-config /JavaSrc/ > /JavaSrc/monQsysmsg.log')**    

The CL program can be submitted in the AS400 to run in the background:       
**_SBMJOB CMD(CALL PGM(JVAKT/MONMSGQMSG)) JOB(MONMSGQMSG) JOBQ(*LIBL/QCTL)_**     

                              
A file named **monAS400msgq.csv** must be present in the folder indicated by the -config parameter, like /JavaSrc/     

The rows in the file consists of three or four fields separated by semicolons.      
**Search-string** ; **prio** or an X (default is 1) ; **type** (INFO or ERR) ; **reply** value depending on the message type.

When a message is retrieved from the **message queue** it compares with the **search-string** of every row.     
When a hit is found is saves the **pri**o and the **type** and checks the next row.     
This means that the last hit is used.     
If it is not an X the result is sent to the Jvakt server.    
This means the rows with the lowest **prio** and shortest **search-string** should appear early in the file.     
So, a hit in the row CPF;10;ERR will be replaced by a later row like CPF12;30;INFO and then again CPF1212;X;      

The exception of this rule is when the **reply** field is used. The **first hit** trigger an auto-answer to the message.    


 
 



  
  