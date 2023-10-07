# Description
This module allows you to send messages (objects) between servers independently of other proxies.
To connect servers into a network, assign a port under which the plugin will receive sent packets
and enter a list of servers with the IP address and port assigned in the plugin config on another server,
data will be sent to these addresses.

# Commands
- /gapi module global_network info - display module's configuration.
- /gapi module global_network test - test connection with all assigned servers.
- /gapi module global_network reload - reload configuration and restart module.
- /gapi module global_network help - display module commands.

# Configuration
Firstly enable module in */plugins/GlobalAPITB/config.yml* and execute /gapi reload.

Open module configuration file (*/plugins/GlobalAPITB/modules/global_network.yml*), there are 2 main options.

**1. Type port for server client.**

ATTENTION! PORTS MUST BE FREE, I.E. NO SERVICES CAN USE THESE PORTS - THEY ARE RESERVED ONLY FOR COMMUNICATION VIA THIS PLUGIN.
THIS MEANS THAT YOU CANNOT ASSIGN A PORT HERE, E.G. YOUR SERVER.

It can be for eg.: your server's port multipled by 2 or increased by 1000.

`global_network_server_port: 30001`

**2. List all servers.**

Pattern for assigning a server to a server list: name@host:port. Name can be custom - there is a label to use in plugins. If any my plugin (with TB suffix) use this feature it require using server names in its config, not hosts and ports.

`server_list:`

`  - lobby@localhost:30002`

After configuration, execute /gapi module global_network reload. For testing connections you can run /gapi module global_network test, but tester shows CONNECTED only when destination server is running and plugin with enabled module on it is configured and run.


# API
If you don't have api yet, go to [Get API](https://github.com/MiloszBratkowski/GlobalAPITB/wiki/Get-API).

Get module:

`GlobalNetwork module = api.getGlobalNetworkModule();`

***
API module methods:
| Method              | Returning value| Description                                                    |
|---------------------|----------------|----------------------------------------------------------------|  
| module.getSender()  | SenderModule   |  Get sender instance, it sends datas to other servers.         |
| module.getReceiver()| ReceiverModule | Get receiver instance, it gets sent datas from other servers.  |  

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


