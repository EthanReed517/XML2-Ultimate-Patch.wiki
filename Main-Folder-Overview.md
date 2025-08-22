# Folder Structure
This is an overview of the main folders in the project.

<details>
<summary>Expand to see summary</summary>

- `0. Ready Files`: This contains the files that were compiled most recently and are ready for release. This folder is set to be ignored by GitHub, so you'll only have a local copy. Before compiling, the existing version of this folder will get deleted, and then it'll get remade.
- `0. Screenshots`: This folder contains screenshots for the project. They're added to this folder manually.
- `0. Skins Source Files`: This folder contains the source files for skins. They're added to this folder manually.
- `0. Sounds - Out of x_voice`: This folder contains any character `name_m.zss` sound files designed to support voice packs. These are added to this folder manually. 
- `1. Playable Characters`: This folder contains one folder for each playable character in the X2UP or package mods, or any solo playable characters being developed in the X2UP workspace (if applicable).
   - For specific information on playable characters folders, see [their page](https://github.com/EthanReed517/XML2-Ultimate-Patch/wiki/Playable-Characters).
- `1. System Characters`: A folder for Defaultman. He's the only "system character". I separated him out just to allow for him to have a less complicated compileInfo file.
   - For specific information on System Characters, see [their page](https://github.com/EthanReed517/XML2-Ultimate-Patch/wiki/System-Characters).
- `2. NPCs`: This folder contains one folder for each NPC in the X2UP. 
   - For specific information on NPCs, see [their page](https://github.com/EthanReed517/XML2-Ultimate-Patch/wiki/NPCs).
- `3. General Data Files`: This folder contains one folder for each common data file that is either loose in the data folder, made up of character-specific entries, or found in multiple packages.
   - For specific information on General Data Files, see [their page](https://github.com/EthanReed517/XML2-Ultimate-Patch/wiki/General-Data-Files).
- `3. General Models`: This folder contains one folder for each custom model that's found in multiple maps or menus but doesn't come from a character.
- `4. Menus`: This folder contains one folder for each in-game menu. The folders are named after the menu package's name. This includes the permanent pacakge.
   - For specific information on Menus, see [their page](https://github.com/EthanReed517/XML2-Ultimate-Patch/wiki/Menus).
- `5. Maps`: This folder contains one folder for each in-game map. The folders are named after the map's map/package name.
   - For specific information on Maps, see [their page](https://github.com/EthanReed517/XML2-Ultimate-Patch/wiki/Maps).
- `6. General Sounds`: This folder contains any common sound files (`x_voice.zss` and `x_common.zsm`).
- `9. Misc Loose Files`: This folder contains any loose files that don't have a home elsewhere, like the updated exe for the PC version.
- `paths.ini`: A personal file where you can set up default paths for certain operations. For information on how to set this file up, see "Setting Up the `paths.ini` File", below. This file is listed in the `.gitignore` file, so it won't be saved to GitHub.
- `projectCompiler.exe`: The main compiler for the project. See [The Compiler](https://github.com/EthanReed517/XML2-Ultimate-Patch/wiki/The-Compiler) for more information.
- `settings.ini`: The compiler's settings. These shouldn't be changed unless a new package mod needs to be added.

</details>

# Differences Between New and Old Folder Structure
The folder structure has changed slightly from older versions of the compiler. Here's what's different:

<details>
<summary>Expand to see differences</summary>

- `0. Compilers`, `0. Partial Build General Compilers`, `0. Standard Operating Procedures`, `0. Templates`, `0. Update Scripts`, and `0. Utilities` are no longer used. 
- `1. System Characters` is a new folder for defaultman to separate him from playable characters.
- Folders in `2. NPCs` are now named after the NPC's internal name.
- `3. General Data Files` no longer contains the permanent packages, and they're now in the Menus.
- Folders in `4. Menus` are now named after the menu's package name.
- Folders in `5. Maps` are now named after the map's map/package name, and are no longer in folders for the acts.
- Most sounds no longer have a separate folder, although common sounds are now in `6. General Sounds` instead of `8. Sounds`. 
   - "Out of x_voice" sounds are now in `0. Sounds - Out of x_voice` instead of `7. Sounds - Out of x_voice`
- Screenshots are now in `0. Screenshots` instead of `10. Screenshots`. 

</details>

# Setting Up the `paths.ini` File
`paths.ini` is a file that stores pre-populated paths to speed up operations.

<details>
<summary>Expand to see differences</summary>

First, create a file called `paths.ini` in the main folder. The contents should look like this:
```ini
[settings]
pcFiles=C:\Games\Activision\X-Men Legends 2
fbFiles=C:\Users\ethan\Desktop\FB Files
mo2Folder=C:\Users\ethan\Desktop\Marvel Mods\Mod Organizer 2\XML2\mods\XML2 Ultimate Patch Alpha 0.5.0
```

The values are as follows:
* The value for `pcFiles` is the folder where your XML2 game is installed. 
* The value for `fbFiles` is any folder where you want to store FB files when uploading files.
   * Within this folder, you can create folders for each console (`GameCube`, `PS2`, `PSP`, or `Xbox`). Within each folder, the relevant console-specific FB file(s) can be placed prior to uploading that specific asset.
* The value for `mo2Folder` is any folder where you want to send files after compiling them for the PC. 

Any of these values can instead be `None` if you don't want to pre-populate them.

</details>