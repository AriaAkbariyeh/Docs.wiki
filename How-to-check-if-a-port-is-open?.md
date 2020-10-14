
You can use "netstat" to check whether a port is available or not.

Use the netstat -anp | find "port number" command to find whether a port is occupied by another process or not. If it is occupied by another process, it will show the process id of that process.

You have to put : before port number to get the actual output

Ex netstat -anp | find ":8080"


Use the following command for windows 10:

"netstat -ano|findstr "port no"