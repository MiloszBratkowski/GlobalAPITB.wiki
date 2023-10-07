# Description
This module allows you to save and read players to the database, it is an improved version of OfflinePlayer provided by Bukkit.
Additionally, it includes several smaller functions.

# Commands
- /gapi module server_functions info - display module's configuration.
- /gapi module server_functions storage - display storage configuration.
- /gapi module server_functions reload - reload configuration and restart module.
- /gapi module server_functions help - display module commands.

# Configuration
Firstly enable module in */plugins/GlobalAPITB/config.yml* and execute /gapi reload.

Open module configuration file (*/plugins/GlobalAPITB/modules/server_functions.yml*):

`use_uuid: false` - you can choose the data based on which the player will be registered (true - by uuid, false - by nickname). If your server is online-mode it's prefered to set true, in other case use false.

`storage_type: mysql` - selecting the database type. Available databases: mysql, sqlite.

`table_prefix: ""` and `table_suffix: ""` - setting prefixes and suffixes for created tables.

Database configuration:
```
storage:
  sqlite:
    filename: server_functions.db
  mysql:
    host: localhost
    port: 3306
    ssl: false
    user: root
    password: ""
    database: test
```

# API
if you don't have api yet, go to [Get API](https://github.com/MiloszBratkowski/GlobalAPITB/wiki/Get-API).

***
API get su:
| Method           | Returning value| Description                                                    |
|------------------|----------------|----------------------------------------------------------------|  
| api.getSender()  | SenderModule   |  Get sender instance, it sends datas to other servers.         |
| api.getReceiver()| ReceiverModule | Get receiver instance, it gets sent datas from other servers.  |  

***


