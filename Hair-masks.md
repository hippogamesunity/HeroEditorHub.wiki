Hair mask is attached to _Hair_ sprite renderer. It is used to partially hide hair.
There are 3 types of masks defined in _HairMaskType_ enum:
* None - don't crop, show full hair sprite
* HelmetMask - use helmet mask if exists, sprite will be visible outside the mask
* HeadMask - use common head mask, sprite will be visible inside head outline only

Helmet masks are located in HelmetMasks folder. When you equip a helmet, linked helmet mask will be automatically added to hair sprite (if exists).
