Select Dummy/Animation from scene or Human.controller from Project window. Then open Window/Animator. You will see all our animations.
There are three layers: Upper, Lower and Head. Each of them are independent. It means you can play any animation available for each layers simultaneously.
On Parameters tab, you will see all parameters that control animation transitions.
Select each layer to see animation flow.
You can switch animations with the following ways:
1. Most simple way. Just call Character.Animator.Play. This will immediately play animation clip by its name, without any transition and smooth.
1. More advanced way. Call Character.Animator.CrossFade, this will fade the animation with name animation in over a period of time seconds and will fade other animations out.
1. However, the best way is to use animation parameters to control animation transitions. It can take time to learn animation parameters effects.
