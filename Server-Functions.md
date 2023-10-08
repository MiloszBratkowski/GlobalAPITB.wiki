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
If you don't have api yet, go to [Get API](https://github.com/MiloszBratkowski/GlobalAPITB/wiki/Get-API).

Get module:

`GlobalNetwork module = api.getGlobalNetworkModule();`
***
Getting submodule:
| Method                    | Returning value| Description                                             |
|---------------------------|----------------|---------------------------------------------------------|  
| module.getPlayerManager() | PlayerManager  | Get instance of manager, where all players are placed   |  
| module.getBasicMethods()  | BasicMethods   |  Get instance with basic methods                        |
| module.getServerMethods() | ServerMethods  | Get instance with server methods                        |  

***
### PlayerManager

Get subomodule:

`PlayerManager playerManager = getPlayerManager();`

Methods : 
| Method                    | Returning value| Description                                             |
|---------------------------|----------------|---------------------------------------------------------|  
| playerManager.getPlayerData(String) | PlayerData| Get instance of manager, where all players are placed   |  
| playerManager.registerPlayerData(String, String) | PlayerData| Get instance of manager, where all players are placed   |  
| playerManager.unregisterPlayerData(String) | void| Get instance of manager, where all players are placed   |  
| playerManager.downloadPlayerData(String, String) | void| Get instance of manager, where all players are placed   |  
| playerManager.updatePlayerData(String, String)  | void|  Get instance with basic methods                        |
| playerManager.deletePlayerData(String, String) | void| Get instance with server methods                        |  

To register playerData use `registerPlayerData(String, String)`, as Strings type first: player uuid, second: player nickname. If player can be OfflinePlayer, you can use `registerPlayerData(OfflinePlayer)`. After register PlayerData is only on your server, there isn't in database. Best method to register PlayerData is `downloadPlayerData(String, String)`.

`unregisterPlayerData(String)` is deleting PlayerData (only on server).

`downloadPlayerData(String, String)` is best option to register/get from db/insert to db PlayerData. If PlayerData in't registered this function is registering there, then getting datas from db, if isn't exists insert new PlayerData to db.
