*This page is for Minecraft [console commands](https://minecraft.wiki/w/Commands) introduced by Worldsinger. Not to be confused with [Commands](https://coppermind.net/wiki/Command) in the Cosmere.*

All commands require admin permissions to run.

## `/worldhop`

Used to teleport between different planets (currently only Lumar and the Overworld). The player
always teleports to the global world spawn for that world.

* `/worldhop`: Displays the worldhop dialog.
* `/worldhop <planet>`: Teleports directly to that planet.

## `/resetorigin`

Used to reset a player's planet of origin, allowing them to choose a new world the next time they log in.
This is a soft reset that does not reset any other player data. You can also delete the player's entry
in the `playerdata` folder to fully reset them.

* `/resetorigin <targets>`: Resets the origin of the target player(s).


## `/seethe`

Used to modify the seethe timer on Lumar, which can start or stop stillings. Has no effect on other worlds.

* `/seethe`: Gets the current seethe state and remaining duration until it changes.
* `/seethe on [<duration>]`: Turns the seethe on, causing spores to act like a liquid when fluidized. If no duration is provided, uses a random natural value.
* `/seethe off [<duration>]`: Turns the seethe off, causing spores to act like a solid even when fluidized. If no duration is provided, uses a random natural value.

## `/spore`

Spawns a spore particle cloud which can apply spore effects to those within its area.

* `/spore <spore_type> <pos> <horizontal_radius> <height> <size> <count>`

Properties

* `spore_type`: The type of spore that the particle cloud is made out of.
* `pos`: The origin of the particle cloud.
* `horizontal_radius`: The horizontal (square) radius that the cloud appears from the origin.
* `height`: The height above the origin that the particle cloud appears.
* `size`: The size of the particle to spawn. Cosmetic only.
* `count`: The density of particles, defining how many particles should spawn **per block** of affected area.

## `/locate spore_sea`

An addition to the `/locate` command which can locate spore seas in the same dimension and allow for instant teleportation to that area.

* `/locate spore_sea <spore_type>`

