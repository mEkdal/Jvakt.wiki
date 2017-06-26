## RptToJv.java
RptToJv is the main class to be used by agent reporting.
It can be executed from the command line and thus be triggered from inside scripts and other system where a command can be called.

### Command line example
When executed without any switch the help text is shown
**java -cp "C:\Users\micke\workspace\jVakt\bin" Jvakt.RptToJv **

-- Inet: Acer-Predator/192.168.1.191

RptToDW 1.0 Date 2017-02-01_01
by Michael Ekdal Perstorp Sweden.

-host    - default is 127.0.0.1
-port    - default is 1956
-id
-ok      -> status=OK
-err     -> status=ERR
-info    -> status=INFO
-sts     - default is OK
-body    - Any descriptive text
-type    - R=repetetive I=immediate S=scheduled D=delete P=plugin A=active

