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
java.exe -cp C:\JavaSrc Jvakt.CheckDiskSpace -id SAP_PROD_PCP_DiskSpace -jvakt -drv C: 10 10 -drv D: 5 85 -drv E: 10 35     

## How to check a logfile      
@rem *** Checking a log file and renaming it afterwards ***      
java.exe -cp C:\JavaSrc Jvakt.CheckLogs -jvakt -jvtype S -ren -dir C:\Logs\ -pos FtpSnd.log -suf .log -id SEND_FTP_CheckLogs    

**CheckLogs.srch** file  ( read by the Jvakt-CheckLogs program )      
Error      
**CheckLogs.okay** file  ( read by the Jvakt-CheckLogs program )      
_This file is empty_       
**CheckLogs.must** file  ( read by the Jvakt-CheckLogs program )      
_This file is empty_       

@rem *** Checking a log file read-only and saving the position until next check ***      
java.exe -cp C:\JavaSrc Jvakt.CheckLogs -jvakt -psav -suf .log -dir D:\glassfish\logs\ -pos server.log -id ChkLogs_glassfish      

**CheckLogs.srch** file  ( read by the Jvakt-CheckLogs program )      
Error      
**CheckLogs.okay** file  ( read by the Jvakt-CheckLogs program )      
_This file is empty_       
**CheckLogs.must** file  ( read by the Jvakt-CheckLogs program )      
_This file is empty_       

## How to check a for Windows Hyper-V events with some help from PowerShell.        
### CMD file
C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe -File GetEvents.ps1      
java -cp C:\JavaSrc Jvakt.CheckLogs -jvakt -jvtype I -ren -dir C:\MonEventLogs\Hyper-V\ -pos CheckLogs -suf .txt -id Chk_Hyper-V_events     

### GetEvents.ps1 file     
Get-WinEvent -FilterHashtable @{ LogName='Microsoft-Windows-Hyper-V-VMMS-Admin'; StartTime=( (Get-Date).AddMinutes(-16))} -ComputerName Svr1  | Out-File .\CheckLogs-svr1.txt -Encoding utf8  -Width 240     
Get-WinEvent -FilterHashtable @{ LogName='Microsoft-Windows-Hyper-V-VMMS-Admin'; StartTime=( (Get-Date).AddMinutes(-16))} -ComputerName svr2  | Out-File .\CheckLogs-svr2.txt -Encoding utf8  -Width 240         
Get-WinEvent -FilterHashtable @{ LogName='Microsoft-Windows-Hyper-V-VMMS-Admin'; StartTime=( (Get-Date).AddMinutes(-16))} -ComputerName svr3  | Out-File .\CheckLogs-svr3.txt -Encoding utf8  -Width 240     

**CheckLogs.srch** file  ( read by the Jvakt-CheckLogs program )      
Warning     
Error     
 W a r n i n g      
 E r r o r     

**CheckLogs.okay** file  ( read by the Jvakt-CheckLogs program )      
10103 Warning    
19060 Error    
18012 Error    
18016 Error    
32315 Warning     

**CheckLogs.must** file  ( read by the Jvakt-CheckLogs program )      
_This file is empty_       


## How to check for Windows Hyper-V replication status with some help from PowerShell.        
### CMD file
C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe -File GetEvents.ps1      
java -cp C:\JavaSrc Jvakt.CheckLogs -jvakt -jvtype R -ren -dir C:\MonHyperVstatus\ -pos CheckLogs-tgtsvr -suf .txt -id Hyper-V_tgtsvr_Status      
java -cp C:\JavaSrc Jvakt.CheckLogs -jvakt -jvtype R -ren -dir C:\MonHyperVstatus\ -pos CheckLogs-srcsvr -suf .txt -id Hyper-V_srcsvr_Status       
java -cp C:\JavaSrc Jvakt.ManFiles -run -del -hou 72 -nolist -sdir C:\MonHyperVstatus -suf .sav      

### GetEvents.ps1 file
Get-VMReplication -ComputerName tgtsvr | Out-File .\CheckLogs-tgtsvr.txt -Encoding utf8     
Get-VMReplication -ComputerName srcsvr | Out-File .\CheckLogs-srcsvr.txt -Encoding utf8     

**CheckLogs.srch** file  ( read by the Jvakt-CheckLogs program )      
Error      
Critical      

**CheckLogs.okay** file  ( read by the Jvakt-CheckLogs program )      
_This file is empty_       

**CheckLogs.must** file  ( read by the Jvakt-CheckLogs program )      
_This file is empty_       

## How to check a folder for old files queuing up.
@rem *** Checking files are imported into APP and not remaining on disk ***      
java -cp C:\JavaSrc Jvakt.ManFiles -nosub -pre SAP_ -suf .xml -sdir E:\Files\APP\In -min 30 -nolist > c:\temp\Check_Folders.txt    
IF %ERRORLEVEL% EQU 0 (     
C:\Java\jdk\bin\java -cp c:\JavaSrc Jvakt.RptToJv -host jvakt.domain.com -id Files_from_APP -ok  -body "No files from APP in queue"     
) else (     
C:\Java\jdk\bin\java -cp c:\JavaSrc Jvakt.RptToJv -host jvakt.domain.com -id Files_from_APP -err -body "Files from APP in queue"     
)     






