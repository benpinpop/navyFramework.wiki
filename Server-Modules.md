As the structure goes, there are modules within the server, run by a single script called Run. This script loops through all modules, requiring them and triggering the .Run() function. This initalizes all modules. Pretty self explanatory. 


## overheadFramework

This module handles the overhead for all players. Provided below are a list of functions and what they return, with uses. 

### .Run()

Initializes the script.

### .addOverhead( player (Player), character (Character) )

Adds an overhead to the user provided. This is the default function ran when the player.CharacterAdded event is fired.

### .fetchDivisions( player (Player) )

Returns a table of group emblems of the divisions that they are in based off of the list in the overheadUi constants module.

### .getOverheadInfo( player (Player) )

Returns a saved array with two entries, "groupRank" and "divisions" or creates one, then returns one, saving it into a table within the module. The divisions entry is the result of the .fetchDivisions(player) function, and the groupRank entry is an uppercase version of their rank.

### .checkChatConnection( player (Player) )

Internal function that checks whether the user is on an approved command team, and then creates a message connection if so. If a connection is already created then another one is not created. 

### .findOverhead( player (Player))

Returns the overhead of the player instance. (If it exists)

```lua
print("yes")
```

### .findPlayer( message (String))

Returns a player instance from a partial string. (Not case sensitive)

### .addStatus( player (Player), statusType (string))

Adds an image icon to the list on the target player's overhead. If an instance with the same name already exists, it will return the function before adding the icon.

### .removeStatuses(player (Player)

Removes all instances within the user's overhead icons that are imageLabels


## leaderstatsHandler

This script handles the leaderstats. There are no external functions for you to use or modify statistics. It is done completely internally. 

### .Run()

Initializes the script.


## autoTeamHandler

This script handles the auto teaming. There are no external functions for you to use or modify statistics. It is done completely internally. 

### .Run()

Initializes the script.

