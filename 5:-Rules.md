## Meaning of the fields in the status table.
### state	A=Active I=Inactive D=Dormant
Dormant means eny errors regarding the row is visible in the Console but no mail or SMS text messages are issued.

### id	Descriptive key
This is the base identification field. 
There might be several rows with the same id but with different properties like prio and type.

### prio	Priority
This field will give the chance to have multiple rows with the same id.
Default is prio 30. 
Any number below 30 will make it more important and the color magenta will be used in the console to make it pop. Number 10 and below will make any error known around the clock disregarding the chktim field.

## type	R=Repeated I=Immediate S=Scheduled


status	OKAY or not
body	Any text delivered by the agent
rptdat	The time of the agent report
chkday	*ALL MON TUE...
chktim	The end time for check
errors	Number of error status reported
accerr	Number of errors accepted before a msg is triggered
msg	1=tagged for to be handled bu the msg routine
msgdat	Time the msg routine was triggered
console	C=tagged for to be shown/removed on/from the console
condat	Time the console was updated
info	Description of the checkpoint
plugin	The plugin to run when msg is triggered
agent	Description of the reporting agent
sms	
smsdat	
