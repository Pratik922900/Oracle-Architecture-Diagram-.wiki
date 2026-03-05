1.Where are the listener.ora and tnsnames.ora files typically located?

n Oracle Database, the listener.ora and tnsnames.ora files are usually located in the Oracle Network Admin directory.

📂 Default Location

The typical location is:

$ORACLE_HOME/network/admin

Files Present in This Folder

In this directory you will normally see:

listener.ora → Listener configuration file

tnsnames.ora → Client connection alias file

sqlnet.ora → Network configuration file

The location can be changed using the TNS_ADMIN environment variable.

2. How do you start and check the status of the Listener?

In Oracle Database, the Listener is managed using the Listener Control Utility (lsnrctl).

1️⃣ Start the Listener

To start the listener:

lsnrctl start

This command starts the default listener (LISTENER).

If you have a specific listener name:

lsnrctl start LISTENER
2️⃣ Check Listener Status

To check whether the listener is running:

lsnrctl status

This command shows:

Listener name

Host name

Port number (usually 1521)

Services registered with the listener

Listener start 

