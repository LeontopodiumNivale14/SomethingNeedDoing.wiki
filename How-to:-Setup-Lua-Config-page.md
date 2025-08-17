Setting up a configuration for a script is important for people to be able to edit settings for your script. It's the bread and butter for your little mini-plugin ~~for everyone who doesn't want to create an actual plugin you gremlins~~.

First things first, you need to have a metadata setup for your script. This goes at the very beginning of it all
```lua
--[=====[
[[SND Metadata]]
author: Lenopis
version: 1.0.0
description: Demo/Example Script
plugin_dependencies:
- Artisan
- vnavmesh
configs:
  StartClass:
    default: Culinarian
    description: Select the crafting class to use for turn-ins and crafting tasks.
  ArtisanListId:
    default: 1
    description: Id of Artisan list for crafting all the intermediate materials (eg black star, claro walnut lumber, etc.).
    type: int
  Retainers:
    default: true
    description: Automatically interact with retainers for ventures.
    type: bool

[[End Metadata]]
--]=====]
```

Lets break it down slightly.
`author`, `version`, `description`, and `plugin dependencies` can all be setup within the settings.  
`configs:` are the bread and butter of it all. It lets you setup all the variables that you want to setup for your script, and throw it right in their face so they can see what all they need to edit.  
The way it's structured is:
```lua
  Config Name
    default: variable input here
    description: here you input the description
    type: bool, int, string, ect
    required: true/false
```

-> `Config Name`: What's the name of this config? Give it something useful so people know what exactly it's for. 
-> `default`: what's the default variable here? If it's a number, give it a number. If it's a string, give it a name, bool? True/false  
-> `type`: 

```lua
CrafterClass                = Config.Get("CrafterClass")
ScripColor                  = Config.Get("ScripColor")
ArtisanListId               = Config.Get("ArtisanListId")
ItemToBuy                   = Config.Get("ItemToBuy")
HomeCommand                 = Config.Get("HomeCommand")
HubCity                     = Config.Get("HubCity")

Potion                      = Config.Get("Potion")

Retainers                   = Config.Get("Retainers")
GrandCompanyTurnIn          = Config.Get("GrandCompanyTurnIn")
MinInventoryFreeSlots       = Config.Get("MinInventoryFreeSlots")
```