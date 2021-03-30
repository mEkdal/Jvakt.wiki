## How to check if services are running in Windows
@rem *** Check if the "IndexWorker" Service is running ***      
sc query "IndexWorker" | findstr /i "RUNNING"       
IF %ERRORLEVEL% EQU 0 (       
RptToJv.exe -host jvakt.domain.com -id IndexWorker-service -ok  -body "Service IndexWorker is RUNNING"      
)  else (      
RptToJv.exe -host jvakt.domain.com -id IndexWorker-service -err -body "Service IndexWorker is NOT RUNNING"      
)     

## How to check diskspace in Windows
@rem *** Check the C: D: and E: drives ***      
C:\Java\jdk\bin\java.exe -cp C:\JavaSrc Jvakt.CheckDiskSpace -id SAP_PROD_PCP_DiskSpace -jvakt -drv C: 10 10 -drv D: 5 85 -drv E: 10 35     

## How to check a logfile
@rem *** Checking a log file and renaming it afterwards ***      
java.exe -cp C:\JavaSrc Jvakt.CheckLogs -jvakt -jvtype S -ren -dir C:\Logs\ -pos FtpSnd.log -suf .log -id SEND_FTP_CheckLogs    

@rem *** Checking a log file read-only and saving the position until next check ***      
java.exe -cp C:\JavaSrc Jvakt.CheckLogs -jvakt -psav -suf .log -dir D:\glassfish\logs\ -pos server.log -id ChkLogs_glassfish      

