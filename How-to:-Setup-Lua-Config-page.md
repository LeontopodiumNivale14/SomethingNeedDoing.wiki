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
    type: bool, list, ect
    min: 
    max: 
```

-> `Config Name`: What's the name of this config? Give it something useful so people know what exactly it's for. 
-> `default`: what's the default variable here? If it's a number, give it a number. If it's a string, give it a name, bool? True/false  
   This isn't required for everything except bool/dropdown list
-> `type`: What type is it? It lets you restrict it to the proper variable so nobody tries to throw a string of text to a number. Or even be able to make a true/false checkbox. It's not required by default (or not suppose to be). You can leave this blank if you don't care about adding restrictions, but for list and bool it is to make use of those functions
-> `min` & `max`: With numbers, limit how big/small they can input. The floor and sky is your limit, but also makes it to where users can't input something that is beyond the scope of what your code will allow. (For example, preventing negative numbers, or limiting an amount per loop)
  Note: You need a a type set for `int`, `float`, or `double` for these to be valid. 

Here's a couple of default templates you can use for a quick copy/paste into your thing:
### String
```lua
  StringConfig:
    default: Custom Default
    description: A general copy/paste of a string configuration for you to use
```
<img width="473" height="71" alt="image" src="https://github.com/user-attachments/assets/e789f6b3-596f-4136-bc01-52709b27bfc5" />

### Int, Float, and Double Inputs
```lua
  inputInt:
    default: 1
    description: A funny little input for ints, you don't need min/max if you don't want it, it's just there for limits you can set.
    type: int  -- The following isn't necessary if you don't want to set a min/max
    min: 0
    max: 100
```

```lua
  inputFloat:
    default: 1.0
    description: I want to float away, I wanna beeee a decimal 
    type: float
    min: 0.0
    max: 6.9 -- nice
```

```lua
  inputDouble:
    default: 12.0
    description: Double double this this...
    type: double
    min: 0.0
    max: 5.0
```

### Dropdown List
Editors note: currently broken (does not grab the current dropdown at this time)
```lua
  JobSelection:
    description: Select your preferred job role
    type: list
    choices: ["Culinarian", "Alchemist", "Carpenter"]
    is_choice: true
```

### List Input
```lua
  jobInputList:
    description: input what jobs you would like to do  |  
                 Press enter to add entries to the list
    type: list
    choices: []
```