The configuration file is located here by default:

    C:\Program Files (x86)\Steam\steamapps\common\Colony Survival\gamedata\savegames\*WORLD-NAME*\Pandaros.Settlers.json


Note: you must start the mod at least once for it to generate the configuration file.

The command /settlersconfig will reload the configuration file.

## Settings
|Setting|Default Value|Description|
|---|---|---|
|DifficutlyCanBeChanged|true|Allows players on the server to set their own difficulty, otherwise uses DefaultDifficulty|
|DefaultDifficulty|Medium|The name of the default difficulty new players of the server will start on|
|MinDifficulty|Normal|Minimum difficulty a player is allowed to set. This is the lowest of the difficulties Rank attribute|
|OfflineColonies|true|When true, Colonists will be active and alive when players are offline. When false, after a player logs off a server, their colonists are saved and then removed until they log back on. **The \archive command can be used to clear existing colonies when this setting is false**|
|TeleportPadsRequireMachinists|false|When set to false, the teleport pads will not require maintenance from a machinist.|
|TeleportPadCooldown|15|Cool down time between uses of the teleport pads for each player. Prevents being "bounced" between 2 pads uncontrollably.|
|MinBossSpawnTimeSeconds|900|Minimum time in seconds between boss spawns.|
|MaxBossSpawnTimeSeconds|1800|Maximum time in seconds between boss spawns.|
|MaxBossHP_Hoarder|6000|Maximum boss HP for Hoarder boss.|
|MaxBossHP_Juggernaut|10000|Maximum boss HP for Juggernaut boss.|
|MaxBossHP_ZombieQueen|6000|Maximum boss HP for Zombie Queen boss.|
|BossesCanBeDisabled|true|disables the /bosses on/off command on the server|
|MinColonistsCountForBosses|15|The minimum number of colonists required to get a boss spawn event| 

Note: Boss HP is based on number of colonists. See [Difficulties](https://github.com/JBurlison/Pandaros.Settlers/wiki/Game-Difficulties!)

## Difficulty Settings:
|Setting|Description|
|---|---|
|Name|Display Name of the difficulty|
|Rank|Rank from lowest being the easiest difficulty, and higher numbers being harder difficulties|
|FoodMultiplier|A float based food multiplier. Makes colonists eat more food. 1.25 for example would be 125%|
|MachineThreashHold|The threashhold for machines repair/refuel and reload. It will add this number to the default threshold of 1.00 (100%). The higher the threshold the less often machines need to be maintained. a negative number will make machines need to be maintained more often.|
|MonsterDamageReduction|A float based flat damage reduction for all monsters. 0.35 for example would be 35% reduction|
|MonsterDamage|A flat damage increase to monster attacks.|
|ZombieQueenTargetTeleportHp|The first HP target when the Zombie queen teleports a Zobmie.|
|BossHPPerColonist|The amount of HP a boss has per colonist.|
|ZombieQueenTargetTeleportCooldownSeconds|Time between teleportations in seconds from the Zombie Queen|

