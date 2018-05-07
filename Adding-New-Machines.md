Adding new machines is pretty straight forward. All that is required to create a new machine is that is must be registered with the Machine Manager.

You can do this 2 ways. One, Implement the `IMachineSettings` interface and Settlers will detect it and load it automatically. Two, make a mod callback to call the registration yourself. 

### Example:
```csharp
[ModLoader.ModCallback(ModLoader.EModCallbackType.AfterAddingBaseTypes, GameLoader.NAMESPACE + ".Items.Machines.Miner.RegisterMachines")]
public static void RegisterMachines(Dictionary<string, ItemTypesServer.ItemTypeRaw> items)
{
    MachineManager.RegisterMachineType(nameof(Miner), new MachineManager.MachineSettings(nameof(Miner), Item.ItemIndex, Repair, MachineManager.Refuel, Reload, DoWork, 10, 4, 5, 4));
}
```

The register has 2 parameters, the string name identifier of the machine, and the machines settings. 

1. The string identifier must be unique. They can override existing machines if you wish to replace any default/existing machines.
2. The machine settings is a object that holds the callbacks for the machines and the machines various cool downs.

### Machine Settings Object
Note: the checking of times MUST be done in the callbacks. The machine manager will call the DoWork every second for example but it is up to you to use the WorkTime property to regulate its do work loop. These time properties are for the icons above the machinist's head.

|Property|Description|
|---|---|
|name|The name of the machine. must match the string identifier from the machine registration.|
|MachineType|Machinists will only repair machines with the MachineType of MECHANICAL. Can be anything in case the maninist is extended into another class. See [here](https://github.com/JBurlison/Pandaros.Settlers/wiki/Extending-the-Machinist-Job-to-do-more-like-become-an-animal-farmer) for more information.|
|itemIndex|The item index of the machine. This is gotten from the ItemTypesServer.ItemTypeRaw on the AfterAddingBaseTypes callback.|
|RepairTime|Time in seconds it takes for the Machinist to repair the machine|
|RefuelTime|Time in seconds it takes for the Machinist to refuel the machine|
|ReloadTime|Time in seconds it takes for the Machinist to reload the machine|
|RepairAudio|The audio clip collection key to play when a machine is being repaired. [Defaults to Pandaros.Settlers.HammerAudio](https://github.com/JBurlison/Pandaros.Settlers/blob/master/Pandaros.Settlers/Pandaros.Settlers/Audio/audioFiles.json)|
|RefuelAudio|The audio clip collection key to play when a machine is being refueled. [Defaults to Pandaros.Settlers.ReloadingAudio](https://github.com/JBurlison/Pandaros.Settlers/blob/master/Pandaros.Settlers/Pandaros.Settlers/Audio/audioFiles.json)|
|ReloadAudio|The audio clip collection key to play when a machine is being reloaded. [Defaults to Pandaros.Settlers.ReloadingAudio](https://github.com/JBurlison/Pandaros.Settlers/blob/master/Pandaros.Settlers/Pandaros.Settlers/Audio/audioFiles.json)|
|WorkTime|Time in seconds between the machines DoWork |
|repair|A method with the following parameters: Players.Player, MachineState and a return type of ushort. The return type is the item icon to display on the machinist when they are repairing the machine. The return type must be added to Jobs.MachinistJob.OkStatus list if the returned ushort does not signify an item is missing. Otherwise, the machinist will show the item with a red slash in it, indicating to the player that they are missing the required item to repair the machine.|
|refuel|A method with the following parameters: Players.Player, MachineState and a return type of ushort. The return type is the item icon to display on the machinist when they are refueling the machine. The return type must be added to Jobs.MachinistJob.OkStatus list if the returned ushort does not signify an item is missing. Otherwise, the machinist will show the item with a red slash in it, indicating to the player that they are missing the required item to refuel the machine.|
|reload|A method with the following parameters: Players.Player, MachineState and a return type of ushort. The return type is the item icon to display on the machinist when they are reloading the machine. The return type must be added to Jobs.MachinistJob.OkStatus list if the returned ushort does not signify an item is missing. Otherwise, the machinist will show the item with a red slash in it, indicating to the player that they are missing the required item to reload the machine.|


### MachineState
The machine state object holds the state of any given machine that is currently placed in the world. This DOES NOT persist through picking a machine up and putting it back down as all the machines are pooled in the stockpile and you cannot identify them.

#### Static Properties
|Property|Description|
|---|---|
|MAX_DURABILITY|Dictionary with the key being the Players.Player object and the value of a float. The default is 1f. this can be increased by research.|
|MAX_FUEL|Dictionary with the key being the Players.Player object and the value of a float. The default is 1f. this can be increased by research.|
|MAX_LOAD|Dictionary with the key being the Players.Player object and the value of a float. The default is 1f. this can be increased by research.|

#### Properties
|Property|Type|Description|
|---|---|---|
|Position|Vector3Int|The position of the machine.|
|Durability|float|The current durability of the machine.|
|Fuel|float|The current fuel of the machine.|
|Load|float|The current load (such as ammo) of the machine.|
|MachineType|string|The MachineSettings.Name. These match. They help map to each other.|
|Owner|Players.Player|The player that owns the machine|
|NextTimeForWork|double|The next time to DoWork. Based off Time.SecondsSinceStartDouble + MachineSettings.WorkTime|
|Machinist|MachinistJob|The machinist that is currently working on the machine. This is null when no machinist is working on it.|
|MachineSettings|IMachineSettings|The settings for the machine.|
|TempValues|BoxedDictionary|Temp values used for the duration of the process. Same dictionary that is used in Player.TempValues and NPC.TempValues.|

Example Usage:
https://github.com/JBurlison/Pandaros.Settlers/blob/master/Pandaros.Settlers/Pandaros.Settlers/Items/Machines/Miner.cs
