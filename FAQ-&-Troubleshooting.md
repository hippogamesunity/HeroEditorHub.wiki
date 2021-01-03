### No eyes in builds
Make sure you've set Auto Graphic API (Player Settings).

### Compatibility with LWRP (purple eyes)
After enabling LWRP you should fix all user shaders by replacing _"LightMode" = "ForwardBase"_ with _"RenderPipeline" = "LightweightPipeline"_ (update GrayPaint.shader). Refer to GrayPaintLWRP.shader (included, the same folder).

### The type or namespace name 'UI' does not exist in the namespace 'UnityEngine' (are you missing an assembly reference?)
Switch to IL2CPP and .NET 4.x from Build Settings and restart Unity.

### How to add new weapons, armors and other sprites?
[Adding custom arts](https://github.com/hippogamesunity/HeroEditorHub/wiki/Adding-custom-arts)

### How to play, edit and create new new animations?
[Animation tips](https://github.com/hippogamesunity/HeroEditorHub/wiki/Animation-tips)

### Does you editor support 4-direction characters?
No, our characters are 2-directions. But we have another asset [Fantasy Heroes: 4-Directional Character Editor](http://u3d.as/1xP7)!

### Where can I get new weapon effects?
You can find all required effects on the Asset Store!
I can advise you [Magic Arsenal](https://assetstore.unity.com/packages/vfx/particles/spells/magic-arsenal-20869) and  [Sci-Fi Arsenal](https://assetstore.unity.com/packages/vfx/particles/sci-fi-arsenal-60519) by Kenneth "Archanor" Foldal Moe as it fits perfectly with our weapons!

### Where can I get new weapon sounds?
Visit Unity Asset Store! Just search by keywords: weapon, firearm, gun, sounds, effects. Hope you'll find what you need!

### Do the sprites from Fantasy Heroes compatible with Military Heroes Editor?
Yes, they are fully compatible. You can simple copy weapons and equipment from FH to MH.

### Do the sprites from Military Heroes compatible with Fantasy Heroes Editor?
Yes, they are fully compatible. You can simple copy weapons and equipment from MH to FH.

### Why FH price is much more then MH and SFH?
Fantasy Heroes is our most popular asset, that's why it contains much more sprites. More artist's work results more high price, thanks for understanding.

### I've got some visible artefacts (gray squares, lines, outline)
Try to set camera's background color alfa to 0!