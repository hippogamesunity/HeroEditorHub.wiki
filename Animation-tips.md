### How to play animations from code?
Just refer to `CharacterAnimation.cs` for code examples

### How to edit and create new animations?
We make all our animations with built-in Unity animation system. So you can edit them and create your own.
* You can find all animations in `HeroEditor/Common/Animation` folder
* `Human.controller` contains all animation states and transitions, you can open it with **Animator** windows
* Use **Animation** window to edit and create animations and transitions

Select _Dummy/Animation_ from the main scene or _Human.controller_ from _Project_ window. Then open _Window/Animator_. You will see all our animations.
There are 2 layers: Upper and Lower. Each of them is independent. It means you can play any animation available for each layer simultaneously.
On _Parameters_ tab, you will see all parameters that control animation transitions.
Select each layer to see the animation flow.
You can switch animations with the following ways:
1. The most simple way. Just call _Character.Animator.Play_. This will immediately play an animation clip by its' name, without any transition and smooth.
1. More advanced way. Call _Character.Animator.CrossFade_, this will fade a new animation in over a period of time seconds and will fade other animations out.
1. However, the best way is to use animation parameters to control animation transitions. It can take time to learn animation parameters and their effects.