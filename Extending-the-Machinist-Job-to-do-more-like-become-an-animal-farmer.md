You can Extend the machinist job to look like anything you want really! For this example we will use an animal farmer. The first step we need to do is create a class for our farmer.


### Step 1
Create the job:
```csharp
public class MyAnimalGuy : MachinistJob
{
    public override List<string> MachineTypes { get; set; } = new List<string>() { "Animlz" }; // this can be whatever you want

    public override NPCType NPCType => base.NPCType; // replace with your own

    public override string NPCTypeKey => base.NPCTypeKey;// replace with your own
}
```

In this example we are overriding Machine types, NPC Type and NPC Key. The Machine type is defined in the [Machines Settings](https://github.com/JBurlison/Pandaros.Settlers/wiki/Adding-New-Machines#machine-settings-object). A Machinist will only repair machines that match it. So, if we are going to make a animal farmer we can use this to define all the animals he can take care of.

NPCType is used in the game to define the name and shirt color of the Job.
NPCTypeKey is the full name and used in the creation of the NPCType.

### Step 2 
Create the jobs register class and get them a bench!
```csharp
    [ModLoader.ModManager]
    public static class MyAnimalGuyRegister
    {
        public static string JOB_NAME = "My.Mod.MyAnimalGuy";
        public static string JOB_ITEM_KEY = "My.Mod.MyAnimalGuyBench";
        public static string JOB_RECIPE = JOB_ITEM_KEY + ".recipe";

        [ModLoader.ModCallback(ModLoader.EModCallbackType.AfterItemTypesDefined, "My.Mod.MyAnimalGuy.RegisterJobs")]
        [ModLoader.ModCallbackProvidesFor("pipliz.apiprovider.jobs.resolvetypes")]
        public static void RegisterJobs()
        {
            BlockJobManagerTracker.Register<MyAnimalGuy>(JOB_ITEM_KEY);
        }

        [ModLoader.ModCallback(ModLoader.EModCallbackType.AfterSelectedWorld, "My.Mod.MyAnimalGuy.AddTextures"), ModLoader.ModCallbackProvidesFor("pipliz.server.registertexturemappingtextures")]
        public static void AddTextures()
        {
            var textureMapping = new ItemTypesServer.TextureMapping(new JSONNode());
            textureMapping.AlbedoPath = "MyAnimalGuyBenchTop.png";
            textureMapping.NormalPath = "MyAnimalGuyBenchTop.png";
            textureMapping.HeightPath = "MyAnimalGuyBenchTop.png";

            ItemTypesServer.SetTextureMapping("MyAnimalGuyBenchTop", textureMapping);
        }

        [ModLoader.ModCallback(ModLoader.EModCallbackType.AfterAddingBaseTypes, "My.Mod.MyAnimalGuy.AfterAddingBaseTypes")]
        public static void AfterAddingBaseTypes(Dictionary<string, ItemTypesServer.ItemTypeRaw> itemTypes)
        {
            var item = new JSONNode()
              .SetAs("icon", "MyAnimalGuyBench.png")
              .SetAs("onPlaceAudio", "stonePlace")
              .SetAs("onRemoveAudio", "stoneDelete")
              .SetAs("sideall", "stonebricks")
              .SetAs("sidey+", "MyAnimalGuyBenchTop")
              .SetAs("npcLimit", 0);

            JSONNode categories = new JSONNode(NodeType.Array);
            categories.AddToArray(new JSONNode("job"));
            item.SetAs("categories", categories);

            itemTypes.Add(JOB_ITEM_KEY, new ItemTypesServer.ItemTypeRaw(JOB_ITEM_KEY, item));
        }

        [ModLoader.ModCallback(ModLoader.EModCallbackType.AfterWorldLoad, GameLoader.NAMESPACE + ".Jobs.Machinist.AfterWorldLoad")]
        public static void AfterWorldLoad()
        {
            var gold = new InventoryItem(BuiltinBlocks.BronzeIngot, 2);
            var iron = new InventoryItem(BuiltinBlocks.IronWrought, 2);
            var tools = new InventoryItem(BuiltinBlocks.CopperTools, 1);
            var stone = new InventoryItem(BuiltinBlocks.StoneBricks, 4);

            var recipe = new Recipe(JOB_RECIPE,
                    new List<InventoryItem>() { gold, tools, stone, iron },
                    new InventoryItem(JOB_ITEM_KEY, 1), 2);
            

            RecipePlayer.AddOptionalRecipe(recipe);
            RecipeStorage.AddOptionalLimitTypeRecipe(Items.ItemFactory.JOB_CRAFTER, recipe);
        }
    }
```

### Step 3
Use the [adding new machines](https://github.com/JBurlison/Pandaros.Settlers/wiki/Adding-New-Machines) page to create your farm and make sure you set your MachineSettings.Machine types up properly so your farmer can repair them!