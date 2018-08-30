Firearms are only supported in **Military Heroes** and **Sci-Fi Heroes**.
The mechanic is a little bit complicated now but I'm planning to improve it in future releases.

The first thing you should to look at is **FirearmCollection** script instance located under **Scripts** node. It contains the full list of all firearms with all parameters. The main params are **Fire Muzzle Prefab** and **Projectile Prefab**.

The second thing is **Firearm** script located under **CharacterScripts** scripts and attached any character (Pelvis/Torso/ArmR[1]/ForearmR/HandR/Firearm). There are also **FirearmFire** and **FirearmReload** scripts.

To set firearms from code you need to call **Character.BuildFirearms(...)** and pass a **FirearmParams** instance. You can get **FirearmParams** from **FirearmCollection** (which is a singleton accessible by **FirearmCollection.Instance**).