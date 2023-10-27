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
| module.getInteractiveMessage() | InteractiveMessage| Get instance of interactive message maker  |  

***
### ColorFormatter 

Get submodule:\
`ColorFormatter colorFormatter = module.getColorFormatter();`

Methods : 
| Method                    | Returning value| Description                                             |
|---------------------------|----------------|---------------------------------------------------------| 
| colorFormatter.hexToColor(String) | String| Replace hex codes to standard color codes.   |   
| colorFormatter.addColors(String) | String| Generate Bukkit colored text by color codes.  |  
| colorFormatter.removeAllColors(String) | String| Remove all colors from text.   |  
| colorFormatter.getColor(String) | Color| Get Java Color by color name.   | 

\
To change a message that contains hexadecimal color formatting to color character formatting, use the `hexToColor(String)` function. As a String argument, provide the message to format.
Example:
```
GlobalAPITBManager api = GlobalAPITB.getAPI();

TextFormatter module = api.getTextFormatterModule();

ColorFormatter colorFormatter = module.getColorFormatter();

String message = "&#FFAA00GOLDEN APPLE &#555555[NORMAL]";
String formatted = colorFormatter.hexToColor(message); //Output: §6GOLDEN APPLE §8[NORMAL]
```
\
\
If you want to color a message that is written in both hexadecimal style and color character mode, use `addColors(String)`. This function converts the hex to a color character and then colors the message. As color character use & (AND). Example:
```
GlobalAPITBManager api = GlobalAPITB.getAPI();

TextFormatter module = api.getTextFormatterModule();

ColorFormatter colorFormatter = module.getColorFormatter();

String message = "&#55FFFFThis message &5is colored &#AAAAAAby different &1coloring &etypes.";
String colored = colorFormatter.addColors(message);
```
Output: \
![Colored message](https://github.com/MiloszBratkowski/GlobalAPITB/blob/master/src/main/resources/colored.PNG)

\
\
To remove all color formatting and return only text, use `removeAllColors(String)`. Example:
```
GlobalAPITBManager api = GlobalAPITB.getAPI();

TextFormatter module = api.getTextFormatterModule();

ColorFormatter colorFormatter = module.getColorFormatter();

String message = "&#55FFFFThis message &5is colored &#AAAAAAby different &1coloring &etypes.";
String colored = colorFormatter.addColors(message);
        
String rawMessage = colorFormatter.removeAllColors(colored);
```
Output: \
![RAW message](https://github.com/MiloszBratkowski/GlobalAPITB/blob/master/src/main/resources/raw.PNG)

\
\
To get Java Color by color name use `getColor(String)`. Example:
```
GlobalAPITBManager api = GlobalAPITB.getAPI();

TextFormatter module = api.getTextFormatterModule();

ColorFormatter colorFormatter = module.getColorFormatter();
        
Color color = colorFormatter.getColor("red");
```

***
### InteractiveMessage

Get submodule:\
`InteractiveMessage interactiveMessage = module.getInteractiveMessage();`

Methods : 
| Method                    | Returning value| Description                                             |
|---------------------------|----------------|---------------------------------------------------------| 
| interactiveMessage.transformMessage(String, char) | TextComponent| Transform coded message (description below) to TextComponent   |   
| interactiveMessage.clearMessage(String, char) | String| Clear coded message to standard text without hover, clicable elements etc.  |  
| interactiveMessage.sendMessage(CommandSender, String) | void| Transform coded message (if Spigot version is less than 1.12, clear message to standard text) and send it to CommandSender.  |  

\
To transform coded message to TextComponent (it can be send by `p.spigot().sendMessage()`), firstly code the message by the instruction below and use `transformMessage(String, char)` function. As a String argument, provide the coded message. As a char argument use character used to structure designation, if char isn't definied, function uses default character `%`.

Coding message structure:
All structures are between used char designation and `{`, `}`, ex. : `%{ ... }%`
In structure you can add: 
 * text:"something" - message displayed on chat
 * hover:"text:something" - display message above, after hover on text
 * click:"run:/command" - run /command after click on text
 * click:"suggest:/command" - suggest /command in command line after click on text
 * click:"url:www.site.pl" - open url after click on text

To separate individual structure elements, use `|`, ex. `%{text:"JOIN MY DISCORD"|hover:"text:GOOD DECISION :D"|click:"run:/discord"}%`.

Example:
```
GlobalAPITBManager api = GlobalAPITB.getAPI();

TextFormatter module = api.getTextFormatterModule();

InteractiveMessage interactiveMessage = module.getInteractiveMessage();
        
TextComponent component = interactiveMessage.transformMessage("%{text:\"JOIN MY DISCORD\"|hover:\"text:GOOD DECISION :D\"|click:\"run:/discord\"}%");
```

To automatically adapt the message to the Minecraft version (checks whether spigot accepts interactive messages, if it doesn't send plain text) and send it to players, use `sendMessage(CommandSender, String)`.

Example (with ColorFormatter :D):
```
GlobalAPITBManager api = GlobalAPITB.getAPI();

TextFormatter module = api.getTextFormatterModule();

InteractiveMessage interactiveMessage = module.getInteractiveMessage();
ColorFormatter colorFormatter = module.getColorFormatter();

String mainMessage = colorFormatter.addColors("&bJOIN MY DISCORD!");
String hoverMessage = colorFormatter.addColors("&eDon't be a &6DUCK, &ego!");

String coded = "%{text:\""+mainMessage+"\"|hover:\"text:"+hoverMessage+"\"|click:\"run:/discord\"}%";

interactiveMessage.sendMessage(player, coded);
```

Result in console: \
![console result](https://github.com/MiloszBratkowski/GlobalAPITB/blob/master/src/main/resources/console.PNG) \

Result in minecraft 1.9: \
![minecraft 1.9](https://github.com/MiloszBratkowski/GlobalAPITB/blob/master/src/main/resources/on19.png) \

Result in minecraft 1.12.2: \
![minecraft 1.12.2](https://github.com/MiloszBratkowski/GlobalAPITB/blob/master/src/main/resources/on12fix.png) \

