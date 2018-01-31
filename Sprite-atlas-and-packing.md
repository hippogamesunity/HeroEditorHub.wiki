In order to reduce memory usage and improve game performance sprites can be grouped into combined textures called Atlases. As well as our sprite collection is very large, we advise you to use packing features available in Unity 2017: Sprite Packer and Sprite Atlas.

It is preferred to use Legacy Sprite Packer, read more here: https://docs.unity3d.com/Manual/SpritePacker.html

Alternatively, you can use Sprite Atlas, read more here: https://docs.unity3d.com/Manual/SpriteAtlas.html

When using Sprite Atlas, please:
* group sprites and make sure that each atlas size is no more than 2048x2048 to avoid issues on different platforms. Use different packing tags: Weapon, Armor, Shield and so on.
