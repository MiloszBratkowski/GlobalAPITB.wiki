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
API module methods:
| Method           | Returning value| Description                                                    |
|------------------|----------------|----------------------------------------------------------------|  
| api.getSender()  | SenderModule   |  Get sender instance, it sends datas to other servers.         |
| api.getReceiver()| ReceiverModule | Get receiver instance, it gets sent datas from other servers.  |  

***
### **1. Sending data**

Data is sent via a method `sendData(DataPacket, ServerReceiver)` in the module. As method arguments, you must provide data as DataPacket and the target server as ServerReceiver.

To create a DataPacket use `DataPacket(JavaPlugin, String, Object)`, first argument is your plugin, second one is custom label for data, last one is your data as Object (must be Serializable!), you can send instance of your class, eg.: 

`DataPacket data = new DataPacket(plugin, "broadcast", "SERVER IS SHUTTING DOWN");`

Each package must have a target server. To select the target server, use the static method `getServerReceiver(String)` in the ServerReceiver class. As the name, enter the server name defined in the plugin configuration file. Eg.:

`ServerReceiver server = ServerReceiver.getServerReceiver("lobby");`

To send created data to selected server use `sendData(DataPacket, ServerReceiver)` in SenderModule instance `api.getSender()`.

Sample fully working code:

````
GlobalAPITBManager api = GlobalAPITB.getAPI();
GlobalNetwork module = api.getGlobalNetworkModule();

DataPacket data = new DataPacket(this, "broadcast", "ADMIN HAS JOINED!");
ServerReceiver server = ServerReceiver.getServerReceiver("lobby");
        
module.getSender().sendData(data, server);
````

To send data to all assigned servers use `ServerReceiver.getRegisteredServers()`, eg.:
````
for (String serverName : ServerReceiver.getRegisteredServers()) {
      ServerReceiver server = ServerReceiver.getServerReceiver(serverName);
      module.getSender().sendData(data, server);
}
````


### **2. Receiving data**

Receiving data is very simple and is done by the ReceiverListener, which should be added via the `addReceiver(ReceiverListener)` method in the instance of the ReceiverModule class.

First, create a class that implements the listener and do anything with your packet, eg.:

````
public class MyPackets implements ReceiverListener {
    @Override
    public void receivePacketEvent(DataPacket data) {
        if (data.getPlugin().equals(MyPlugin.getInstance())) {
            if (data.getLabel().equals("broadcast")) {
                String message = (String) data.getData();
                Bukkit.broadcastMessage(message);
            }
        }
    }
}
````

Finally register your class with listener by `addListener()` method in ReceiverModule, eg.:

````
GlobalAPITBManager api = GlobalAPITB.getAPI();
GlobalNetwork module = api.getGlobalNetworkModule();

ReceiverListener listener = new MyPackets();

module.getReceiver().addListener(listener);
````


