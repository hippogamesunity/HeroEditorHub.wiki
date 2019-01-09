In order to reduce memory usage and improve game performance sprites can be grouped into combined textures called Atlases. As well as our sprite collection is very large, we advise you to use packing features available in Unity: Sprite Packer and Sprite Atlas.

To enable Sprite Packer navigate to **Edit > Project Settings > Editor**.

1. Use Sprite Atlas instead Legacy Sprite Packer, it doesn't need Packing Tags, you create your own atlas and it will be referenced automatically as long as you enable it in editor settings. Just select Assets folder, right click and create a Sprite Atlas.
2. Assign sprites of folders to a Sprite Atlas.
3. When you create a Sprite Atlas, there will be a button named Pack Preview.
4. Sprite Atlas doesn't use sprite packing tag.

If you use Legacy Sprite Packer (which is not recommended) you should assign Packing Tag for all sprites. But don't worry, all our sprites have Packing Tag assigned.

More info:
- Legacy Sprite Packer: https://docs.unity3d.com/Manual/SpritePacker.html
- Sprite Atlas: https://docs.unity3d.com/Manual/SpriteAtlas.html
