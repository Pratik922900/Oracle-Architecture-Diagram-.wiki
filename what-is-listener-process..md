A Listener process is a background network process in Oracle Database that listens for incoming client connection requests and connects them to the appropriate database instance.

In simple words 👇
👉 It acts like a receptionist for the database.
Client requests → Listener → Database instance

🔹 In Oracle Database

In Oracle Database, the listener process is called:

tnslsnr (TNS Listener)

🔹 What Does Listener Do?

Listens on a specific port (default: 1521)

Accepts client connection requests

Verifies service name

Hands over connection to the database server process

After connection is established → Listener is free for next request

🔹 Where is Listener Configuration File?

Default location:

$ORACLE_HOME/network/admin/listener.ora

This can be changed using:

TNS_ADMIN environment variable
🔹 How to Check Listener Status?
lsnrctl status

To start listener:

lsnrctl start

To stop listener:

lsnrctl stop
🔹 Important for DBA Interview (L1 Level)

If interviewer asks:

👉 What is Listener?
Answer:
Listener is a network process that listens on a specific port and establishes connection between client and Oracle database instance.

If you want, I can also explain:

Difference between listener and PMON

What is TNS

How listener works internally (step by step flow).




2. What is default location of listener.ora and tnsnames.ora ? Can this be changed?
In Oracle Database, both configuration files are stored by default in:

$ORACLE_HOME/network/admin

📌 Example (Linux):

/u01/app/oracle/product/19.0.0/dbhome_1/network/admin

📌 Example (Windows):

C:\app\oracle\product\19.0.0\dbhome_1\network\admin
🔹 What are these files?

listener.ora → Used to configure the Listener (port, protocol, SID, etc.)

tnsnames.ora → Used by clients to define service name, host, and port for database connection

✅ Can This Location Be Changed?

👉 Yes, it can be changed.

You can change the location using the environment variable:

TNS_ADMIN

If you set TNS_ADMIN to another directory, Oracle will look for:

listener.ora

tnsnames.ora

sqlnet.ora

in that new location instead of the default $ORACLE_HOME/network/admin.

🔹 Example (Linux)
export TNS_ADMIN=/home/oracle/network_config
🎯 Interview Answer (Short & Perfect)

Default location: $ORACLE_HOME/network/admin
Can it be changed? Yes, by setting the TNS_ADMIN environment variable.

3.What is TNS?
TNS stands for Transparent Network Substrate.

It is a communication protocol used in Oracle Database to establish a connection between a client and the database server over a network.It is used in:

tnsnames.ora

listener.ora

sqlnet.ora

Connection strings

Example of TNS entry in tnsnames.ora:

ORCL =
 (DESCRIPTION =
   (ADDRESS = (PROTOCOL = TCP)(HOST = 192.168.1.10)(PORT = 1521))
   (CONNECT_DATA =
     (SERVICE_NAME = orcl)
How TNS Works (Flow)

Client uses TNS name

TNS resolves host, port, service name

Connects to Listener (default port 1521)

Listener connects client to database instance

4. How will you find how many listeners are running in my server?
 In Oracle Database, you can check running listeners using the following methods.
Method 1 (Most Common – DBA Way)
lsnrctl status

This shows the default listener status.

If you have multiple listeners with different names:

lsnrctl status LISTENER_NAME

Example:

lsnrctl status LISTENER_TEST
 On Linux:

ps -ef | grep tnslsnr

👉 Each tnslsnr process = One running listener 

5. .Is it possible to have more than one listener for one database?
In Oracle Database, a single database instance can register with multiple listeners.

🔹 Why Use Multiple Listeners?

DBAs use multiple listeners for:

Different Ports

Example: One on 1521, another on 1522

Different Networks

One for internal users

One for external clients

Different Protocols

TCP

TCPS (SSL)

Load Separation / Security

🔹 How It Works

You create multiple entries in listener.ora

Start each listener with different name

Database registers dynamically using LOCAL_LISTENER parameter

Example:

ALTER SYSTEM SET LOCAL_LISTENER='LISTENER_TEST';

You can verify registration using:

lsnrctl status LISTENER_NAME
🔹 Important Point (Interview)

👉 One database instance can register with multiple listeners.
👉 One listener can also handle multiple databases.

6.How will you find whether a port is available?.

In a server where Oracle Database is installed, checking port availability is mainly an OS-level task.

🔹 Method 1: Using netstat (Linux)
netstat -tulnp | grep 1521

👉 If output appears → Port is already in use
👉 If no output → Port is available

🔹 Method 2: Using ss (Modern Linux – Recommended)
ss -lntp | grep 1521

Same logic:

Output present → Port busy

No output → Port free

🔹 Method 3: Using lsof
lsof -i:1521

If a process is shown → Port is in use.

🔹 Method 4 (Windows)
netstat -ano | findstr 1521

Then check PID in Task Manager.

🔹 If You Want to Test Connectivity from Client
telnet hostname 1521

or

nc -zv hostname 1521

6. what is listener in oracle database?
In Oracle Database, the Listener is a server-side network process that listens for incoming client connection requests and connects them to the appropriate database instance.

🔹 Simple Explanation

👉 Listener acts like a receptionist.

Client sends connection request

Listener receives request

Listener verifies service name

Listener forwards connection to database server process

After the connection is established, the listener is free to handle new requests.

Technical Name

The listener process is called:

tnslsnr

It listens on a specific port (default: 1521).

🔹 Why Listener is Required?

Without listener:

Remote clients cannot connect to Oracle database.

Only local connections would work.

🔹 How to Check Listener Status?
lsnrctl status

7. what is the name of the defalut listener?

In Oracle Database, a Listener is a process that listens for incoming client connection requests and connects them to the database instance.

The default listener in Oracle is called Oracle Net Listener.
Listener is a background process that:

Waits for client requests (like SQL Developer, application server, etc.)

Accepts connection on a specific port (default: 1521)

Hands over the connection to the appropriate database instance
How It Works

Client sends request using TNS (connect string).

Listener receives request on port 1521.

Listener checks which database/service is requested.

Listener connects client to that database instance.

After connection is established, Listener is free for next request.

👉 Listener does NOT stay involved after connection is established.

🔹 Listener Process Name

In OS level, listener runs as:

tnslsnr

You can check status using:

lsnrctl status
🔹 Important Files

Located inside:

$ORACLE_HOME/network/admin

Main files:

listener.ora → Listener configuration

tnsnames.ora → Client connection details

🔹 Real-Time Example (Interview Point)

If listener is down:

Database may be running

But clients cannot connect remotely

To start listener:

lsnrctl start
8.what is the ulility to start the database listener?

The utility used to start the database listener in Oracle Database is:

🔹 LSNRCTL Utility

It is part of Oracle Net Listener.

✅ Command to Start Listener
lsnrctl start
🔹 Other Useful LSNRCTL Commands
lsnrctl status     -- Check listener status
lsnrctl stop       -- Stop listener
lsnrctl reload     -- Reload configuration
lsnrctl services   -- Show registered services
🔹 Interview Answer (Short & Perfect)

The utility used to manage and start the Oracle Listener is LSNRCTL (Listener Control Utility).

Since you're preparing for DBA interviews, remember:

Database is started using → startup

Listener is started using → lsnrctl start

