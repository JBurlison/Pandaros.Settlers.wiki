You can Extend the machinist job to look like anything you want really! For this we will use an animal farmer. The first step we need to do is create a class for our farmer.

```csharp
public class MyAnimalGuy : MachinistJob
    {
        public override List<string> MachineTypes { get; set; } = new List<string>() { "Animlz" }; // this can be whatever you want

        public override NPCType NPCType => base.NPCType; // replace with your own

        public override string NPCTypeKey => base.NPCTypeKey;// replace with your own
    }
```

In this example we are overriding Machine types, NPC Type and NPC Key. The Machine types