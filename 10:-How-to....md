## How to check if services are running in windows
@rem *** Check if the "IndexWorker" Service is running ***      
sc query "IndexWorker" | findstr /i "RUNNING"       
IF %ERRORLEVEL% EQU 0 (       
RptToJv.exe -host jvakt.domain.com -id IndexWorker-service -ok  -body "Service IndexWorker is RUNNING"      
)  else (      
RptToJv.exe -host jvakt.domain.com -id IndexWorker-service -err -body "Service IndexWorker is NOT RUNNING"      
)     

## How to check diskspace in windows
@rem *** Check if the "IndexWorker" Service is running ***      
C:\Java\jdk\bin\java.exe -cp C:\JavaSrc Jvakt.CheckDiskSpace -id SAP_PROD_PCP_DiskSpace -jvakt -drv C: 10 10 -drv D: 5 85 -drv E: 10 35     



