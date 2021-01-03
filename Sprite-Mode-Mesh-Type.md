Looks like Unity UI system doesn't support **Mesh Type = Tight** (according to this [thread](https://forum.unity.com/threads/tight-packing-in-sprite-atlas-issue.701582/)).

That's why all sprites have **Mesh Type = Tight**, but all icons have **Mesh Type = Full Rect**.
If you're planning to use sprites for UI, set them **Mesh Type = Full Rect** (use our tool `Window/Hero Editor/Sprite Import Settings`).