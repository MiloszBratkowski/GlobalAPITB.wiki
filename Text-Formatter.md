# Description
This module allows you to use text formatting mechanisms, including color operations.

# Commands
- /gapi module text_formatter info - display module's configuration.
- /gapi module text_formatter help - display module commands.

# Configuration
Firstly enable module in */plugins/GlobalAPITB/config.yml* and execute /gapi reload.

Module doesn't have any configuration setctions. Config file is empty.

# API
If you don't have api yet, go to [Get API](https://github.com/MiloszBratkowski/GlobalAPITB/wiki/Get-API).

Get module:\
`TextFormatter module = api.getTextFormatterModule();`
***
Getting submodule:
| Method                    | Returning value| Description                                             |
|---------------------------|----------------|---------------------------------------------------------|  
| module.getColorFormatter() | ColorFormatter | Get instance of color formater  |  

***
### ColorFormatter 

Get submodule:\
`ColorFormatter colorFormatter = module.getColorFormatter();`

Methods : 
| Method                    | Returning value| Description                                             |
|---------------------------|----------------|---------------------------------------------------------|  
| playerManager.addColors(String) | String| Generate bukkit colored text by color codes.  |  
| playerManager.removeAllColors(String) | String| Remove all colors from text.   |  
| playerManager.hexToColor(String) | String| Replace hex codes to standard color codes.   |  
| playerManager.getColor(String) | Color| Get Java Color by color name.   | 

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

