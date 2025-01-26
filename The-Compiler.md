The compiler, projectCompiler.exe, is the main compiler program for this project. The main menu has the following options:
* Compile the X2UP or a Project Mod
   * This is the main compiler feature. It allows you to build the X2UP for any consoles, as well as any of the available package mods.
* Compile a Specific Asset
   * This feature allows you to compile a specific individual asset for release or testing. This supports all consoles and all available assets that have been set up.
* Update Files
   * This feature updates files to different destination sources:
     * Playable character files to the NPCs they share files with
     * NPC files to maps that they use
     * NPC files to any [special variants](https://github.com/EthanReed517/XML2-Ultimate-Patch/wiki/NPC-Variant-Information) they use
     * Data entries to the data files
   * This feature assembles data entries into the resulting data files.
   * This feature also validates the compileInfo.xml file and other files for that asset.
   * This feature updates the console-style package .fb.xml files to the PC's .pkgb.xml files.
   * This feature is also automatically run before compiling.
* Update Files for a Specific Asset
   * This feature allows update operations for a specific asset rather than every asset.
* Set up a compileInfo.xml File
   * This feature is used to set up a compileInfo.xml file for an asset. The compileInfo.xml file tells the compiler the important information about the character.
   * If an asset doesn't have a compileInfo.xml file, this gives the option to create a new one. If an asset has a compileInfo.xml file, this gives the option to update it.
   * During the update process, the compileInfo.xml file is also validated, and any errors can be corrected.
* Set Up Assets
   * This feature is used to set up assets in a folder. It can be used to create a new folder or upload assets to an existing folder.
     * If a folder is new, this feature can be used to create the folder, set up its compileInfo.xml file, and upload files from the PC and consoles.
     * If a folder exists, this feature can be used to upload files from the PC and consoles, overwriting the existing assets.
* Exit
   * This feature is used to exit the compiler.