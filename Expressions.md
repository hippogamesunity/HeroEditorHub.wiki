There is a build-in enum [ExpressionType] with the following expressions: [Normal], [Angry], [Dead].
[Character] has [Expressions] section (properties).
[Character] has [ExpressionType] prorerty that controls characters' expression.
[Character] has [ExpressionNormal], [ExpressionAngry], [ExpressionDead] properties, each of them is a list of 3 sprites: eyebrows, eyes and mouth.

You can change these properties manually or with editor (from expressions section).

**But how does animation change expressions?** Animation simply calls animation event [SetExpression] with expression name. [AnimationEvents] script attached to character handles animation events and calls [SetExpression] on [Character].

**Can you change expressions manually?** Sure, simple call [SetExpression] on [Character].

**Why some expression sprites are null?** Yes, they can be null. In this case, a sprite from normal animation will be used.