

Jvakt is intended to be reactive, not proactive. 

The main goal is to keep track of the status while out of office. The console app will make it easy to keep track of the status while in office.

A problem will show up in the console and maybe trigger a mail depending of if the rules are fully filled.

A server is always active to receive the status updates from the monitors and agents. The server then updates the tables in the database.

A checking job is started on regular intervals to check the tables and send mails if necessary.

There is a monitoring job started at regular intervals checking access to resources like IP-addresses, IP-ports, mail and web servers.

A status job is started at regular intervals to send status mails.

Agents will report in its status at regular intervals.
