# CheckDiskSpace  

CheckDiskSpace is a command line program that checks the remaining disk space on a drive.  

The parameters and their meaning are:   
**-jvakt**          A switch to enable report to Jvakt. Default is no connection to Jvakt.   
**-id**             Used as identifier in the Jvakt monitoring system.   
**-config**         The directory where to find the Jvakt.properties file. like "-config c:\Temp". Optional. Default is the current directory.   
**-drv**            Three values are mandatory: the **drive**, the minimum **percentage**, the minimum **space** (GB). e.g -drv D: 10 150 -drv F: 12 120   
The return code is 0 when OK else 12.   

Example:   
**C:\Java\jdk\bin\java.exe -cp C:\JavaSrc Jvakt.CheckDiskSpace -id SAP_PROD_DiskSpace -jvakt -drv C: 10 10 -drv D: 5 85 -drv E: 10 35**  


# PropUpdateJv  

PropUpdateJv is a command line program that changes a **Jvakt.properties** file.  

Example:   
**java -cp C:\JavaSrc;commons.codec.jar Jvakt.PropUpdateJv -config C:\JavaSrc -mode active -encode**  

The only parameters are **-config** and **-mode**.   
'**-config C:\JavaSrc**' to make the program find the Jvakt.properties file.  
'**-mode active**' or '**-mode dormant**' to change the mode variable inside the file to either dormant or active.  
'**-encode**' will encode the passwords in the a properties file. Jvakt.properties is the default file.  
'**-decode**' will decode the passwords in the a properties file. Jvakt.properties is the default file.  
'**-filename console.properties**' will make the program to change another file than the default file.  
'**-charset UTF16**' Default input file charset is UTF8. It could be UTF-16, UTF_16BE, UTF_16LE, UTF-32, ASCII, ISO8859_1...       
   If not used the PropUpdateJv will try to figure out the proper charset.     
   The output file charset will always be UTF8!"      
   The program will usually detect UTF-16 and UTF8 so don't use the -charset parameter unnecessarily.
