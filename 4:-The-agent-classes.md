## RptToJv.java
RptToJv is the main class to be used by agent reporting.
It can be executed from the command line and thus be triggered from inside scripts and other system where a command can be called.  

### Type of report
The type of the report is important.  
**R** is the preferred type to use whenever possible. It requires the agent to report the status of the object at regular intervals. If the agent fails to report the status the server side will notice lateness and issue a warning.   
**S** is used when an event monitored happens every day or a specific weekday. e.g. use RptToJv.java in backup scripts to monitor the backups. A warning will be issued when the report is late.   
**T** is used when an event monitored has no known time when to report . No time out warning will be issued.   
**I** is used at any time to send a warning or information to the console. No lateness tests are possible.    
If no previous row exists in the status table it will be created.   
In might be necessary to update new row if the default rules is not sufficient.  

### Command line example
When executed without any switch the help text is shown  
**java -cp C:\JavaSrc Jvakt.RptToJv**  
response:  
_-- Inet: Acer-Predator/192.168.1.191_  

_RptToDW (2017-02-01) _  
_by Michael Ekdal Perstorp Sweden._  

_-host    - default is 127.0.0.1_  
_-port    - default is 1956_  
_-id_  
_-ok      -> sts=OK_  
_-err     -> sts=ERR_  
_-info    -> sts=INFO_  
_-sts     - default is OK_  
_-body    - Any descriptive text_  
_-type    - R=repetetive S=scheduled T=regular(no timeout) I=immediate D=delete _  

## CheckLogs.java
CheckLogs is used to check text file based logs of different types.
It can be executed from the command line.   
It expects three text files to be present, **CheckLogs.srch**, **CheckLogs.okay** and **CheckLogs.must**.   
**CheckLogs.srch** must contain error strings to search for. e.g. **ORA-**  
**CheckLogs.okay** Can be empty. Strings considered okay even when triggered by the CheckLogs.srch file. e.g. **ORA-01013**   
**CheckLogs.must** Can be empty. Can contain strings that must be present. e.g. **Successfull transfer**   

It might need the **jVakt.properties** file containing jvphost and jvport.  
The environmental variable Errorlevel is set to the number of errors found, else 0.    

The parameters and their meaning are:   
**-dir** = The name of the directory to scan for log files, like **-dir c:\Temp\**  
**-suf** = The suffix of the log files you want to include in the scan, like **-suf .log**  
**-pos** = Text that must be contained in the log file names, like **-pos glassfish**  
**-id**  = Used as identifier in the Jvakt monitoring system. Optional.  
**-psav** = A switch that saves the position of the scanned file until next scan. No rename of the logfile is made.  
**-ren** = A switch that makes the scanned file be renamed instead of saving position.    
**-jvakt** = A switch to enable report to Jvakt. Default is no connection to Jvakt. Optional.    
**-jvtype** = The type of the Jvakt report. Optional.  The default is **R**. Optional.    
**-config** = The directory where to find the Jvakt.properties file. like **-config c:\Temp\**. The default is the current directory. Optional.    
**-charset** = Default is UTF8. It could be UTF-16, UTF-32, ASCII, ISO8859_1...    

This example scans files ending with .log in c:\logs\. The status is sent to the Jvakt server. 
java -cp C:\JavaSrc **Jvakt.CheckLogs** **-psav** **-dir** c:\logs\ **-suf** .log **-id** TestSystemA 

This example scans files ending with AftgSndFtp.log. The status is sent to the Jvakt server. 
It also checks the ERRORLEVEL variable and sends an email dpending of the result.   
java -cp C:\JavaSrc Jvakt.CheckLogs -jvakt -jvtype S -ren -dir C:\Logs\ -pos AftgSndFtp.log -suf .log -id SEND_FTP_CheckLogs    
set RC=%ERRORLEVEL%   
if %RC% EQU 0 ( "send OK mail"  )  
if %RC% GEQ 1 ( "send FAIL mail" )  


