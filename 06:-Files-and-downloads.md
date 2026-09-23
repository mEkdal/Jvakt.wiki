## PostgreSQL database      

[PostgreSQL](https://www.postgresql.org/)   
[Download PostgreSQL](https://www.enterprisedb.com/download-postgresql-binaries/)


### AdoptOpenJDK    

[AdoptOpenJDK](https://adoptopenjdk.net/index.html)

Jvakt is mainly tested with OpenJDK 8 (LTS) with JVM HotSpot. Both x64 and x86 is fine. 
If the Jvakt.Server would need more menory use x64 with the -Xmx parameter    

Like:   
**C:\Java\jdk64\bin\java.exe -Xmx4096m -Xms1024m -cp Jvakt.jar;postgresql.jar Jvakt.Server -log -config C:\JavaSrc > Server.log 2> ServerE.log**    

## JAR files   

### Jvakt.jar    
[https://github.com/mEkdal/Jvakt/blob/master/Jvakt.jar](https://github.com/mEkdal/Jvakt/blob/master/Jvakt.jar)    
This file contains all Jvakt classes and has the jar files below included too.     
Included jar files are:   
commons.codec.jar, gson.jar, jakarta.activation-api.jar, jakarta.mail.jar, jfreechart.jar, jt400.jar, postgresql.jar and syslog4j.          

### PostgreSql.jar    
[PostgreSQL JDBC Driver Homepage](https://jdbc.postgresql.org/)    
[PostgreSQL JDBC Driver Download](https://jdbc.postgresql.org/download/)    
If you are using Java 8 or newer then you should use the JDBC 4.2 version.

### jakarta.mail.jar     
[Read about the Jakarta Mail project](https://projects.eclipse.org/projects/ee4j.mail)  

Both the **jakarta.mail-2.0.1.jar** and **jakarta.activation-api-2.0.1.jar** or newer is needed.  
Older versions won't work anymore.

[Download](https://eclipse-ee4j.github.io/mail/)
[Download activation API](https://repo1.maven.org/maven2/jakarta/activation/jakarta.activation-api/2.0.1/)    
[Download the jakarta.mail jar.](https://repo1.maven.org/maven2/jakarta/mail/jakarta.mail-api/2.0.1/) 

Jakarta mail 2.1 also works but you need to run Jvakt using Java version 11 or higher. (It's tested with Java 17 and 21.)     
In this case you will need jakarta.activation-api-2.1.3.jar, angus-activation-2.0.2.jar,     
jakarta.mail-api-2.1.3.jar and angus.mail-2.0.3.jar.   

[Download mail API](https://repo1.maven.org/maven2/jakarta/mail/jakarta.mail-api/2.1.3/)
[Download activation API](https://repo1.maven.org/maven2/jakarta/activation/jakarta.activation-api/2.1.3/)          
[Download the two angus jar files](https://mvnrepository.com/artifact/org.eclipse.angus)


### mssql-jdbc-6.2.1.jre8.jar and sqljdbc_auth.dll     

[Download MS SQL JDBC jar file](https://docs.microsoft.com/en-us/sql/connect/jdbc/download-microsoft-jdbc-driver-for-sql-server?view=sql-server-ver15)

You will find the proper jar file inside the downloaded zip file.   
e.g. the file **mssql-jdbc-8.4.1.jre8.jar** is suitable for Java 8.    

You will also find **sqljdbc_auth.dll** inside the zip file.  
You must use the 32-bit or 64 bit version depending on if the java is 32 or 64 bit.    


### ojdbc6.jar    

NOTE: The Oracle jar isn't included in the Jvakt.jar file, but is needed in the -cp path when monitoring Oracle DBs.

[Oracle Database 11 JDBC Drivers](https://www.oracle.com/se/database/technologies/jdbcdriver-ucp-downloads.html)      
[Oracle Database 12 JDBC Driver](https://www.oracle.com/database/technologies/jdbc-drivers-12c-downloads.html)   

This depends on the version of the DB.   
Maybe ojdbc7.jar is better with a new Oracle DB but the ojdbc6 has worked fine so far.   

### jt400.jar    

[JTOpen: The Open Source version of the IBM Toolbox for Java ](https://github.com/IBM/JTOpen/)  
[Download jt400.jar](https://github.com/IBM/JTOpen/releases)

You will find **jt400.jar** inside the downloaded zip file.    
[Documentation of JT400](https://www.ibm.com/support/knowledgecenter/ssw_ibm_i_71/rzahh/page1.htm)

### jfreechart.jar
The homepage of the JFreeChart is here:  https://www.jfree.org/jfreechart/      
Download of the binary jar can be made from here: https://jar-download.com/artifacts/org.jfree/jfreechart     

### commons-codec.jar
The homepage of the Apache Commons Codec is here:  https://commons.apache.org/proper/commons-codec/      
Download of the binary jar can be made from here: https://commons.apache.org/proper/commons-codec/download_codec.cgi     

### gson.jar
The homepage of gson is here:  https://github.com/google/gson/      
Download of the binary jar can be made from here: https://search.maven.org/artifact/com.google.code.gson/gson     
or [Download gson](https://repo1.maven.org/maven2/com/google/code/gson/gson/2.11.0/)     

### syslog4j-0.9.61.jar    
The homepage of syslog4j is here:  https://github.com/graylog-labs/syslog4j-graylog2/ and http://www.syslog4j.org/           
Download of the binary jar can be made from here: https://jar-download.com/?search_box=syslog4j-0.9.61     


## Properties files   

### jVakt.properties    
\# PostgreSQL DB name         
database = Jvakt    
\# PostgreSQL user name and pw. Update access    
dbuser = Jvakt     
dbpassword = pw     
\# host name and port of PostgreSQL server     
dbhost = 127.0.0.1     
dbport = 5432     
\# host name and port of Jvakt server process     
jvhost = 127.0.0.1     
jvport = 1956     
\# receivers of status mail, comma separated multiple addresses allowed     
toSts = receiver1@gmail.com,receiver2@gmail.com     
\# receivers of error and warning mail, comma separated multiple addresses allowed     
toEmail = receiver1@gmail.com,receiver2@gmail.com     
\# Sender email address     
fromEmail = sender@gmail.com     
\# properties of smtp and imap connection. Note that the smtpuser and smtppwd is used in the imap connection too.     
smtphost = smtp.gmail.com     
smtpuser = sender@gmail.com     
smtppwd = pw     
smtpport = 587     
imaphost = imap.gmail.com     
imapport = 993     
imapport = 143     
imapSSL = Y     
imapRW = N     
imapFolder= INBOX     
\# mode of the server. active or dormant. When dormant no mail is sent.     
mode = active     
\# autocreate yes or no. yes is the default.     
\# yes, creates automatically new lines in the status table.     
\# no, prohibits automatic new lines in the status table and free info messages.     
\# When no, create a line in the status table with id=INFO-to-console type=T and state=A. Else the F9 in the console won't work.     
autocreate=yes     
\# To send SMS via a "Cinterion MC55i Terminal GPRS modem with serial conn" and      
\# a "W&T COM Port Redirector" that connects the terminal to ethernet.     
\# "W&T COM Port Redirector" https://www.wut.de/e-58www-10-inus-000.php     
\# Cinterion MC55i Terminal GPRS modem with serial conn      
\# http://www.warburtech.co.uk/products/gsm/terminals/cinterion.mc55i.terminal/     
\# "W&T COM Port Redirector" https://www.wut.de/e-58www-10-inus-000.php     
SMShost = 111.222.333.444     
SMSport = 8000     
toSMS = +46737050505    
\# dbwritesMax gives the number after a disconnect and a new reconnect to the Db is made.    
dbwritesMax = 10000     
\# senders contain comma separated strings that must be found in the sender address so be accepted by GetMail2Jvakt.       
\# senders=* accepas all senders. Default is no acceptance.      
senders = @domain1.com,user1.dname,@domain2.se     
\# exsubjects contain comma separated strings that must NOT be found in subject or body. This to filter unwanted spam.  
\# exsubjects and senders are used by  GetMail2Jvakt.   
exsubjects = Automatic reply,vacation    
\# How many days to accept before warning of old https certificate     
CertAgeDays = 100     
\# plugin1   it is used to trigger a plugin program when rows is add3d or removed from the console!    
\# plugin1   Keep cmdPlug1, cmdPlug1prio30 and cmdPlug1delete commented if not used!    
\# cmdPlug1       = javaw -cp Jvakt.jar Jvakt.PlugIvantiSM  (The command to call plugin1)    
\# cmdPlug1prio30 = Y ( includes console messages from 30 and higher. )    
\# cmdPlug1delete = Y ( the plugin is triggered also when a row is deleted from the console. )    
\# cmdPlug2       = javaw -cp Jvakt.jar Jvakt.PlugSyslog  (The command to call plugin1)    
\# cmdPlug2prio30 = Y ( includes console messages from 30 and higher. )    
\# cmdPlug2delete = Y ( the plugin is triggered also when a row is deleted from the console. )    
cmdPlug1 = javaw -cp Jvakt.jar Jvakt.PlugIvantiSM    
cmdPlug1prio30 = Y     
cmdPlug1delete = Y    
cmdPlug2 = javaw -cp Jvakt.jar Jvakt.PlugSyslog 
cmdPlug2prio30 = Y
cmdPlug2delete = N


### console.properties       
\# PostgreSQL DB name       
database = Jvakt       
\# PostgreSQL user name and pw. read only access       
dbuser = console       
dbpassword = Jvakt       
\# host name and port of PostgreSQL server       
dbhost = localhost       
dbport = 5432       
\# host name and port of Jvakt server process       
jvhost = 127.0.0.1       
jvport = 1956       
\# The commands to start the history and status app, which runs in completely separate processes. (Note the front slashes! Don't use backslash.)   
cmdHst = javaw -cp jvakt.jar Jvakt.consoleHst       
cmdSts = javaw -cp jvakt.jar Jvakt.consoleSts       
cmdStat = javaw -cp jvakt.jar Jvakt.StatisticsChartLauncher    
cmdStats = javaw -cp jvakt.jar Jvakt.StatisticsChart    
\# statsDir is optional. It will help other apps to easy find the folder of the statistical files.     
statsDir = //ubuntu1/jvStats     

## csv files    

### monHttp-01.csv    
\# Checks the response from a HTTP request.    
\# Will establish a http connection to the server and check if the response is the expected.    
\# ID ; host name ; port ; the URL path ; string expected in the response ; description    
\# SAP    
SAP_netweaver_Prod;host1.domain.com;8080;/sub/healthcheck;DB connection OK;SAP sample system    
\# Oracle    
ORA_Glassfish_Test;host1.domain.com;8090;/ora/healthcheck;DB connection OK;ORA sample system    

### monHttps-01.csv    
\# Checks the response from a HTTPS request.    
\# Will establish a https connection to the server and check if the response is the expected.    
**\# ID ; host name ; port ; the URL path ; string expected in the response ; description**    
\# Check ADFS server https://adfs.domain.com/adfs/fs/federationserverservice.asmx    
ADFS server;adfs.domain.com;443;/adfs/fs/federationserverservice.asmx;federationserverservice;Company ADFS server ( https://adfs.domain.com/adfs/fs/federationserverservice.asmx )    

### monIPAddr-01.csv    
\# Checks the response of an IP-address.    
\# IPv4. monIPAddr will try to establish a TCP connection to port 7 (Echo) and will use ICMP (ping) as a fallback.     
\# **ID ; host ; description ; wan router ; status**     
\# wan router: If an IP-address is entered, it must answer to a ping ping to activate this test.     
\# i.e. The host will be OK of the wan is down.     
\# This is used to avoid that all hosts behind a wan are marked as in error when the wan is lost.         
\# Add a separate single line to test the wan.         
\# status: The status field can be INFO if ERR isn't wanted.    
AS400_AS08;as08;AS400 Production server at remote site;10.7.61.1    
AS400_WAN;10.7.61.1;WAN Production servers at remote site    

### monIpPorts-01.csv
\# Checks the response of a port at an IP-address.     
\# IPv4. Will try to establish a TCP connection to the port.    
\# ID ; host name ; port ; description    
\# AS400    
AS400_AS08;as08.domain.com;23;Produktion    
AS400_AS10;as10.domain.com;23;Test    
\# IUCLID    
SVR475_ChesarDerby;svr475.domain.com;3306;Chesar 3 Derby DB     
REACH_IUCLID6;svr477.DOMAIN.COM;8080;IUCLID 6.0     
REACH_Chesar3;svr475.domain.com;8080;Chesar3     

### SendMail30-01.csv
\### Sends mail to interested persons (normally prio 30 and upward)    
\### Some part of the first field must match the ID of the checkpoint.    
\# part of the ID ; mail address ; lowest prio of interest (default is 30 )    
\# SAP    
SAP_;user1@gmail.com;0    
SAP_;user2@live.com;0     
MAIL_From_SAP;user1@gmail.com    
MAIL_From_SAP;user3@hotmail.com    
\#LAN     
Unomaly;user1@live.com    
Unomaly;user2@gmail.com;35    
Unomaly;user4@hotmail.com    

### SarchMail-01.csv
\# ID of checkpoint ; M or O (Mandatory or Optional mail) ; D or S ( mark mail as Deleted or Seen ) ; G or B ( mail regardeed as Good/Bad ) ;         
MAIL_SUNET.SE_Echo;M;D;G;@sunet.se;Echo from Perstorp;;     
MAIL_From_BarTender;O;S;G;BarTender;;found the Seagull License Server;     
MAIL_From_Diesel_Generator;O;S;G;UPS_Notification;Motos is stopped;;     
MAIL_From_Diesel_Generator;O;S;G;UPS_Notification;Auto mode Ready;;     
MAIL_From_Diesel_Generator;O;S;B;UPS_Notification;;;     

## Examples of cmd files 

### basejobs.cmd  ( recomended to be excuted every minute. )   
@rem *** CheckStatus cecks for errors and time-outs. It sets the proper status to if mail or SMS are to be sent or if shown in the console. ***    
java -cp C:\JavaSrc;C:\JavaSrc\postgresql.jar Jvakt.CheckStatus -config D:\Jvakt-console\config >> CheckStatus.log 2>> CheckStatusE.log    

@rem *** Check the mailbox for mail directed to Jvakt. This can be executed elsewhere if every minute is too often. ***   
java -cp C:\JavaSrc;C:\JavaSrc\jakarta.activation-api-2.0.0.jar;C:\JavaSrc\jakarta.mail-2.0.0.jar Jvakt.GetMail2Jvakt -config C:\Mail2Jvakt > Mail2Jvakt.log  2> Mail2JvaktE.log    
    
@rem *** SendMail30 sends mail according to the file SendMail30-01.csv. It is mainly interested of prio from 30 and above. ***    
java -cp C:\JavaSrc;C:\JavaSrc\postgresql.jar;C:\JavaSrc\javax.mail.jar Jvakt.SendMail30 -config D:\Jvakt-console\config >> SendMail30.log 2> SendMail30E.log    
     
@rem *** SendMail sends mail according to the file jVakt.properties. It is only interested of prio below 30. ***    
java -cp C:\JavaSrc;C:\JavaSrc\postgresql.jar;C:\JavaSrc\javax.mail.jar Jvakt.SendMail -config D:\Jvakt-console\config >> SendMail.log 2> SendMailE.log    
    
@rem *** SendSMS sends SMS according to the file jVakt.properties. Olny prio 29 or below. ***    
java -cp C:\JavaSrc;C:\JavaSrc\postgresql.jar Jvakt.SendSMS -config D:\Jvakt-console\config >> SendSMS.log 2> SendSMSE.log    

@rem *** console2html creates a html file of the console. The file then copies to the webserver ***    
java -cp C:\JavaSrc;C:\JavaSrc\postgresql.jar Jvakt.console2html -config D:\Jvakt-console\config > console.work 2> consoleE.log
move /Y console.work console.html    
    

### Housekeeping.cmd
set PGPASSWORD=pw     
"C:\PostgreSQL\9.6\bin\psql.exe" -d Jvakt -U Jvakt -c "select * from consolehst where credat < now()::date - 62;"      
"C:\PostgreSQL\9.6\bin\psql.exe" -d Jvakt -U Jvakt -c "delete from consolehst where credat < now()::date - 62;"      
"C:\PostgreSQL\9.6\bin\psql.exe" -d Jvakt -U Jvakt -c "select * from status where type = 'D';"     
"C:\PostgreSQL\9.6\bin\psql.exe" -d Jvakt -U Jvakt -c "delete from status where type = 'D';"       
     
### StartServer.cmd   
@rem - Activate_dly activates Jvakt.server 15 minuter after start. (makes Jvakt.Server leave dormant mode)  
start "Activate" activate_dly.cmd   
   
@rem - Saves the old logs       
java.exe -cp C:\JavaSrc Jvakt.ManFiles -run -sdir C:\JavaSrc -suf .log -tdir C:\JavaSrc\logs -move -unique -nosub
   
@rem - Jvakt.server receives status reports from the agents and monitors and updates the database.    
@rem - Jvakt.server never end and should be started as soon as the server starts.    
C:\Java\jdk64\bin\java.exe -Xmx4096m -Xms1024m -cp C:\JavaSrc;C:\JavaSrc\postgresql.jar Jvakt.Server -log -config C:\JavaSrc > Server.log 2> ServerE.log    


### activate_dly.cmd   
@rem Activates Jvakt.server after 15 minutes   
@rem If the mode parameter is dormant in Jvakt.properties the active command has to be made twice rendering this first activate command void.   
@rem If the mode parameter is dormant in Jvakt.properties a second activation has do me made from the console or the activate.cmd.   
timeout 900    
java -cp C:\JavaSrc Jvakt.RptToJv -host 127.0.0.1 -port 1956 -type Active -id Jvakt -config D:\Jvakt-console\config >> activate.log    
exit   

### dormant.cmd   
@rem in-activates Jvakt.server and changes the mode paramteter in Jvakt.properties to dormant    
@rem When Jvakt.Server starts and the mode parameter is dormant the active command has to be made twice to take effect.   
@rem The activate.cmd/dormant.cmd combo is usable during service-windows and similar to avoid unneccesary error mails and SMS texts.     
java -cp C:\JavaSrc Jvakt.RptToJv -host 127.0.0.1 -port 1956 -type Dormant -id Jvakt -config D:\Jvakt-console\config >> activate.log    
java -cp C:\JavaSrc Jvakt.PropUpdateJv -config C:\JavaSrc -mode dormant >> activate.log    

### activate.cmd   
@rem Activates Jvakt.server and changes the mode paramteter in Jvakt.properties to active    
@rem When Jvakt.Server starts and the mode parameter is dormant, the active command has to be made twice to take effect.   
@rem The activate.cmd/dormant.cmd combo is usable during service-windows and similar to avoid unneccesary error mails and SMS texts.     
java -cp C:\JavaSrc Jvakt.RptToJv -host 127.0.0.1 -port 1956 -type Active -id Jvakt -config D:\Jvakt-console\config >> activate.log   
java -cp C:\JavaSrc Jvakt.PropUpdateJv -config C:\JavaSrc -mode active >> activate.log   
