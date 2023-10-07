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


## API
if you don't have api yet, go to (Get API)[https://github.com/MiloszBratkowski/GlobalAPITB/wiki/Get-API].

***
API module methods:
| Method           | Returning value| Description                                                    |
|------------------|----------------|----------------------------------------------------------------|
| api.getReceiver()| ServerReceiver | Get receiver instance, it gets sent datas from other servers.  |    
| api.getSender()  | ServerSender   |  Get sender instance, it sends datas to other servers.         |
***