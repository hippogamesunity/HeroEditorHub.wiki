_GrayPaint_ is our custom shader. It is designed to change the color of only "gray" image areas.

Materials based on GrayPaint shader have additional parameters:
- _Saturation Bound_ determines what pixels can be considered as "gray" (0.25 by default)
- _Color Multiplier_ is color multiplier (1 by default)
- _Inverse_ will inverse shader effect (all non "gray" pixels will be colorized)