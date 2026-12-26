# MSPro Server V18 (repack)

Configuration and data of the MSPro V18 server, without executables, licenses (`Data.xtr`), logs or passwords.

- Put the server executables in each folder.
- Put your `Data.xtr` in the root; MSPro Admin copies it to every program folder.
- The MSPro Admin installer creates the ODBC connection, writes the SQL user and password in the `.ini` files,
  links ServerManager and sets the players' IP (`ServerList.dat`, `MapServerInfo.dat` ship with `127.0.0.1`).
- `Database/MuOnline.sql`: the MuOnline database for SQL Server 2014 or newer: tables, procedures and the
  configuration rows, without guilds, logs or rankings. The installer runs it.
- It creates one Game Master per class (`MSProDW`, `MSProDK`, `MSProFE`, `MSProMG`, `MSProDL`, `MSProSU`, `MSProRF`,
  `MSProGL`; the account has the same name), level 400 with equipment. Each installation gets random passwords; read them with
  `SELECT memb___id, memb__pwd FROM MEMB_INFO WHERE memb___id LIKE 'MSPro%'`. To remove one, also delete its row
  in `Data/Util/GameMaster.txt`.
