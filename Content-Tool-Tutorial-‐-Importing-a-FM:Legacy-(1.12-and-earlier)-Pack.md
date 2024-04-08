# Requirements
This tutorial depends on having the Tool setup in a Unity project and will use the **Flan's Mod Toolbox** panel.\
If you are missing this, you can find it [here](https://github.com/FlansMods/FlansModReloaded/wiki/Content-Tool-Tutorial-%E2%80%90-Setup).

# 1. Add Legacy Packs to Import Folder
Using the Flan's Mod Toolbox, select the Import tab.\
Click the "Open Import Folder" button to find the "Content Packs" folder, then drag and drop your content pack source folder in there.\
![image](https://github.com/FlansMods/FlansModReloaded/assets/854347/eb30b553-2684-4866-ae58-7353f139b327)\
The root folder should look like "{Unity Project}/Import/Content Packs/{your pack name}/..." and contain content folders such as "aaguns", "boxes", "bullets" and "assets".\
![image](https://github.com/FlansMods/FlansModReloaded/assets/854347/58245568-74c9-4e3e-9789-179c7bd83aa7)

Now go back to the Toolbox and click "Open Models Folder" to get to the "Java Models" folder.\
Place your java model package in this folder, making sure you copy over the **.java files, not compiled .class files**.\
The pack id is the old folder name of your java files, which used to be stored at "src/main/java/com/flansmod/{id}/".\
This should look like "{Unity Project}/Import/Java Models/{your pack id}/...".\
_Notably, the "src/main/java/com/flansmod/" part is ignored_.

# 2a. Mass Import the Pack
The first option is to import an entire 1.12 (or earlier) pack and have the tool auto-create both Definitions and Models.\
![image](https://github.com/FlansMods/FlansModReloaded/assets/854347/48300703-7bbb-4337-bf25-4fdf3086382b)\
Each pack has 3 main buttons
- Refresh: This calculates how many assets are in the source pack, and how many assets it will create when imported.
- Import (No Overwrite): This imports any new assets, but will not overwrite any assets you already imported.
- Import (Overwrite): This imports all assets in the pack, **overwriting anything already imported**.

![image](https://github.com/FlansMods/FlansModReloaded/assets/854347/e5e0062c-9c0a-42d1-a462-38416fe51ae0)\
To avoid a lot of lag in the Import tab, lots of data is left uncalculated until you click on the refresh button for each pack or subset of that pack. If you see "[?] Output Assets", this is because the data needs to be calculated manually.\
Also, when clicking any button that starts a long chain of operations, like a full pack import, a progress bar will be displayed.

Once the import process is complete, you will find your imported assets at "Assets/Content Packs/{your pack name}".\
There is also a "ContentPack" asset, called "{your pack name}.asset" at the root of that folder, which is where we will pick up for the next part of the tutorial.

# 2b. Import Models Only
You might not want to use data from old packs, or you might be exporting new models from Toolbox, BlockBench or similar programs.\
In this case, it is possible to import a specific model to a specific location, one at a time.\
To get to this mode, select the "Import Models" tab in the "Import" tab.\
![image](https://github.com/FlansMods/FlansModReloaded/assets/854347/9dff4784-59a9-42da-a0d9-4f4f88444190)\
Note: **You need a ContentPack asset as your target before you can import one of these.** See: TODO create content tutorial.\
Once you have a ContentPack to import into, select it from the dropdown on the right of your model namespace.

You will now be able to see where each model will be imported to by expanding the pack dropdown (triangle on the left side).\
Any models that already exist will have a red name as making a new import will overwrite the originals.\
![image](https://github.com/FlansMods/FlansModReloaded/assets/854347/65d528eb-5c62-44a8-bf42-460108e7aab0)\
Click on the import button and the Tool will create the model as a .prefab at the specified location.













