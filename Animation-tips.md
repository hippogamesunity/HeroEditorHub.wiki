### How to play animations from code?
Just refer to `CharacterAnimation.cs` for code examples.

### How to edit and create new animations?
We make all our animations with built-in Unity animation system. So you can edit them and create your own.
* You can find all animations in `HeroEditor/Common/Animation` folder
* `Human.controller` contains all animation states and transitions, you can open it with **Animator** windows
* Use **Animation** window to edit and create animations and transitions

Character animation has 2 layers: **Upper** and **Lower** (for upper and lower body animation). This allows you to play different combinations for upper and lower body animation. For example, we can play Slash while walking or Jab while running. You can see the full list of layers in **Layers** section of **Animation** window.

Most of animations have transitions from **Any State**. This means they can be played at any time when certain conditions are met. You can select any transition and see its' conditions. Conditions use **Parameters**, so you can see the full list of parameters in **Parameters** section of **Animation** window.