# The console GUI 

You can start the console gui like:   
* javaw -cp console.jar Jvakt.console  
* javaw -cp c:\JavaSrc;c:\JavaSrc\postgresql.jar Jvakt.console  

This depends on where you have stored the classes.  

You also need access to a console.properties file in the same folder.  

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

