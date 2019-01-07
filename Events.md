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

##