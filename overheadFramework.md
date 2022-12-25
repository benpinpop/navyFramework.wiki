# Functions

List of all overheadFramework functions and what they return, some provide examples of code usage.

## .fetchDivisions( player (Player) )

Returns a table of group emblems of the divisions that they are in based off of the list in the overheadUi constants module.

## module.getOverheadInfo( player (Player) )

Returns a saved array with two entries, "groupRank" and "divisions" or creates one, then returns one, saving it into a table within the module. The divisions entry is the result of the .fetchDivisions(player) function, and the groupRank entry is an uppercase version of their rank.

