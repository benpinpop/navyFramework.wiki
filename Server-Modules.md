# overheadFramework

This module handles the overhead for all players. Provided below are a list of functions and what they return, with uses. 

## overheadFramework.Run()

Is ran when the server is started. Attempting to run this function will create another set of playerAdded connections which could lead to lag and issues, as it will add another overhead to every single user. This is only to be handled by the main framework script named Run.

## overheadFramework.fetchDivisions( player (Player) )

Returns a table of group emblems of the divisions that they are in based off of the list in the overheadUi constants module.

## overheadFramework.getOverheadInfo( player (Player) )

Returns a saved array with two entries, "groupRank" and "divisions" or creates one, then returns one, saving it into a table within the module. The divisions entry is the result of the .fetchDivisions(player) function, and the groupRank entry is an uppercase version of their rank.

## overheadFramework.addOverhead( player (Player), character (Character) )

Adds an overhead to the user provided. 