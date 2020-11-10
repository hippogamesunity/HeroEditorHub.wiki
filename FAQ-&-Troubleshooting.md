### The type or namespace name 'UI' does not exist in the namespace 'UnityEngine' (are you missing an assembly reference?)
Switch to IL2CPP and .NET 4.x from Build Settings and restart Unity.

### No eyes in builds
Make sure you've set Auto Graphic API (Player Settings).

### Compatibility with LWRP (purple eyes)
After enabling LWRP you should fix all user shaders by replacing _"LightMode" = "ForwardBase"_ with _"RenderPipeline" = "LightweightPipeline"_ (update GrayPaint.shader). Refer to GrayPaintLWRP.shader (included, the same folder).

### I've got issues after upgrading to PRO
1. Reload active scene
2. Please select [SpriteCollection] and press [Refresh] button
3. If it doesn't help, simply remove [Basic] version and reimport [PRO] version

### How can I add new weapons, armors and other sprites?
1. Create new sprite, you can use any our sprite as sample
2. Set the same sprite settings (and spritesheet for multiple sprites). You can use our script [Window/Hero Editor/Copy Sprite Layout]
3. Make sure SpriteCollection object contains your sprite
4. If your sprite if firearm then add its params to FirearmCollection object
5. Run and test!

### How can I add new animations?
We use Unity built-in animation system to create animations. So it's realy ease to create your own and modify ours!
1. Select Character/Animation object
2. Open Animation window
3. Create/modify animation clip
4. Go to Animator window
5. Handle animation layer, transitions and parameters

### Does you editor support 4-direction characters?
No, our characters are 2-directions.

### Where can I get new weapon effects?
You can find all required effects on the Asset Store!
We can advise you [Sci-Fi Arsenal] by Kenneth "Archanor" Foldal Moe: https://www.assetstore.unity3d.com/en/#!/content/60519 as it fits perfectly with our weapons!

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