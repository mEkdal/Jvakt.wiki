## Meaning of the fields in the status table.
Whenever **RptToJv** starts to report in a row will be auto-created with default values.   
If one or more row with a matching id is found, all will be updated with the new status.   
A row can be manually updated by a tool like **pgAdmin** or **SQuirrel SQL** to change the default values.    
pgAdmin can also be used to create more rows of same id but with for instance different prio.   
The fields state, prio, type, chkday, chktim and accerr are fields sometimes in need of other values than the default.

### state	A=Active I=Inactive D=Dormant D=History
**A** is the default value set in an auto-created row.    
**D** means any errors regarding the row is visible in the Console but no mail or SMS text messages are issued.     
**H** means any messages regarding the row is moving directly to history and is not shown in the console.     
**I** means the row is ignored.

### id	Descriptive key
This is the base part of the key, the prio field is the other. 
There might be several rows with the same id but with different **prio**.

### prio     Priority
This field will give the chance to have multiple rows with the same id.
Default is prio 30.   
Any number below **30** will make it more important and the color magenta will be used in the console to make it pop.    Number **10** and below will make any error known around the clock disregarding the chktim field.

## type	R=Repeated S=Scheduled T=Basic I=Immediate 
The type field governs how the row will be handled.      
**R** will make Jvakt.CheckStatus expect the row to be updated at regular intervals. 
Less than 20 minutes is expected or a time-out warning will be issued.       
**I** is an immediate message. It will be shown at once in the console. It is intended for impromptu messages that cannot be prepared for. e.g. a new type of error message fond in a log.      
**S** will make Jvakt.CheckStatus expect the row to be updated at a specific time found in field chktime. 
A time-out warning will be issued if the row is not updated.      
**T** if a status of ERR is reported, an error in the console and mail and/or SMS is issued. But no time out will be issued.      
**D** will make it marked for deletion. The housekeeping job will delete it.      


## status	OK, INFO, TOut or ERR.
-**OK** is the common status use.  
A status of OK will not be shown in the Console except if the record of of type **I**.        
-**ERR** is set when an error is found.          
Used when an error is found by a monitor or agent e.g. when a ping times out.        
-**TOut** is set when the the rptdat timestamp isn't updated in due time.          
When the type is **S** the **rptdat** is expected to be updated at any time before the **chktim** at the days of **chkday**.         
When the type is **R** the **rptdat** is expected to be updated at least every 20 minutes after the **chktim** at the days of **chkday**.         
When the type is **T** no time out checks are made.         
-**INFO** informational message.   
Usually used with records of of type **I**.        


## body	Any text delivered by the agent
An explanatory body of text. e.g. the text found in a log file. 

## rptdat	The time of the report
The timestamp when the status of the row was updated.          
It is updated every time a monitor or agent updates the status. e.g every time the status from a ping is reported in.      

## chkday	*ALL or MON TUE WED THU FRI SAT SUN
***ALL** is the default value and means the row is considered all days of week.    
For instance a combo of **MON TUE THU** will make the row considered on Monday, Tuesday and Thursday. 
Note that a simple space is expected as a separator.

## chktim	The start time for check ( HH:MM:SS )       
The format span is from 00:00:00 until 23:59:59.           
When the row type is **R** it will be checked for repetitive updates after this time. 
    Max 20 minuted delay is allowed then a **TOut** status is issued.      
When the row type is **S** there will be a check at the the time set by chkday/chktim.     
    This is useful to keep track of for instance backup jobs running once a day.      

## errors	Number of error status reported
A counter of the number of errors reported in.
It will be zero as soon a OK is reported in.

## accerr	Number of errors accepted before a msg is triggered
Acceptable number of errors before the row is handled.
A row of type **S** should normally be 0. This is because the check is only made once a day.     
A row of type **R** could be higher than 0 to allow for temporary outages.

## msg	set by the ChkStatus pgm to be handled by the SendMail program.      
Could have a value of M, T, R, S or empty.   
**M** means a warning mail should be sent    
**T** means a Time-out mail.   
**S** means a mail has been sent.   
**R** means a mail indicating the problem is solved and status is OK should be sent.   

## msgdat	Time the msg routine was triggered
Timestamp of when the mail was sent.

## console	C=tagged for to be shown/removed on/from the console
Could have a value of C.     
**C** means the row should me visible in the Console.

## condat	Time the console was updated
Timestamp of when the console updates.

## info	Description of the checkpoint
An optional descriptive field of comments set by hand.

## plugin	The plugin to run when msg is triggered      
**N.B. This functionality is disabled**      
An optional program triggered when a Error is reported.
e.g. C:\JavaSrc\Plugin01.cmd
The fields **id**, **prio**, **status** and **body** are sent as parameters.

## agent	Description of the reporting agent
The host-name and IP-address of the agent whom updated the row.

## sms	tagged to be handled by the SendSMS program.
Could have a value of M, T, R, S or empty.   
**M** means a warning SMS text should be sent.    
**T** means a Time-out SMS text should be sent.   
**S** means a SMS text has been sent.   
**R** means a SMS text indicating the problem is solved and status is OK should be sent.   

## smsdat	
Timestamp of when the SMS text was sent.      

## msg30 tagged to be handled by the SendSMS30 program.
Could have a value of M, T, R, S or empty.   
**M** means a warning mail should be sent.    
**T** means a Time-out mail.   
**S** means a mail has been sent.   
**R** means a mail indicating the problem is solved and status is OK should be sent.   

## msgdat30	
Timestamp of when the mail was sent.

## chktimto	The end time for checks ( HH:MM:SS )       
The format span is from 00:00:00 until 23:59:59. The default value is 23:59:59.          
