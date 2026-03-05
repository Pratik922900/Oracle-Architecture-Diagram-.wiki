1. What is the Oracle Listener and what is its role?

The Listener is a server-side process that runs on the database server and waits for requests from clients.

It works on a specific port number (default 1521).

It is controlled by the Listener Control utility (lsnrctl).

 Role of Oracle Listener

The Listener performs these main roles:

Accepts client connection requests
When a user tries to connect using SQL tools, the listener receives the request.

Establishes connection to the database instance
It forwards the request to the correct database instance.

Hands over the connection to a server process
After the connection is established, the listener’s job is mostly finished and the server process handles the session.

Supports multiple databases
One listener can serve multiple Oracle databases on the same server.

2. What is the purpose of the tnsnames.ora file?

The tnsnames.ora file in Oracle Database is used to store network service names that help clients connect to an Oracle database

1️⃣ Purpose of tnsnames.ora

The main purpose of the tnsnames.ora file is to map a simple service name to the database connection details such as:

Hostname (server name)

Port number

Service name or SID

This allows users to connect using a simple alias instead of typing full connection details.

3. What is the main difference between the listener.ora and tnsnames.ora files?

1️⃣ listener.ora

Configures the listener process.

Defines:

Host

Port

Protocol

Example:

LISTENER =
 (DESCRIPTION =
  (ADDRESS = (PROTOCOL = TCP)(HOST = localhost)(PORT = 1521))
 )
2️⃣ tnsnames.ora

Used by clients to connect to the database.

Contains network service names (aliases).

Example:

MYDB =
 (DESCRIPTION =
  (ADDRESS = (PROTOCOL = TCP)(HOST = localhost)(PORT = 1521))
  (CONNECT_DATA =
    (SERVICE_NAME = mydb)
  )
 )


