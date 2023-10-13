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

Get module:\
`ServerFunctions module = api.getServerFunctionsModule();`
***
Getting submodule:
| Method                    | Returning value| Description                                             |
|---------------------------|----------------|---------------------------------------------------------|  
| module.getPlayerManager() | PlayerManager  | Get instance of manager, where all players are placed   |  
| module.getBasicMethods()  | BasicMethods   |  Get instance with basic methods                        |
| module.getServerMethods() | ServerMethods  | Get instance with server methods                        |  

***
### PlayerManager

Get submodule:\
`PlayerManager playerManager = module.getPlayerManager();`

Methods : 
| Method                    | Returning value| Description                                             |
|---------------------------|----------------|---------------------------------------------------------|  
| playerManager.getPlayerData(String) | PlayerData| Get instance of manager, where all players are placed   |  
| playerManager.registerPlayerData(String, String) | PlayerData| Get instance of manager, where all players are placed   |  
| playerManager.unregisterPlayerData(String) | void| Get instance of manager, where all players are placed   |  
| playerManager.downloadPlayerData(String, String) | void| Get instance of manager, where all players are placed   |  
| playerManager.updatePlayerData(String, String)  | void|  Get instance with basic methods                        |
| playerManager.deletePlayerData(String, String) | void| Get instance with server methods                        |  

All functions require two String arguments. The first argument is always uuid, the second is the nickname, example:
```
playerManager.downloadPlayerData("a31bb745-a40c-37d1-9bd7-901744c2ee35", "Adamson")`.
```
Each function can accept one OfflinePlayer argument instead of String arguments, example:
```
OfflinePlayer player = Bukkit.getOfflinePlayer(UUID.fromString("490c73b7-e9ed-3e8a-9699-08707cf98255"));
playerManager.downloadPlayerData(player);
```

To get PlayerData use `getPlayerData(String, String)`, when PlayerData has not been registered before, this function will return null. Editing player data is described below. This plugin automatically downloads player data from the database upon entering the server and registers PlayerData on the server (additionally, it updates the data of the player's last entry to the server and adds the next entry to the counter). Example:
```
PlayerData data = playerManager.getPlayerData("a31bb745-a40c-37d1-9bd7-901744c2ee35", "Adamson");
if (data != null) {
    System.out.println("PlayerData has found!");
}
```

If you want to get PlayerData offline player, you need to register him. The preferred way of registering a player is via the `downloadPlayerData(String, String)` function. This function registers PlayerData if it has not been previously registered, then retrieves the data from the database (when there is no data in the database yet, it creates a new record). This is the best option for creating PlayerData. This function should be used whenever you want to update PlayerData with data from the database, which is 99% of cases before using `getPlayerData(String, String)`. Example:
```
playerManager.downloadPlayerData("a31bb745-a40c-37d1-9bd7-901744c2ee35", "Adamson");
PlayerData data = playerManager.getPlayerData("a31bb745-a40c-37d1-9bd7-901744c2ee35", "Adamson");
```

If you just want to register PlayerData only on the server, use `registerPlayerData(String, String)`. However, if you want to unregister PlayerData, use `unregisterPlayerData(String, String)`. These functions do not interfere with the database, i.e. after using `registerPlayerData(String, String)` the data will be default (they will not be downloaded from the database), and `unregisterPlayerData(String, String)` will delete PlayerData only from the server, not from the database.

To update the data in the database based on the PlayerData on the server, use `updatePlayerData(String, String)`. This should always be done after editing PlayerData on the server, so that the database always has up-to-date data. Example:
```
playerManager.updatePlayerData("a31bb745-a40c-37d1-9bd7-901744c2ee35", "Adamson");
```

If you want to delete PlayerData on the server and in the database, use `deletePlayerData(String, String)`, REMEMBER: it is irreversible! Example:
```
playerManager.deletePlayerData("a31bb745-a40c-37d1-9bd7-901744c2ee35", "Adamson");
```
\
After registering and downloading PlayerData `PlayerData data = playerManager.getPlayerData(myPlayer)`, you can edit the data.\
PlayerData handling methods:
|        Getter           |      Setter/adder      | Description                               |
|-------------------------|------------------------|-------------------------------------------|  
| data.getJoinTime()      | data.addJoinTime(long) | Get/add player's join time in seconds     |  
| data.getLastJoin()      | data.setLastJoin(Date) | Get/set last join date                    |  
| data.getFirstJoin()     | data.setFirstJoin(Date)| Get/set first join date                   |  
| data.getJoinCount()     | data.addJoinCount(int) | Get/add number of joins                   |  
| data.isOnline()         |                        | Check if player is online                 |  
| data.getOfflinePlayer() |                        | Get player as OfflinePlayer (can be null) |  
| data.getNickname()      |                        | Get nickname of player                    |  
| data.getUuid()          |                        |  Get UUID of player                       |

\
Simple code adding player's join time:
```
GlobalAPITBManager api = GlobalAPITB.getAPI();
        
ServerFunctions module = api.getServerFunctionsModule();
PlayerManager playerManager = module.getPlayerManager();
        
playerManager.downloadPlayerData("a31bb745-a40c-37d1-9bd7-901744c2ee35", "Adamson");
PlayerData data = playerManager.getPlayerData("a31bb745-a40c-37d1-9bd7-901744c2ee35", "Adamson");
data.addJoinTime(600000);
        
playerManager.updatePlayerData("a31bb745-a40c-37d1-9bd7-901744c2ee35", "Adamson");
```

***
### BasicMethods

Get submodule:\
`BasicMethods basicMethods = module.getBasicMethods();`

Methods : 
| Method                                                    | Returning value| Description                           |
|-----------------------------------------------------------|----------------|---------------------------------------|  
| basicMethods.isInteger(String)                            | boolean        | Check if String is integer            |  
| basicMethods.copyPartialMatches(String, List, Collection) | Collection     | Method from org.bukkit.util.StringUtil|  
| basicMethods.startsWithIgnoreCase(String, String)         | boolean        | Method from Check if String is integer|  

Method `isInteger(String)` full code example:
```
GlobalAPITBManager api = GlobalAPITB.getAPI();

ServerFunctions module = api.getServerFunctionsModule();
BasicMethods basicMethods = module.getBasicMethods();

if (basicMethods.isInteger("123")) {
   Bukkit.getLogger().info("This is a number!");
}
```

`copyPartialMatches(String, List, Collection)` and `basicMethods.startsWithIgnoreCase(String, String)` are the same as in Bukkit, look in [StrinUtil JavaDocs](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/util/StringUtil.html).

***
### ServerMethods

Get submodule:\
`ServerMethods serverMethods = module.getServerMethods();`

Methods : 
| Method                       | Returning value| Description                                                     |
|------------------------------|----------------|-----------------------------------------------------------------|  
| serverMethods.getAnyPlayer() | Player         | Returns online player (if no one is on the server, returns null)|  

Method `getAnyPlayer()` full code example:
```
GlobalAPITBManager api = GlobalAPITB.getAPI();

ServerFunctions module = api.getServerFunctionsModule();
ServerMethods serverMethods = module.getServerMethods();

Player player = serverMethods.getAnyPlayer();
```

