# Global
Where all the Global Variables are defined + Disable ingame scoring if TDM is detected

**Condition**
- None

# Init Player
Variables, Effects, and HUD elements are defined

**Condition**
- None

# Is Dead
The functionality that puts a player in the downed state or removes the state if the player is dead while downed

**Condition**
- Check if players team matches the `Revive Team`
- Check if the Game is in Progress if `downedEnabledDuringPreMatch` is set to _true_

# Revive Downed Player
The functionality that allows other players revive the downed player

**Condition**
- Players `isDown` is false
- If the player is within the radius of a downed player
- Players `beingRevived` is false
- If the player is not dead
- If the player is holding down interact if`requireInteract` is _enabled_

# Respawn if able to
Allows the downed player to respawn if they are able to

**Condition**
- If `enableRespawnWhileDowned` is _true_
- If the player is down
- If players `beingRevive` is _false_
- If the player is holding the _Reload_ button
- If the `downedTimer` divided by 2 is greater than the players `downExpireTimer`

# On Ground Location
Repeatedly sets the players `lastLocation` variable

**Condition**
- If the player is on the ground
- If the player is not on the Objective
- If the player is not on the wall
- If the player is not on the air

# Everyone on a Team is Downed
Kills the entire team of the player if their entire team is downed or dead, thus removing the downed state and instantly respawning them

**Condition**
- Checks if all of the players team has either `isDown` set to _true_ or is dead
- Check if `respawnPlayersTeamIfTeamIsDowned` is _enabled_

# Revive Downed Player Cancel
Cancels the revive if the player leaves the radius and lets go of interact

**Condition**
- Check if the players `isDown` is _false_
- Checks if the player leaves the `revivee`'s radius
- Check if the player lets go of the Interact button if `requireInteract` is _true_

# Downed Timer
The function that counts down the downed timer whenever the player is downed, if it reaches zero, the downed player dies

**Condition**
- Check the players `isDown` if its _true_
- Check if the player is `beingRevived`

# Objective Complete
Removes any players downed state at the start of every round

**Condition**
- If game is in Setup

# Spectating - Next
Go to the next player while spectating

**Condition**
- If the player is holding _Primary Fire_ button
- If the player `isDowned`
- If `enableSpectatingWhenDowned` is set to _true_

# Spectating - Prev
Go to the previous player while spectating

**Condition**
- If the player is holding _Secondary Fire_ button
- If the player `isDowned`
- If `enableSpectatingWhenDowned` is set to _true_

# Push Players Away from Payload if Downed
Constantly detects if the player is near the payload and pushes them away to prevent overtime

**Condition**
- If the distance between the player and the `payloadLocation` is less than or equal to _10_
- Check if the player `isDown`
- Check if the gamemode is _Escort, Hybrid, or Push_

# Loop Payload Location (blame Blizz for this one)
Constantly sets the payloadLocation to the Payloads position, this is a workaround because of a bug in Workshop preventing Payloads Position from properly showing up

**Condition**
- None