Yes, it's possible! Moreover, it's pretty simple =)

1. **SpriteCollection** is now a **ScriptableObject** located in Resources. You can simply access it by SpriteCollection.Instances["FantasyHeroes"].
2. Refer to RuntimeSetup.cs. You'll need a reference to Character. Using it you can call **EquipArmor("BanditArmor", "Common")** where "BanditArmor" is armor name and "Common" is collection name.

And here is an example of how to find sprites in SpriteCollection:
> var armorSprites = HeroEditor.Common.SpriteCollection.Instances["FantasyHeroes"].Armor.Single(i => i.Name == "CardinalArmor" && i.Collection == "SpellMasters").Sprites;