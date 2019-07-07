Welcome to the Pandaros.Settlers wiki!

### [Discord](https://discord.gg/XpeGvYW)

Note: Right clicking on a berry bush now gives you 2 berries to help you recover from a wipe of your colonists early game.

* [Configuration!](https://github.com/JBurlison/Pandaros.Settlers/wiki/Configuration-File)
* [Chat Commands!](https://github.com/JBurlison/Pandaros.Settlers/wiki/Chat-Commands)
* [Damage Types Matrix](https://github.com/JBurlison/Pandaros.Settlers/wiki/Damage-Matrix)

## Features!
* [Research!](https://github.com/JBurlison/Pandaros.Settlers/wiki/Research!)
* [Settlers!](https://github.com/JBurlison/Pandaros.Settlers/wiki/Settlers!)
* [Game Difficulties!](https://github.com/JBurlison/Pandaros.Settlers/wiki/Game-Difficulties!)
* [Builders Wand!](https://github.com/JBurlison/Pandaros.Settlers/wiki/Builders-Wand!)
* [Bosses!](https://github.com/JBurlison/Pandaros.Settlers/wiki/Bosses!)
* [Armor!](https://github.com/JBurlison/Pandaros.Settlers/wiki/Armor!)
* [Weapons!](https://github.com/JBurlison/Pandaros.Settlers/wiki/Weapons!)
* [Food!](https://github.com/JBurlison/Pandaros.Settlers/wiki/Food!)
* [Machines!](https://github.com/JBurlison/Pandaros.Settlers/wiki/Machines!)
* [Decorative Blocks!](https://github.com/JBurlison/Pandaros.Settlers/wiki/Decorative-Blocks)
* Trains
* Player Magic Items
* Mana Pumps, Pipes and Tanks
* Mana Powered Machines
* Mana Powered Propulsion Platform
* In game Wiki Help menu
* Colony Management Tool - Move jobs around, get information on each colonist and the player. Manage armor and weapons for players/colonists.
* Sounds! Tons of sounds, makes your colony feel active and alive!
* Item stats on toolips in Stockpile
* Colony founding date/time in colony menu
* Basic anti-grief that will not allow anyone not invited to your colony to change blocks in it.
* New ore types!

## Jobs!
* [Knights!](https://github.com/JBurlison/Pandaros.Settlers/wiki/Knights!)
* [Machinists!](https://github.com/JBurlison/Pandaros.Settlers/wiki/Machinists!) - maintains non mana machines
* [Apothecary!](https://github.com/JBurlison/Pandaros.Settlers/wiki/Apothecary!) - Crafts magical reagents and healing items that are used by you and your colonists.
* Train Conductor (for Propulsion Platform)
* Advanced Crafter - Crafts all kinds of machines
* Artificer - maintains mana machines 
* Sorcerer - crafts magical armor, weapons and player items
* Architect - Builds minecraft [schematics](https://www.minecraft-schematics.com/)

## Happiness!
* Happiness lowered when beds are too close
* Happiness lowered for 1 in game day when colonists are bought while settlers are enabled.
* Happiness lowered when there are not enough beds for settlers
* Happiness lowered when there are not enough jobs for settlers
* Guards attack slower when you do not have enough happiness

For [/loot item names](https://github.com/JBurlison/Pandaros.Settlers/blob/master/Pandaros.Settlers/Pandaros.Settlers/localization/en-US/en-US.json) they are under the types node!

## Auto Updater!
The mod will check Github once an hour for an update. The server console will notify you when a restart is required to apply the update. You may also use the /settlersversion command in game to check if there is a update or if the server restart is required.

## To install!
Head on over to [Releases](https://github.com/JBurlison/Pandaros.Settlers/releases) and grab the latest version.

unzip into mods folder in `Steam\steamapps\common\Colony Survival\gamedata\mods\`

The mod should be in `\Steam\steamapps\common\Colony Survival\gamedata\mods\Pandaros\Settlers\`

Alternatively, you can use the [Mod Manager](https://steamcommunity.com/app/366090/discussions/8/1700541698701730951/) 

##  Mod Extensions
To make a mod extension you must first create a C# mod project. You can find more information about how to do that [**Here!**](https://github.com/pipliz/ColonySurvival/wiki)

Once you have your project, you need to reference the latest Pandaros.Settlers.dll.
That's it! You are ready to go! Settlers will scan each mod for the extension and interface implementations and load them in as long as you have a valid Colony Survival mod.

Note: You do not have to register your IHappinessCause and IHappinessEffect, settlers will detect these and load them for you.

* [Extending the Roaming Job (Machinists type)](https://github.com/JBurlison/Pandaros.Settlers/wiki/Extending-the-Machinist-Job-to-do-more-like-become-an-animal-farmer)
* [Adding New Roaming Job Objectives](https://github.com/JBurlison/Pandaros.Settlers/wiki/Adding-New-Roaming-Job-Objectives)
* [Added New Bosses](https://github.com/JBurlison/Pandaros.Settlers/wiki/Adding-New-Bosses)
* [Adding Player Magic Items, Armor and Weapons in code](https://github.com/JBurlison/Pandaros.Settlers/wiki/Adding-Items-in-Code)
* [Multi-Tier Science](https://github.com/JBurlison/Pandaros.Settlers/wiki/Multi-Tier-Science)
* [Loot Tables](https://github.com/JBurlison/Pandaros.Settlers/wiki/Loot-Tables)
* [Custom Zombies](https://github.com/JBurlison/Pandaros.Settlers/wiki/Adding-Custom-Zombies)
* [Animated Objects](https://github.com/JBurlison/Pandaros.Settlers/wiki/Animated-Objects)

### JSON Extensions
* [Adding Functioning Doors](https://github.com/JBurlison/Pandaros.Settlers/wiki/Adding-Functioning-doors-to-JSON)
* [Adding Ore Layers](https://github.com/JBurlison/Pandaros.Settlers/wiki/Adding-Ore-Layers)
* [Adding Connected Blocks, Magic Items, Armor and Weapons](https://github.com/JBurlison/Pandaros.Settlers/wiki/Adding-Magic-Items,-Armor-and-Weapons) - Connected blocks system works similar to minecrafts stair/fence/track..etc.. where blocks auto change based on blocked placed next to them.
* [Help Menu/In Game Wiki](https://github.com/JBurlison/Pandaros.Settlers/wiki/Adding-in-game-Help-menu-for-your-mod-through-JSON)

### Other points of interest when extending Settlers!
Here are some other features you can use that have plenty of public methods and utilities like creating configuration settings and adding new science and research!
* [Logging](https://github.com/JBurlison/Pandaros.Settlers/blob/master/Pandaros.Settlers/Pandaros.Settlers/PandaLogger.cs#L62) - Check how creating a simple static class to write a full fledged file and console logger for your mod!
* [Chat](https://github.com/JBurlison/Pandaros.Settlers/blob/master/Pandaros.Settlers/Pandaros.Settlers/PandaChat.cs)
* [Configuration Class](https://github.com/JBurlison/Pandaros.Settlers/blob/master/Pandaros.Settlers/Pandaros.Settlers/Configuration.cs) - Similar to logging created a static class around the CSModConfiguration class to handle all of settlers configuration.
* [Player State and Configuration](https://github.com/JBurlison/Pandaros.Settlers/blob/master/Pandaros.Settlers/Pandaros.Settlers/Entities/PlayerState.cs)
* [Colony State and Configuration](https://github.com/JBurlison/Pandaros.Settlers/blob/master/Pandaros.Settlers/Pandaros.Settlers/Entities/ColonyState.cs)
* [Colonists Settlers Inventory, State and Configuration](https://github.com/JBurlison/Pandaros.Settlers/blob/master/Pandaros.Settlers/Pandaros.Settlers/Entities/SettlerInventory.cs)
* [Static Items](https://github.com/JBurlison/Pandaros.Settlers/blob/master/Pandaros.Settlers/Pandaros.Settlers/Items/StaticItems.cs) [See here for static Items](https://github.com/JBurlison/Pandaros.Settlers/wiki/Adding-Items-in-Code)
* [IOnTimedUpdate](https://github.com/JBurlison/Pandaros.Settlers/blob/master/Pandaros.Settlers/Pandaros.Settlers/Extender/IOnTimedUpdate.cs) - callback for set update times, like most other things in settlers, just implement the interface and settlers will cal lit.
