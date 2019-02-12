Yes, it's possible! Moreover, it's pretty simple =)

1. Copy **SpriteCollection** object from our scene to your scene
2. Let's assume that your script already has assigned properties **SpriteCollection** and **Character** (simply make links to the instances of **SpriteCollection** and **Character** as public properties of your script)
3. Refer to **ExampleScripts/ChangingEquipment.cs** for code examples as well as to **Character** methods, for example **Character.EquipMeleeWeapon**

Did you know **SpriteCollection** is a singleton? Just call **SpriteCollection.Instance**!

Example:
> var armorSprites = HeroEditor.Common.SpriteCollection.Instance.Armor.Single(i => i.Name == "CardinalArmor" && i.Collection == "SpellMasters").Sprites;