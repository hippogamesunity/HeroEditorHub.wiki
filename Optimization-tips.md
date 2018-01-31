* Enable Texture Compression for all sprites to minimize build size
* Use Crunch Compression for all sprites to minimize build size
* Use Sprite Mode > Mesh Type = Tight because all sprites are 512x512 px and are not cropped
* Use Packing Tags for sprite groups to improve performance with Unity packer
* Refer to Unity docs for details about Texture Compression and Packing Tags
* Enable Unity packer for builds
* Set Sprite Mode > Extrude Edges = 2 or more if you have crop artefacts
