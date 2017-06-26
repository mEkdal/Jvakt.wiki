## RptToJv.java
RptToJv is the main class to be used by agent reporting.
It can be executed from the command line and thus be triggered from inside scripts and other system where a command can be called.

### Command line example
When executed without any switch the help text is shown  
**java -cp "C:\Users\micke\workspace\jVakt\bin" Jvakt.RptToJv**  
response:  
_-- Inet: Acer-Predator/192.168.1.191_  

_RptToDW 1.0 Date 2017-02-01_01_  
_by Michael Ekdal Perstorp Sweden._  

_-host    - default is 127.0.0.1_  
_-port    - default is 1956_  
_-id_  
_-ok      -> status=OK_  
_-err     -> status=ERR_  
_-info    -> status=INFO_  
_-sts     - default is OK_  
_-body    - Any descriptive text_  
_-type    - R=repetetive I=immediate S=scheduled D=delete P=plugin A=active_  
