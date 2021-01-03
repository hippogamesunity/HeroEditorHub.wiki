When you have multiple charactes on a scene they may become overlapped. To handle the correct order of different character's parts you can use 2 solutions:
- use **Sorting Layer**. Each **Sprite Renderer** has **Sorting Layer** and **Order in Layer**. Each character has **Sorting Group** attached to **Body**.
- use **Z-coordinate** if your world is 3D.

There is **LayerManager** script attached to all characters which can help you to manage the correct order. It contains ordered sprite list and handles sprite overlapping. All sprites have **Sorting Layer/Order in Layer** as multiples of 5: 0, 5, 10, 15 and so on. That way we’ll be able to insert new layers in future. There is also **Sorting Group** attached to **Body**. **LayerManager** has a property with **Sorting Group**. You can also handle overlapping with UI using **Sorting Group**.

If your character is moving by Z axis, then you’d better use Z coordinate for layers instead of Sorting Layer. **LayerManager** will help you to switch your sprite order by Sorting Order or Z coordinate. Just view it in **Inspector** and find **Set order** buttons.

_Note: you'll probably have issues with hair masks when using Z coordinates for layers. Disable masks in this case._
