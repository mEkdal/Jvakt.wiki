# The console GUI 

You can start the console gui like:   
* javaw -cp console.jar Jvakt.console  
* javaw -cp c:\JavaSrc;c:\JavaSrc\postgresql.jar Jvakt.console  

This depends on where you have stored the classes.  

The console must also find the file console.properties in the 'current' directory.  

It must contain these rows:  

\## This file is used by the console GUI.  
\# PostgreSQL DB name  
database = Jvakt  
\# PostgreSQL user name and pw. read only access  
dbuser = console  
dbpassword = pw  
\# host name and port of PostgreSQL server  
dbhost = jvaktserver.domain.com  
dbport = 5432  
\# host name and port of Jvakt server process  
jvhost = jvaktserver.domain.com  
jvport = 1956  
\# The commands to start the history ans status app, which runs in completely separate processes.  
cmdHst = javaw -cp console.jar Jvakt.consoleHst  
cmdSts = javaw -cp console.jar Jvakt.consoleSts  

![GUI](https://user-images.githubusercontent.com/26957803/99075126-4020c900-25b9-11eb-8fe5-349129691833.png)  

Press the button to toggle the automatic update. 
This is needed to stop the automatic update in the status table screen to be able to update the fields. 
 
Remember to use the F1 key to see the help screen. 

### DORMANT 
Note the text in the button. 
The regular text is "Autoupdate ON. System ACTIVE". 
It might say "Autoupdate ON. System DORMANT". 
 
DORMANT means Jvakt won't send any mail or SMS, only the console is updated. 

The server is in DORMANT mode about 30 minutes after start to give time to agents to report in. 
It's also in DORMANT mode during the service windows and during the summer and winter clock re-set. 
 
You can use the F8 key to toggle DORMANT off/on. 
 
### History  

Use F5 in the Console-windows to start the History app.  
Here you can see the history of the rows previously present in the Console.  

![History](https://user-images.githubusercontent.com/26957803/99080860-30f24900-25c2-11eb-8e3c-55b5137736fa.png)

The SEARCH field is a SQL where statement. It is active when an ending space is present! 

Examples:  
id ilike '%SAP_PROD%'  
body ilike '%msgw%'   
id ilike '%checklogs%' and body ilike '%ora-%'   

![Search Field](https://user-images.githubusercontent.com/26957803/99080971-5a12d980-25c2-11eb-8db3-9c92c2fc84e6.png)

