**SpriteCollection** is an object that contains the full lists of all items in editor. Items are data containers of **SpriteGroupEntry** type, they contains Name, Collection name and Sprite (or Sprites in case of multiple sprites).

**SpriteCollection** is a singleton, this means you can access it in runtime like **SpriteCollection.Instance**.

**SpriteCollection** performs auto refresh with **OnPostprocessAllAssets** callback. You can manually refresh **SpriteCollection** by pressing **Refresh** button on it. You can also enable debug logging by selecting **Logging** checkbox.

**SpriteCollection** is also responsible for generating melee weapon trails (as they can't be generated in runtime and should be generated in editor mode). To generate melee weapon trails manually just press **Update melee weapon trails** button on **SpriteCollection**