[See which charset you can choose from](https://docs.oracle.com/javase/8/docs/technotes/guides/intl/encoding.doc.html)


A companion command is:   
**java -cp C:\JavaSrc Jvakt.RptToJv -host 127.0.0.1 -port 1956 -type Active -id Jvakt -config C:\JavaSrc**      

It's used to set the running server status to either active or dormant. 

The both of them can be scheduled before a service windows where a lot of errors are produced.   
If dormant none of the errors are triggering any mail or SMS.  

# SendMailSingle  

SendMailSingle is a command line program used to send a single simple mail to a number of receivers.  


Example:   
**java.exe -cp \JavaSrc;\JavaSrc\jakarta.activation-api-2.2.0.jar;\JavaSrc\jakarta.mail-2.2.0.jar Jvakt.SendMailSingle -to name1@gmail.com -subject "jVakt triggered message: %1 %3" -body %4**  


**-config C:\JavaSrc** to make the program find the Jvakt.properties file.  
**-to**  List of receivers. Comma separeted with no spaces. Like name1@gmail.com,name1@gmail.com     
**-subject**  The subject of the mail enclosed in double quotation marks.     
**-body**  The body of the mail enclosed in double quotation marks.     

The Jvakt.properties must contain: 
smtpuser, smtppwd, smtphost and smtpport.

Like:     
smtphost = smtp.gmail.com     
smtpuser = user1@gmail.com    
smtppwd = pw    
smtpport = 587     
   
# PlugIvantiSM    

PlugIvantiSM is a plugin triggered from the core of Jvakt when line is added or removed in the console.   

You need to update three files: **Jvakt.properties**, **PlugIvantiSM.properties** and **PlugIvantiSM.csv**.    
 
**Jvakt.properties.**     
The Jvakt core reads three lines in the Jvakt.properties to know when to run the plugin.     
\# cmdPlug1  The string to run the plugin. Like: **_javaw -cp Jvakt.jar Jvakt.PlugIvantiSM_**          
\# cmdPlug1prio30 = Y/N Use Y to include messages from 30 and higher.   
\# cmdPlug1delete = Y/N Use Y to trigger the plugin also when a row is deleted from the console.    

**N.B** If you have an older installation add the field **recid** to the console table:    
ALTER TABLE console ADD COLUMN recid varCHAR(255);     
COMMENT ON COLUMN Console.recid IS 'Field used by plugin 1';

Example **Jvakt.properties**:  
cmdPlug1 = javaw -cp Jvakt.jar Jvakt.PlugIvantiSM        
cmdPlug1prio30 = N     
cmdPlug1delete = N     

**PlugIvantiSM.properties**
The **PlugIvantiSM.properties** file is used by the plugin and contains a number of fields with default values used when connecting to Ivanti and sending a Jason file.    
All fields are unique for an Ivanti connection.  
The fields are:   
**auth** (it's the rest_api_key gotten from Ivanti to be used in the rest authentication) and    
Host, path, port, service,category, impact, ownerteam, profilelink_recid, source, urgency, causecode, resolution, firstcallresolution, owner and test.   

**The filter file PlugIvantiSM.csv**     
The **PlugIvantiSM.csv** "filter" file contains the rules to which incidents is to be sent to Ivanti.    
Every row from the console is tested.   
Strings can be divided by an &.    
In the example L;monIpPort&Ubuntu&FTP, both monIpPort and Ubuntu and FTP must be present to make a hit.    
There are three types of rows used to create the rules for the filter.      
They start with either E; L; or C;    

E;strings   ( Exclude: if the strings are found no Ivanti incident is created )     
C;strings   ( Close: if the strings are found the Ivanti incident created as closed )     
L;strings   ( Logged: if the strings are found the Ivanti incident created as Logged )     

E;*         ( Special. Makes all incidents to be initially excluded if not identified by a L; or C;    

Check the PlugIvantiSM.csv.sample file for examples.    
  
# PlugSyslog    

PlugSyslog is a plugin triggered from the core of Jvakt when line is added or removed in the console.   

You need to update three files: **Jvakt.properties**, **PlugSyslog.properties** and **PlugSyslog.csv**.    
 
**Jvakt.properties.**     
The Jvakt core reads three lines in the Jvakt.properties to know when to run the plugin.     
\# cmdPlug2  The string to run the plugin. Like: **_javaw -cp Jvakt.jar Jvakt.PlugSyslog_**          
\# cmdPlug2prio30 = Y/N Use Y to include messages from 30 and higher.   
\# cmdPlug2delete = Y/N Use Y to trigger the plugin also when a row is deleted from the console (not supported by PlugSyslog).    

Example **Jvakt.properties**:  
cmdPlug2 = javaw -cp Jvakt.jar Jvakt.PlugSyslog       
cmdPlug2prio30 = N     
cmdPlug2delete = N     

**PlugSyslog.properties**
The **PlugIvantiSM.properties** file is used by the plugin and contains the HOST name and UDP port to the syslog server (like checkmk).    
The fields examples are:   
**host = syslogserver.domain.se**     
**port = 314**     

**The filter file PlugIvantiSM.csv**     
The **PlugSyslog.csv** "filter" file contains the rules to which incidents is to be sent to the syslog server.    
Every row from the console is tested.   
Strings can be divided by an &.    
In the example L;monIpPort&Ubuntu&FTP, both monIpPort and Ubuntu and FTP must be present to make a hit.    
There are two types of rows used to create the rules for the filter.      
They start with either E; or L;    

E;strings   ( Exclude: if the strings are found no syslog line is sent )     
L;strings   ( Logged: if the strings are found the syslog line is sent )     

E;*         ( Special. Makes all incidents to be initially excluded if not identified by a L;    

Check the PlugSyslog.csv.sample file for examples.    
  

# GetImap4Msg (example program)   

GetImap4Msg is a command line program used to analyze mail directed Jvakt.   
It connects to a mailbox folder reads and analyze the mails and update the Jvakt server.  
The analyze logic is implemented inside the GetImap4Msg source.
This makes the GetImap4Msg an example which must be adopted to the specific usage.       

Example:   
**java -cp C:\JavaSrc;\JavaSrc\jakarta.activation-api-2.2.0.jar;\JavaSrc\jakarta.mail-2.2.0.jar Jvakt.GetImap4Msg -config C:\GetEmail\INBOX**  

**-config C:\JavaSrc** to make the program find the Jvakt.properties file.  

The Jvakt.properties must contain:  
jvhost = host.domain.com   
jvport = 1956   
smtpuser = MAILTOJV@domain.com   
smtppwd = pw   
imaphost = imap.domain.com   
imapport = 993    
imapSSL = Y   
imapRW = Y   
imapFolder= INBOX    
   
# DW2Jvakt (example program)   

DW2Jvakt is a command line program used to analyze msgs in an AS400 server and report to Jvakt.   
It connects to an AS400 message queue er reads and analyze messages and update the Jvakt server.  
It is used in an older AS400 with Java 6.
The analyze logic is implemented inside the DW2Jvakt source.
This makes the DW2Jvakt an example which must be adopted to the specific usage.       
The DW2Jvakt should be called from a CL program monitoring the message queue, like    
LOOP:       RCVMSG     MSGQ(ITOCTOOLS/&MSGQI) MSGTYPE(*ANY) +   
Example of full CL program not included (yet).         

Example how to start DW2Jvakt from inside an AS400:   
**java -cp /JavaSrc:/JavaSrc/jt400.jar Jvakt.DW2Jvakt -ah as400.domain.com -jh jvakt.domain.com -jp 1956 -q /qsys.lib/jvakt.lib/jvakt.msgq**  
or started from a CL program:    
 **CD         DIR('/JavaSrc')                             
 JAVA       CLASS('Jvakt.DW2Jvakt') PARM('-ah 'as400.domain.com' +        
            '-jp' '1956' +   
            '-q' '/qsys.lib/jvakt.lib/jvakt.msgq' +   
           '-jh' 'jvakt.domain.com') +            
            CLASSPATH('/JavaSrc:/JavaSrc/jt400.jar')**     

-ah = as400.domain.com. Host address of the AS400 server.   
-jh = jvakt.domain.com. Host address of the Jvakt server.   
-jp = 1956.   Port of the Jvakt server.      
-q = /qsys.lib/jvakt.lib/jvakt.msgq - The name of the As400 message queue. 
   
# MonDB_SQL    

**MonDB_SQL** is a command line program used to query SQL-Server tables.   
This makes the GetImap4Msg an example which must be adopted to the specific usage.       

Example:   
java -Djava.library.path=C:\JavaSrc -cp C:\JavaSrc;C:\JavaSrc\mssql-jdbc.jar Jvakt.MonDB_SQL -show -list -norun -host localhost -inst default -coll SID -table sid.TBTCO -where "[JOBNAME] like 'EU_REORG' and  STATUS = 'R' "    
IF %ERRORLEVEL% EQU 0 (     
java -cp c:\JavaSrc Jvakt.RptToJv -id SAP_Check -host jvhost -type s -ok -body "No EU_REORG jobs running"   
)  else (    
java -cp c:\JavaSrc Jvakt.RptToJv -id SAP_Check -host jvhost -type s -err -body "EU_REORG jobs STILL running!"   
)   

The **-Djava.library.path** is needed to show where the file **sqljdbc_auth.dll** is located.   
The **sqljdbc_auth.dll** file is needed when integrated authentication is used to access the SQL-server.  
If not present the **-user** and **-pw** parameters must be used.   

**Parameters:  **  
**-config** The directory of the input files. Like: -config c:\Temp\   
**-run**    To actually update the status in Jvakt.    
**-host**   The host name or IP address of the SQL server.   
**-port**   The port number of the SQL server."  
**-inst**   The instance of the SQL database."  
**-coll**   The collection of the SQL database."  
**-user**   The username in the SQL database."  
**-pw**     The password.  
**-table**  The table to query.  
**-where**  The where statement of the query.  
**-show**   Show the response from the server.   
**-list**   List the result from the query.    

 The **returncode** shows the number of hits made by the query.

**Jvakt.properties:**   
If the -run parameter is used the properties **jvport** and **jvhost** is used in the Jvakt.properties file.   
   
# CpyAS400TblToSQLsvr    

**CpyAS400TblToSQLsvr** is a command line program used to copy a single AS400 table to SQL-Server.    

If you need to copy many tables like all tables in an AS400 library, check the "How to..." pages.    

Example:   
C:\Java\jdk64\bin\java.exe -Djava.library.path=C:\Jvakt -cp C:\Jvakt\jt400.jar;c:\Jvakt\mssql-jdbc.jar;c:\Jvakt\Jvakt.jar Jvakt.CpyAS400TblToSQLsvr -run -as400host ashost -as400user asuser -as400pw as400pwpw -as400lib aslib -as400tbl trhist -SQLhost sqlhost -SQLuser sqluser -SQLpw sqlpwpw -SQLdbase sqldb -numlog 10000 -sqlisec y      

**-sqlisec y**    
The **-Djava.library.path** is needed to show where the file **sqljdbc_auth.dll** is located.   
The **sqljdbc_auth.dll** file is needed when integrated authentication is used (-sqlisec y) to access the SQL-server.  
If not present the **-SQLuser** and **-SQLpw** parameters is used.   

**Parameters:  **  
**-run**          To actually do the copy. -norun only checks the connections and the existence of the  AS400 table.    
**-AS400host**    The AS400 host name or IP address.   
**-AS400port**    The AS400 port number. (optional, the default port is 8471)."  
**-AS400user**    The AS400 username."  
**-AS400pw**      The AS400 password.  
**-AS400lib**     The AS400 library name.  
**-AS400tbl**     The AS400 table name.  
**-AS400where**   The AS400 where statement (optional, like: old='A' and lgtyp='L'.   
**-SQLhost**      The SQL server host name or IP address.   
**-SQLport**      The SQL server port number. (optional, the default port is 1433).  
**-SQLisec**      Y or N. The SQL server integrated security is used to log on.  
**-SQLuser**      The SQL server username.    (optional. Used if '-SQLisec N').  
**-SQLpw**        The SQL server password.    (optional. Used if '-SQLisec N').  
**-SQLdbase**     The SQL server database name.  
**-SQLtbl**       The SQL server table name.  (optional. Default name is AS400lib_as400tbl)    
**-SQLdrop**      The SQL server table is dropped before a new table is created. (optional. 'DROP TABLE IF EXISTS')   
**-SQLdropOnly**  The SQL server table is dropped, no new table is created or copied. (optional. 'DROP TABLE IF EXISTS')   
**-Char2Varchar** Fields of type CHAR is converted to VARCHAR.   
**-numlog**       How often the commit is done and the insert statement is shown in the log. (default is 1).    

Restrictions:     
Because the rules in SQL server are more restricted in the SQL server than As400 some changes may occur.     
A dollar sign ($) in the field name is changed to a 'S' and the sufix '_R' is added.     
An 'at' sign (@) in the field name is changed to a 'A' and the sufix '_R' is added.    

Some words are prohibited to use as field names in the SQL server but not so in the AS400.     
The words DESC,OPEN,PROC,FROM,OPTION,USER,FILE,KEY,IN,IS is suffixed with '_R' to be allowed in SQL-server.    

A field length can be very long in the AS400 but the maximum in the SQL server is 8000. So any field longer than 8000 is shortened to 8000.    

The number of fields in the SQL server is limited to 1024. If more fields is present the copy is aborted.         

The maximum row size is restricted to 8060 in SQL-server. If the row size exceeds this value it might help using the **-Char2Varchar** switch.    
