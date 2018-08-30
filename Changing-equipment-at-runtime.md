1. Copy [SpriteCollection] object from our scene to your scene
2. Let's assume that your script already has assigned properties [SpriteCollection] and [Character] (simply make links to the instances of [SpriteCollection] and [Character] as public properties of your script)
3. Set [Character] sprites:
>Character.Shield = SpriteCollection.Shield[0].Sprite;

>Character.PrimaryMeleeWeapon = SpriteCollection.MeleeWeapon1H[0].Sprite;
>Character.WeaponType = WeaponType.Melee1H; // Don't forget to set correct weapon type!

>Character.Armor = SpriteCollection.Armor.Single(i => i.Name == "Hunter").Sprites; // Use LINQ

>Character.Helmet = SpriteCollection.Helmet.Single(i => i.Name == "Cap").Sprite;
>Character.HelmetMask = SpriteCollection.HelmetMask.Single(i => i.Name == "Cap").Sprite;
>Character.HairMaskType = HairMaskType.HelmetMask; // None, HelmetMask, HeadMask

>Character.PrimaryMeleeWeaponTrailRenderer.sprite = SpriteCollection.MeleeWeaponTrail1H[0].Sprite; // Set trail

4. Call [Initialize]:
> Character.Initialize();
5. Alternatively you can set the sprites directly:
> Character.ShieldRenderer.sprite = SpriteCollection.Shield[0].Sprite;


_Tip: you can associate your equipment items with [SpriteCollection] by Name or by Id. Those properties can be also used to store your character data._