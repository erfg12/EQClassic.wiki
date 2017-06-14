**1)** Download required files, "EQClassic Alpha DB SQL Files", "EQClassic Alpha Server Files", "Quest Files" and "Map Files".
Unzip "EQClassic Alpha Server Files" to your desktop. Put "Quest Files" and "Map Files" inside this folder.

**2)** Download/Install required 3rd party software.

- **MySQL 5.1** or newer (https://dev.mysql.com/downloads/mysql/) (run and setup root credentials)

- **ActivePerl 5.12** (http://eqemu.github.io/downloads/ActivePerl-5.12.3.1204-MSWin32-x86-294330.msi)

- **MySQL Workbench** (https://dev.mysql.com/downloads/workbench/)

**3)** Make database table data.
1. Open MySQL Workbench.
2. connect to 127.0.0.1 and use root credentials.
3. make a new schema called eqclassic, and make it default.
4. open the eqclassic.sql file in MySQL Workbench and run it.

You can change "accounts" table to add more accounts to login.

**4)** Edit login.ini and db.ini to reflect your MySQL root credentials. 
Want someone to connect to your server via the internet? Change 127.0.0.1 in login.ini and boot5zones.bat to your external IP (whatismyip.com)

**4)** Run Login.exe, World.exe and Boot5Zones.bat (in this order). Leave these windows open, as this is your server.