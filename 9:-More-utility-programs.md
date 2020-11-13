# PropUpdateJv  

PropUpdateJv is a command line program that changes a **Jvakt.properties** file.  

Example:   
**java -cp C:\JavaSrc Jvakt.PropUpdateJv -config C:\JavaSrc -mode active**  

The only parameters are **-config** and **-mode**.   
'**-config C:\JavaSrc**' to make the program find the Jvakt.properties file.  
'**-mode active**' or '**-mode dormant**' to change the mode variable inside the file to either dormant or active.  

A companion command is:   
**java -cp C:\JavaSrc Jvakt.RptToJv -host 127.0.0.1 -port 1956 -type Active -id Jvakt -config C:\JavaSrc**      

It's used to set the running server status to either active or dormant. 

The both of them can be scheduled before a service windows where a lot of errors are produced.   
If dormant none of the errors are triggering any mail or SMS.  

