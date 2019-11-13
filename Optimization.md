At first refer to Unity docs: [Sprite Atlas](https://docs.unity3d.com/Manual/class-SpriteAtlas.html) and [Batching](https://docs.unity3d.com/Manual/DrawCallBatching.html).

First steps:
- Enable Packing from Edit/Project Settings/Editor/Sprite Packer
- Create Sprite Atlas

This will put all you sprites to a single texture. This will greatly affect performane. If you have just a few characters, making a single large Sprite Atlas is a good idea.

Next steps:
- create a few Sprite Atlases, but keep them small (put only sprites you gonna use)
- make sure that Batch count is decreased (several sprite renderers are batched)

This will help if you have a lot of characters on the scene.
