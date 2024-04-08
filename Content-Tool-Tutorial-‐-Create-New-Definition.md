# Requirements
- [Content Tool Tutorial - Setup](https://github.com/FlansMods/FlansModReloaded/wiki/Content-Tool-Tutorial-%E2%80%90-Setup).
- [Content Tool Tutorial - Create a New Pack](https://github.com/FlansMods/FlansModReloaded/wiki/Content-Tool-Tutorial-%E2%80%90-Create-a-New-Pack).

# Create a Unity .asset
Open your Unity Project.\
Open the Project window (Ctrl+5).\
Navigate to "Assets\Content Packs\{your pack id}\".\
Depending on the type of content you want to make, create or enter the approriate subfolder, such as "guns", "attachments" or "magazines".\
Right-click in the folder and select "Create -> Flans Mod -> GunDefinition" or whichever definition type you want to make.\
![image](https://github.com/FlansMods/FlansModReloaded/assets/854347/6e429695-25e1-4790-a1b5-32037cd04980)\
Name the gun, using [Minecraft ID naming conventions](https://fabricmc.net/wiki/tutorial:terms#mod_id).

# Edit the Definition
Left-click on your new {definition_id}.asset you made.\
This should open the Inspector window in Unity.\
From here, you can change all the variables for this definition.\
Some things will be strings, some numbers, and some arrays, where you can add any number of child objects.\
For help with the Unity inspector, you can check out [Explore the Unity Editor](https://learn.unity.com/tutorial/explore-the-unity-editor-1#).

_At present, default Definitions have NO data in them, this means that guns won't fire and vehicles won't do anything. Templates and wizards are coming soon. As a workaround, you can get a copy of another pack and duplicate assets from there with Ctrl+D._

# Definition Specifics
| Type              | Guide                   |
|-------------------|-------------------------|
| Attachments | [Creating Content - Attachments](https://github.com/FlansMods/FlansModReloaded/wiki/Creating-Content-%E2%80%90-Attachments)|
| Bullets | [Creating Content - Bullets](https://github.com/FlansMods/FlansModReloaded/wiki/Creating-Content-%E2%80%90-Bullets)|
| Guns | [Creating Content - Guns](https://github.com/FlansMods/FlansModReloaded/wiki/Creating-Content-%E2%80%90-Guns)|
| Magazines | [Creating Content - Magazines](https://github.com/FlansMods/FlansModReloaded/wiki/Creating-Content-%E2%80%90-Magazines)|
| Materials | [Creating Content - Materials](https://github.com/FlansMods/FlansModReloaded/wiki/Creating-Content-%E2%80%90-Materials)|
| NPCs | [Creating Content - NPCs](https://github.com/FlansMods/FlansModReloaded/wiki/Creating-Content-%E2%80%90-NPCs)|
| Parts | [Creating Content - Parts](https://github.com/FlansMods/FlansModReloaded/wiki/Creating-Content-%E2%80%90-Parts)|
| Traits | [Creating Content - Traits](https://github.com/FlansMods/FlansModReloaded/wiki/Creating-Content-%E2%80%90-Traits)|


