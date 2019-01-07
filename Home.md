# Infinity Documentation


## Map Configs

Here you have all config available for Infinity Party

## __resource.lua

In this file, you need to specify the `resource_type` with `infinity = true` and the map name:

```lua
resource_type 'map' { gameTypes = { infinity = true }, name = "My map name" }
```

And add the map file with `map`: 

```lua
map 'map.lua'
```

## Map file

This map contain all config of a party, everything is structured in the same way

```lua
function string object
```
* function: the config
* string: usually an identifier or the target
* object: options

example:
```lua
addTeam 'police' { name = 'Police', minPlayer = 1, maxPlayer = 16 }
```

# addTeam
Add a team, you need min 1 Team, but there's no limit. So, you can have 500 Teams if you want.

```lua
addTeam Identifier { name, minPlayer, maxPlayer }
```

* Identifier: unique identifier for the team
* name: Display name
* minPlayer: min player for the team to start a party, default: 1
* maxPlayer: max player for the team, default: 0, 0 is ignore by infinity 

example:
```lua
addTeam 'police' { name = 'Police', minPlayer = 1, maxPlayer = 16 }
```