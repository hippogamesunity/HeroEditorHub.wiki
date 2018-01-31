Hair mask is attached to _Hair_ sprite renderer. It is used to partially hide hair.
There are 3 types of masks defined in _HairMaskType_ enum:
* _None_ - don't crop, show full hair sprite
* _HelmetMask_ - use helmet mask if exists, hair sprite will be visible outside the mask
* _HeadMask_ - use common head mask, hair sprite will be visible inside head outline only

Helmet masks are located in HelmetMasks folder. When you equip a helmet, linked helmet mask will be automatically added to hair sprite (if exists).
