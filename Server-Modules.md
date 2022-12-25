# **Server Modules**

As the structure goes, there are modules within the server, run by a single script called Run. This script loops through all modules, requiring them and triggering the .Run() function. This initalizes all modules. Pretty self explanatory. 


## overheadFramework

This module handles the overhead for all players. Provided below are a list of functions and what they return, with uses. 

### .Run()

Initializes the script.

### .fetchDivisions( player (Player) )

Returns a table of group emblems of the divisions that they are in based off of the list in the overheadUi constants module.

### .getOverheadInfo( player (Player) )

Returns a saved array with two entries, "groupRank" and "divisions" or creates one, then returns one, saving it into a table within the module. The divisions entry is the result of the .fetchDivisions(player) function, and the groupRank entry is an uppercase version of their rank.

### .addOverhead( player (Player), character (Character) )

Adds an overhead to the user provided. 