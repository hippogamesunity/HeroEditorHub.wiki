There is a build-in enum [ExpressionType] with the following expressions: [Normal], [Angry], [Dead].
[Character] has [Expressions] section (properties).
[Character] has [ExpressionType] prorerty that controls characters' expression.
[Character] has [ExpressionNormal], [ExpressionAngry], [ExpressionDead] properties, each of them is a list of 3 sprites for eyebrows, eyes and a mouth.

You can change these properties manually or with an editor (from expressions section).

**But how does the animation change the expressions?** The animation simply calls an animation event [SetExpression] with an expression name. [AnimationEvents] script attached to a character handles all animation events and calls [SetExpression] on [Character].

**Can I change the expressions manually?** Sure, simple call [SetExpression] on [Character].

**Why some expression sprites are null?** Yes, they can be null. In this case, a sprite from [ExpressionNormal] will be used.