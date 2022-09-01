GameLibrary has its own Team system.
It's divided into 2 classes: `Team` and `TeamManager`.

# Create a team

To create a team, you have two options: create a new instance of `Team` or create the new instance with `TeamManager`.

The main difference between these options are if the team is registered or not.
- With `TeamManager`, the team is registered
- With `Team`, the team is not registered

But you can register or unregister a team with the methods `TeamManager::registerTeam(team)` and `TeamManager::unregisterTeam(team)`.

## `new Team()`

To create a team, you must use the constructor of the class `Team`.
- `name`: name of the team
- `prefix`: prefix of the team (e.g.: STK for Stonks)
- `color`: color of the team (in the GameLibrary it's used to color the prefix)

This team is not registered but you can register it by using the method `TeamManager::registerTeam(team)`.
- `team`: team to register

## `TeamManager.createTeam()`

To create a team, you must use the method `createTeam(name, prefix, color)` of the TeamManager.
The parameters are the same as the previous method (`new Team()`).

This team is registered but you can register it by using the method `TeamManager::unregisterTeam(team)`
- `team`: team to register

# Useful methods

## Team's methods

- `Team::generateChatPrefix()` - Generate the chat prefix
- `Team::addPlayer(player)` - Add a player to the team (`player`: player to add)
- `Team::addPlayers(players)` - Add players to the team (`players`: players to add)
- `Team::removePlayer(player)` - Remove a player from the team (`player`: player to remove)
- `Team::hasPlayer(player)` - Check if a player is in the team (`player`: player to check)

## TeamManager's methods

- `TeamManager::saveTeam(team)` - Save a team inside the config (`team`: team to save)
- `TeamManager::loadTeams(registerIt)` - Load every team from the config (`registerIt`: if true, register every team)
- `TeamManager::isRegistered(team)` - Check if a team is registered (`team`: team to check)
- `TeamManager::hasTeam(player)` - Check if a player has a team (`player`: player to check)
- `TeamManager::getTeam(name|uuid|player)` - Get the team with the name or uuid or player (`name|uuid|player`: obvious)
- `TeamManager::getTeams()` - Get every teams registered