# Requirements
This tutorial depends on having the Tool setup in a Unity project and will use the **Flan's Mod Toolbox** panel.\
If you are missing this, you can find it [here](https://github.com/FlansMods/FlansModReloaded/wiki/Content-Tool-Tutorial-%E2%80%90-Setup).

# 1. Add Legacy Packs to Import Folder
Using the Flan's Mod Toolbox, select the Import tab.\
Click the "Open Import Folder" button to find the "Content Packs" folder, then drag and drop your content pack source folder in there.\
![image](https://github.com/FlansMods/FlansModReloaded/assets/854347/eb30b553-2684-4866-ae58-7353f139b327)\
The root folder should look like "<Unity Project>/Import/Content Packs/<your pack name>/..." and contain content folders such as "aaguns", "boxes", "bullets" and "assets".\
![image](https://github.com/FlansMods/FlansModReloaded/assets/854347/58245568-74c9-4e3e-9789-179c7bd83aa7)\

Now go back to the Toolbox and click "Open Models Folder" to get to the "Java Models" folder.\
Place your java model package in this folder, making sure you copy over the **.java files, not compiled .class files**.\
The pack id is the old folder name of your java files, which used to be stored at "src/main/java/com/flansmod/<id>/".\
This should look like "<Unity Project>/Import/Java Models/<your pack id>/...".\
_Notably, the "src/main/java/com/flansmod/" part is ignored_.\

# 2a. Mass Import the Pack
The first option is to import an entire 1.12 (or earlier) pack and have the tool auto-create both Definitions and Models.\
![image](https://github.com/FlansMods/FlansModReloaded/assets/854347/48300703-7bbb-4337-bf25-4fdf3086382b)\
Each pack has 3 main buttons\
- Refresh: This calculates how many assets are in the source pack, and how many assets it will create when imported.
- Import (No Overwrite): This imports any new assets, but will not overwrite any assets you already imported.
- Import (Overwrite): This imports all assets in the pack, overwriting anything already imported.
![image](https://github.com/FlansMods/FlansModReloaded/assets/854347/e5e0062c-9c0a-42d1-a462-38416fe51ae0)\
To avoid a lot of lag in the Import tab, lots of data is left uncalculated until you click on the refresh button for each pack or subset of that pack.\
Also, when clicking any button that starts a long chain of operations, like a full pack import, a progress bar will be displayed.\










