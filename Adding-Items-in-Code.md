# Basic Items
To adding items in code is very simple. Just inherit from the CSType class and override the properties you wish to implement. Don't worry about registering the item or anything, Settlers uses reflection to find all items by inheritance and will handle all the registering for you.

```csharp
    public class Adamantine : CSType
    {
        public static string NAME = "Pandaros.Settlers.AutoLoad.Adamantine";
        public override string name { get; set; } = NAME;
        public override int? maxStackSize => 600;
        public override bool? isPlaceable => false;
        public override string icon { get; set; } = GameLoader.ICON_PATH + "Adamantine.png";
        public override List<string> categories { get; set; } = new List<string>()
        {
            "ingredient",
            "Adamantine"
        };
    }
```

I wont go over any existing properties that the base game provides for types but there are new ones that Settlers introduces. 

### ItemRarity
ItemRarity serves no function in game, it is merely adds tool tip text to display how rare an item is. 
```csharp
    public enum ItemRarity
    {
        Common = 0,
        Uncommon = 1,
        Rare = 2,
        Artifact = 3
    }
```
### StaticItem