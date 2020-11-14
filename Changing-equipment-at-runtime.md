Yes, it's possible! Moreover, it's pretty simple =)

1. **SpriteCollection** is now ScriptableObject located in Resources. You can simply access it by SpriteCollection.Instances["FantasyHeroes"].
2. Refer to RuntimeSetup.cs. You'll need a reference to Character.

> var armorSprites = HeroEditor.Common.SpriteCollection.Instances["FantasyHeroes"].Armor.Single(i => i.Name == "CardinalArmor" && i.Collection == "SpellMasters").Sprites;