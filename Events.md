# Events

An event composed by:
* `on`: when trigger the event
* `trigger`: what do the event
* `target`: for who
* `params`: additionnals information, not needed by every event

You have 3 way to create an event:
* `addObjectiveEvent`: Event link to an objective
* `addTeamEvent`: Event link to a team
* `addEvent`: Global event

# On

## partyStarted

Usualy used to display message or create vehicle on party start

## collect

Triggered when the linked objective is collected by a player

## complete

Triggered when the linked objective is complete by a player

## destroy

Triggered when a linked objective is destroyed, used for vehicles and peds

## haveScore

Triggered when a team or a player have a specified score

params:
* `value`: amount of score

## kill

Triggered when a player kill someone

## killed

Triggered when a player is killed

## killFriend

Triggered when a player is killed by a team mate

## allTeamDead

Triggered when all team dead

## holding

Triggered every secondes when a team hold a area objective

# Trigger

## win

Set the target as winner

possible targets:
* Team identifier
* player

## lose 

Set the target as loser

possible targets:
* Team identifier
* player

## addScore

Add score to the target, can be negative

possible targets:
* Team identifier
* player

params:
* `value`: score to add

## resetObjective

Reset objective

params:
* `identifier`: objective identifier

## createObjective

Same as `resetObjective`

## enableObjective

Enable objective

params:
* `identifier`: objective identifier

##  disableObjective

Disable objective

params:
* `identifier`: objective identifier

## kill

Kill the target

possible targets:
* Team identifier
* player

## createVehicle

Create a vehicle

params:
* `model`: vehicle model
* `pos`: position (x, y, z, heading)

## changeClass

Change the target class

possible targets:
* player

params:
* `class`: class name (in map file)

## revive

Revive the target

possible targets:
* Team Identifier
* player

## respawn

Respawn the target

possible targets:
* Team Identifier
* player

## setRule

set a game config

possible targets:
* Team Identifier
* player
* server
* any

params: 
* `name`: config name
* `value`: config value

## setWanted

set a wanted level

possible targets:
* Team Identifier
* player

params:
* `level`: wanted level

## displayMessage

Display a message on top of screen, usally used to give objective information

possible targets:
* Team Identifier
* player
* any

params:
* `text`: text to display
* `time`: display duration

## notification

Send a notification

possible targets:
* Team Identifier
* player 
* any

params:
* `text`: text to notify