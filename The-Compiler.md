The compiler, projectCompiler.exe, is the main compiler program for this project. The main menu has the following options:
* Compile the X2UP or a Project Mod
   * This is the main compiler feature. It allows you to build the X2UP for any consoles, as well as any of the available package mods.
* Compile a Specific Character Mod
   * This feature allows you to compile a specific individual character mod for individual release. This supports all consoles. It works on base game characters, X2UP characters, characters in any package mods, and characters that are completely solo
* Update Files
   * This feature updates files to different destination sources:
     * Playable character files to the NPCs they share files with
     * NPC files to maps that they use
     * NPC files to any [special variants](https://github.com/EthanReed517/XML2-Ultimate-Patch/wiki/NPC-Variant-Information) they use
     * Data entries to the data files
   * This feature also validates the compileInfo.xml file and other files for that asset.
   * This feature is also automatically run before compiling.
* Set up a compileInfo.xml File
   * This feature is used to set up a compileInfo.xml file for an asset. The compileInfo.xml file tells the compiler the important information about the character.
   * If an asset doesn't have a compileInfo.xml file, this gives the option to create a new one. If an asset has a compileInfo.xml file, this gives the option to update it.
   * During the update process, the compileInfo.xml file is also validated, and any errors can be corrected.
* Set up a New Asset Folder
   * This feature is used to set up a folder for a new asset:
     * A new folder will be set up for the asset, as well as sub-folders for the console assets.
     * An option to decompile assets for each console will be given.
     * Blank data file entries will be set up for the asset if needed.
     * Upon completion of the folder setup, a compileInfo.xml file will be set up. 
* Decompile sounds
   * This is a feature that was going to be implemented to decompile sound files. However, it's not going to be used right now, because we decided that it's not needed. The feature is going to stay in place though, just so that I don't lose the code that I worked on in case it's needed again.
* Exit
   * This feature is used to exit the compiler.