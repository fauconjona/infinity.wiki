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

# Map file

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

## addLobby
Set the lobby, needed on every map

```lua
addLobby Model { x, y, z }
```

* Model: lobby model, default: 'mp_m_freemode_01'
* x: pos X
* y: pos Y
* z: pos Z

example:
```lua
addLobby 'mp_m_freemode_01' { x = -802.311, y = 175.056, z = 72.8446 }
```

## addTeam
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

## addTeamHeadQuarter
Add a HQ for the specified team, only a lobby before the party

```lua
addTeamHeadQuarter Identifier { x, y, z, radius }
```

* Identifier: team identifier
* x: pos X
* y: pos Y
* z: pos Z
* radius: Area around the pos to spawn

example:
```lua
addTeamHeadQuarter 'police' { x = -970.25, y = -3002.77, z = 13.95, radius = 5.0 }
```

## addTeamSpawn
Add a spawn for the specified team

```lua
addTeamSpawn Identifier { x, y, z, radius }
```

* Identifier: team identifier
* x: pos X
* y: pos Y
* z: pos Z
* radius: Area around the pos to spawn

example:
```lua
addTeamSpawn 'police' { x = 446.12, y = -1020.91, z = 28.5, radius = 5.0 }
```

## addObjective 
Add an objective

```lua
addObjective Identifier { x, y, z, heading, type, model, showBlip, disabled, team}
```

* Identifier: unique identifier for the objective
* x: pos X
* y: pos Y
* z: pos Z
* heading: heading for the spawned object/vehicle/ped
* type: Objective type, can be 'object', 'vehicle', 'area', 'ped'
* model: Object/vehicle/ped model
* showBlip: show blip or not
* disabled (optional): disabled the objective (can be enable with an event)
* team (optional): can create the objective only for a team, default: `null`

example:
```lua
addObjective 'bank' { x = 255.59, y = 224.6, z = 100.88, heading = 252.2, type = 'object', model = "prop_anim_cash_pile_02", showBlip = true }
```

## addObjectiveCollect
Specified how to collect the objective

```lua
addObjectiveCollect Identifier { action, range, params }
```

* Identifier: objective identifier
* action: can be: 'auto', 'timer', 'capture' 
* range: Distance from the objective pos to collect
* params: 
    * `auto`: no params
    * `timer`: 
        * `time`: time in secondes
    * `capture`: 
        * `count`: count needed to capture
        * `countPerPlayer`: how many count per player per secondes 

example:
```lua
addObjectiveCollect 'bank' { action = 'timer', range = 1.5, params = { time = 60 } }
```

## addObjectiveMarker 
Add marker for the objective

```lua
addObjectiveMarker Identifier { type, scale , color = { red, green, blue } }
```

* Identifier: objective identifier
* type: marker type 
* scale: marker scale
* color: RGB color

example:
```lua
addObjectiveMarker 'bank' { type = 1, scale = 3.0, color = { red = 0, green = 0, blue = 200 } }
```

## addObjectiveDestination
Add a destination for the objective

```lua
addObjectiveDestination Identifier { objective, x, y, z }
```

* Identifier: team identifier
* objective: objective identfier
* x: pos X
* y: pos Y
* z: pos Z

example:
```lua
addObjectiveDestination 'robbers' { objective = "bank", x = 3628.71, y = 3758.22, z = 27.4  }
```

## addObjectiveDestinationMarker
Add a marker for objective destinations

```lua
addObjectiveDestinationMarker Identifer { type, scale, color = { red, green, blue } }
```

* Identifier: objective identifier
* type: marker type 
* scale: marker scale
* color: RGB color

example:
```lua
addObjectiveDestinationMarker 'bank' { type = 1, scale = 6.0, color = { red = 0, green = 150, blue = 0 } }
```

## addObjectiveEvent
Add an event for objective

```lua
addObjectiveEvent Identifier { on, trigger, target }
```

* Identifier: objective identifier
* on: [On](https://github.com/fauconjona/infinity/wiki/Events#On)
* trigger: [Trigger](https://github.com/fauconjona/infinity/wiki/Events#Trigger)
* target: [Trigger](https://github.com/fauconjona/infinity/wiki/Events#Trigger)
* params: [Trigger](https://github.com/fauconjona/infinity/wiki/Events#Trigger)

example:
```lua
addObjectiveEvent 'bank' { on = 'collect', trigger = 'win', target = 'police' }
```

## addTeamEvent
Add an event for team

```lua
addTeamEvent Identifier { on, trigger }
```

* Identifier: team identifier
* on: [On](https://github.com/fauconjona/infinity/wiki/Events#On)
* trigger: [Trigger](https://github.com/fauconjona/infinity/wiki/Events#Trigger)
* params: [Trigger](https://github.com/fauconjona/infinity/wiki/Events#Trigger)

example:
```lua
addTeamEvent 'police' { on = 'allTeamDead', trigger = 'lose' }
```

## addEvent
Add a global event

```lua
addEvent Target { on, trigger, params }
```

* Target: [Trigger](https://github.com/fauconjona/infinity/wiki/Events#Trigger)
* on: [On](https://github.com/fauconjona/infinity/wiki/Events#On)
* trigger: [Trigger](https://github.com/fauconjona/infinity/wiki/Events#Trigger)
* params: [Trigger](https://github.com/fauconjona/infinity/wiki/Events#Trigger)

example:
```lua
addEvent 'any' { on = "partyStarted", trigger = 'createVehicle', params = { model = 'Police3', pos = { x = 435.37, y = -1015.37, z = 28.76, heading = 80 } }  }
```

## setGameConfig
Set a game config

```lua
setGameConfig Config { value }
```

* Config: [configs](https://github.com/fauconjona/infinity/wiki/Game-configs)
* value: [configs](https://github.com/fauconjona/infinity/wiki/Game-configs)

example:
```lua
setGameConfig 'minPlayer' { value = 2 }
```

## addTeamRule
Set a game config for a team

```lua
addTeamRule Identifier { name, value }
```

* Identifier: team identifier
* name: [configs](https://github.com/fauconjona/infinity/wiki/Game-configs)
* value (optional): [configs](https://github.com/fauconjona/infinity/wiki/Game-configs)

example:
```lua
addTeamRule 'police' { name = 'disableWanted' }
```