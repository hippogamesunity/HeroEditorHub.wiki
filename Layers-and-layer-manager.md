There is _LayerManager_ script attached to all Characters. It contains ordered character sprite list and handles sprite overlapping. All sprites have Sorting Layer as multiples of 5: 0, 5, 10, 15 and so on. That way we’ll be able to insert new layers in future.
If your character is moving by Z axis, then you’d better use Z coordinate for layers instead of Sorting Layer. _LayerManager_ will help you to switch your sprite order by Sorting Order or Z coordinate.

_Note: you'll probably have issues with hair masks when using Z coordinates for layers. Disable masks in this case._
