# Global Variables
These can easily be replaced (preferably with a text app like Notepad++). Mainly for base mode settings and placeholders

- `reviveRadius` - **The radius in which players can be revived** - `Default: 5`
- `requireInteract` - **Require the Interact button for reviving, when set to false, revive will begin if players are in the radius** - `Default: True`
- `downedTimer` - **The amount of time (in Seconds) it takes until the players revive will expire when downed** - `Default: 20`
- `revivedTimer` - **The amount of time (in Seconds) it takes to revive the downed player** - `Default: 2`
- `revivableTeam` - **What team will be affected by the entire Revive System** - `Default: All Teams`
- `canSpeedDowned` - **Whether or not the player can speed up the downed timer** - `Default: True`
- `payloadLocation` - **The payload location, this is required to push downed players away from the payload/push bot to prevent long Overtimes (You can blame Blizzard)**
- `enableNotifiers` - **Whether or not to show the Big Messages to display who is downed, got revived, or their revive has expired** - `Default: True`
- `allowEmotes` - **Whether or not to force the player to communicate when they are downed, revived, or revive expired** - `Default: True`
- `enableCrawling` - **Whether or not if players are able to crawl while downed, if disabled the player will be knocked down instead** - `Default: True`
- `enableRespawnWhileDowned` - **Whether or not if players can instantly respawn while they are downed, enables when the timer reached half way** - `Default: True`
- `hideDownedFromEnemies` - **Whether or not to make downed teammates go invisible towards enemies** - `Default: False`
- `respawnPlayersIfTeamIsDowned` - **Whether or not if the entire team is downed or dead, itll respawn everyone** - `Default: True`
- `downedEnabledDuringPreMatch` - **Whether or not if the Revive System functions during Waiting for Players, Setup and Skirmish** - `Default: True`
- `canDamageDownedPlayers` - **Whether or not downed players can be damaged** - `Default: True`
- `enableSpectatingWhenDowned` - **Whether or not to allow downed players to spectate their teammates** - `Default: False`

# Player Variables
These are important as it helps the system function the way it needs to be. Its recommended to not remove any of these. Unless you know what you're doing.

- `isDown` - **If the player is downed** - `Boolean: True/False`
- `beingRevived` - **If the downed player is being revived** - `Boolean: True/False`
- `revivee` - **The name of the player being revived** - `Reference: Player`
- `lastLocation` - **The players last location, this is used for if players fall into a death trigger or on the objective** - `Vector: Location`
- `downExpireTimer` - **The amount of time a player has left while they are downed before they die** - `Number: Float`
- `reviveTimer` - **The amount of time the reviver has left to revive the downed teammate** - `Number: Float`
- `killer` - **The killer, this is only saved when the player is downed and is for the Kill block when the downed timer runs out** - `Reference: Player`
- `spectatingIndex` - **The index in an array that thats part of the Spectator system. The array is Sorted with the players team with the Value Rank making the player at the start (to ensure the player spectating themself when they first are downed** - `Number: Integer`