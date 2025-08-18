Setting up a configuration for a script is important for people to be able to edit settings for your script. It's the bread and butter for your little mini-plugin ~~for everyone who doesn't want to create an actual plugin you gremlins~~.

First things first, you need to have a metadata setup for your script. This goes at the very beginning of it all
```lua
--[=====[
[[SND Metadata]]
author: Ice
version: 1.0.0
description: "Just a funny little script for testing shit"

configs:
  stringConfig:
    default: Custom Default
    description: A general copy/paste of a string configuration for you to use
  inputInt:
    default: 1
    description: A funny little input for ints, you don't need min/max if you don't want it, it's just there for limits you can set.
    min: 0
    max: 100
  inputFloat/Double:
    default: 1.0
    description: I want to float away, I wanna beeee a decimal 
    min: 0.0
    max: 6.9
  boolInput:
    default: true
    description: "I'm just a fancy little checkmark"
  jobDropdownList:
    description: Class selection dropdown
    type: list
    choices: ["Culinarian", "Alchemist", "Carpenter"]
    is_choice: true
  jobInputList:
    description: input what jobs you would like to do  |  
                 Press enter to add entries to the list
    type: list
    choices: []

[[End Metadata]]
--]=====]

textInput = Config.Get("stringConfig")
intInput  = Config.Get("inputInt")
floatInput = Config.Get("inputFloat/Double")
class     = Config.Get("jobDropdownList")
options   = Config.Get("jobInputList")

Dalamud.Log(textInput)
Dalamud.Log(intInput)
Dalamud.Log(floatInput)
Dalamud.Log(class)
Dalamud.Log (options[0])
```

Lets break it down slightly.
`author`, `version`, `description`, and `plugin dependencies` can all be setup within the settings.  

`configs:` are the bread and butter of it all. It lets you setup all the variables that you want to setup for your script, and throw it right in their face so they can see what all they need to edit.  

-> `Config Name`: What's the name of this config? Give it something useful so people know what exactly it's for.   
-> `default`: what's the default variable here? If it's a number, give it a number. If it's a string, give it a name, bool? True/false   

Here's a couple of default templates you can use for a quick copy/paste into your thing:  
### String
```lua
  stringConfig:
    default: Custom Default
    description: A general copy/paste of a string configuration for you to use
```
<img width="473" height="71" alt="image" src="https://github.com/user-attachments/assets/e789f6b3-596f-4136-bc01-52709b27bfc5" />

### Int, Float, and Double Inputs
```lua
  inputInt:
    default: 1
    description: A funny little input for ints, you don't need min/max if you don't want it, it's just there for limits you can set.
    min: 0
    max: 100
```
<img width="747" height="76" alt="image" src="https://github.com/user-attachments/assets/091d1264-c7f9-4a77-bcf4-b6a6239906ad" />

```lua
  inputFloat/Double:
    default: 1.0
    description: I want to float away, I wanna beeee a decimal 
    min: 0.0
    max: 6.9
```
<img width="426" height="75" alt="image" src="https://github.com/user-attachments/assets/c32a9b66-c55a-48d8-8cda-d95a2508d11e" />

### Bool
```lua
  boolInput:
    default: true
    description: "I'm just a fancy little checkmark"
```
<img width="279" height="76" alt="image" src="https://github.com/user-attachments/assets/b5ada697-8915-472b-904b-9d4f7f76a198" />


### Dropdown | List Inputs  
These are special in the sense that `type` and `is_choice` are important here for two reasons.   
-> `type` defines it to be a list, and it required for it to function in either form.  
-> `is_choice` is a bool that lets you either  
  -> lets you define a pre-set list of options that someone can choose from
  -> let users input multiple items into  
Both have their use cases. 

```lua
  jobDropdownList:
    description: Class selection dropdown
    type: list
    choices: ["Culinarian", "Alchemist", "Carpenter"]
    is_choice: true
```
<img width="285" height="143" alt="image" src="https://github.com/user-attachments/assets/cf1f1f62-2a0e-42e8-ab8b-84237131447c" />


### List Input
```lua
  jobInputList:
    description: input what jobs you would like to do  |  
                 Press enter to add entries to the list
    type: list
    choices: []
```
<img width="555" height="162" alt="image" src="https://github.com/user-attachments/assets/8175bf92-2d15-4ffe-a8a3-17369fbfe388" />

## Grabbing values from the user inputs:
Grabbing the variable that the user inputted is simple. All you need to do is assign it to a variable of your choosing, and use `Config.Get("jobInputList")`. **Make sure that the config you're grabbing from matches exactly**.  
List can just be quickly assigned and can be found using basic lua functions of sorting through the list if you're either iterating them, or sorting through them. 

```lua
textInput = Config.Get("stringConfig")
intInput  = Config.Get("inputInt")
floatInput = Config.Get("inputFloat/Double")
class     = Config.Get("jobDropdownList")
options   = Config.Get("jobInputList")
```