First of all, getting API:

`GlobalAPITBManager api = GlobalAPITB.getAPI();`
***
API methods:
| Method                     | Returning value     | Description                                                                      |
|----------------------------|---------------------|----------------------------------------------------------------------------------|
| api.isModuleEnabled(Module)    | Boolean   | Check if module is enabled.   |    
| api.getGlobalNetworkModule() | GlobalNetwork |  Get GlobalNetwork module.  |
| api.getServerFunctionsModule()   | ServerFunctions   | Get ServerFunctions module. |
| api.getTextFormatterModule()   | TextFormatter   | Get TextFormatter module.          |
| api.getAllModules()    | List<String>   | List of all modules with them labels eg. "global_network".          |     
***
To use module you have to get it instance, eg.:

`GlobalNetwork globalNetwork = api.getGlobalNetworkModule();`

Modules methods are explained on module page. If module isn't exists or isn't enabled, this method return null.
***
To check if module is enabled use first method with enum of module, eg.:

`boolean enabled = api.isModuleEnabled(Module.GLOBAL_NETWORK);`
***
To get all enabled modules as String List use:

`List<String> list = api.getAllModules();`


