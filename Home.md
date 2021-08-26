

Jvakt is a simple **reactive** monitoring system or rather toolbox. It's **not** proactive.     

It's a **passive** system where the the "agents" and "monitors" are active and are updating the server side.    
The server monitors that the agents sends a positive update in during the expected intervall.   
Jvakt issues warnings to the console and sends SMS and Mail where appropriate.    

The monitors and agents are simple command line programs configured by text files easily updated by a text editor like notepad.    
Because the RptToJv.exe program is all needed to update the server, it makes it imple to use in your own scripts or anything that can execute a command line program.     

They are mainly started by an OS scheduler. So far we have only used the windows scheduler which never has failed us so far.

The main goal is to keep track of the status of servers, applications, jobs and so on while in or out of office.    
The console app will make it easy to keep track of the status while in office.   

A problem will show up in the console and maybe trigger a mail or SMS text message depending on the rules.

The Jvakt server job receives status updates from the monitors and agents. The server then updates its tables in the database.

A monitoring job is started on regular intervals to check the tables and send mails and/or SMS texts if necessary.

There might be monitoring jobs starting at regular intervals to check access to resources like IP-addresses, IP-ports, mail and web servers.

Status jobs can be started at regular intervals to send status mails or SMS texts.

The Java Compiler Complience level is 1.6.  
Newer versions of java are working too. 
Java 8 is most used so far.   


