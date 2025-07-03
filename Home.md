<p align="center">
  <img src="https://github.com/user-attachments/assets/c33e0af5-14e1-4475-91f1-71435260c49f">
</p>

**Worldsinger: A Cosmere Mod for Minecraft** is a Fabric 1.21.7 mod which endeavors to add worlds of the [Cosmere](https://coppermind.net/wiki/Cosmere), a fantasy universe by Brandon Sanderson, to Minecraft.

With the first release, you can explore the world of **Lumar** as seen in *Tress of the Emerald Sea*. See [[A Primer to Surviving on Lumar]] learn more about the challenges of this world.

# Getting Started

*Note: If you want a setup guide for earlier versions of the mod, see the revision history of this page.*

## Installing the Mod

To install the mod, you must first install [Fabric](https://fabricmc.net/use/installer/) for 1.21.7.

In addition, you will require the following library mods which should be placed in the mods folder. See [this guide](https://docs.fabricmc.net/players/installing-mods) for instructions on how to install mods.

* [Fabric API](https://modrinth.com/mod/fabric-api/versions?g=1.21.7) 0.128.2+1.21.7
* [SmartBrainLib Fabric](https://modrinth.com/mod/smartbrainlib/versions?g=1.21.7&l=fabric) 1.16.8 for Fabric 1.21.7
* [Geckolib](https://modrinth.com/mod/geckolib/versions?g=1.21.7&l=fabric) 5.2.0 for Fabric 1.21.7

Then, install the [Worldsinger](https://modrinth.com/project/worldsinger) mod in the same folder.

This mod is also compatible with [YACL](https://modrinth.com/mod/yacl/versions?l=fabric) and [ModMenu](https://modrinth.com/mod/modmenu/versions?l=fabric), but these mods are optional.

If you're having problems with installation, please make sure you have installed exactly the versions above! We are not responsible for testing other versions, though they may still work.

## Creating a World

There is currently no way to teleport between Lumar and vanilla dimensions without admin commands. To play a survival world in Lumar, the gamerule `worldsinger_startOnLumar` should be enabled. Enabling this gamerule will make the player spawn on a random island on Lumar, with no way to reach the other dimensions.

This gamerule can be enabled or disabled at any time as desired to change whether players normally spawn on Lumar or the Overworld.

> **Note**: Don't worry if you get a "Worlds using Experimental Settings are not supported" warning! Worldsinger uses custom dimensions which causes this message to appear. It will likely be hidden in future releases.

### Singleplayer

In the `Create New World` screen, go to the `More` tab then click `Gamerules`. Scroll to the bottom and enable the gamerule `Start on Lumar, the world of Tress and the Emerald Sea`.

We also recommend going to the `World` tab and enabling the Bonus Chest. When both the gamerule and this option are enabled, the Bonus Chest will start in Lumar and give the player useful starting gear to begin their journey! This can be useful since Lumar doesn't typically spawn with trees and normal sources of starting gear (though it is possible to play without the Bonus Chest).

### Multiplayer

Multiplayer worlds should follow similar steps to the singleplayer world. In addition, using the `--bonusChest` flag in your startup script will make a bonus chest appear in the world.

Note that the bonus chest only spawns on Lumar if the `worldsinger_startOnLumar` gamerule is enabled on world creation. We recommend setting the gamerules on initial world creation, then regenerating the world files to make sure the bonus chest appears in the right dimension.

## Playing with Worldsinger

If these settings are configured correctly, you should spawn on Lumar (possibly with a Bonus Chest nearby)! If you need to teleport to Lumar at any time, you can run `/execute in worldsinger:lumar run tp @s ~ ~ ~` as an admin.

Check out [[A Primer to Surviving on Lumar]] to learn more about survival in Lumar!