This page covers all operations related to characters in the XML2 Ultimate Patch.
* If setting up a completely new character, follow "Setting Up Character Folders," "Setting Up a CompileInfo.xml File," and "Modifying Character Files."
* If converting a character from the older X2UP compilers to the new style, follow "Setting Up a CompileInfo.xml File" and "Converting Old-Style Characters."
* If updating an existing character, follow "Setting Up a CompileInfo.xml File" (if needed) and "Modifying Character Files."
* After making any changes to a character, follow "Updating Character Files."
* If compiling an individual character mod for release, follow "Compiling Individual Characters."
# Setting Up Character Folders
The compiler has built-in functionality to set up a character folder for you. This is only needed when first setting up a new character. If a character already has a folder, this step can be skipped.
1. To begin, double click on projectCompiler.exe.
2. Using the arrow keys, navigate to the option that says "Set Up a New Asset Folder" and press Enter.
3. Using the arrow keys, navigate to the option for "Playable Character" and press Enter.
4. Press Enter to advance to the setup process.

Now, follow along with the setup process.
1. You'll be asked for the name of the character's folder. Type any name that makes sense for the character and then press Enter. Usually, this is the display name for the character, unless a specific descriptor is needed. The character's name will automatically be capitalized in title case.
If a folder with this name already exists, you will be asked to pick a different name. This process is only needed for new characters, not existing characters, so don't continue if the character already has a folder. 
   * Magneto's could be "Magneto."
   * Beast, despite his internal name being "Beast_Hero," could have his folder simply called "Beast," because playable character folders are separate from NPC folders.
   * The PSP-exclusive version of Cable could be called "Cable (PSP)" to make him distinct from the main version of Cable that will ship with the base game.
2. You'll be asked which consoles the character is on. This list can be navigated with the arrow keys. Press the Space button to select an option, and then Enter after you've picked all the options that you want for the character.
3. For each console that you've picked, you'll be asked if you want to decompile assets for that console. 
   1. Type Y or Enter to do so, or N to skip this step. There currently isn't an option to do this later, so choose to do this step if the character has files available.
   2. If you choose to do this option, you'll next be given the option to enter a file path. You can copy a path from file explorer and paste it here with right click. The necessary path differs per console:
     * For the PC: 
       1. Enter a path to the PC game files, or a mod's extracted files. Press Enter after entering it.
       2. The program will confirm that a `packages\generated\characters` folder exists in this path. If not, you'll be asked to re-enter the file path.
       3. You'll be asked to enter the character's internal name. Type it and press Enter. This will help locate their packages.
       4. You'll be asked to enter the character's 2- or 3-digit character number. Type it and press Enter. This will help locate their packages.
       5. The program will search for any packages using that internal name and number, as well as the `(internal name)_xml.pkgb` package.
       6. Each package will be decompiled and searched through. The files in the package will be searched through and then copied to the character's folder in the X2UP.
       7. All packages will also be copied to the character's folder in the X2UP.
     * For other consoles:
       1. Get all fb packages for the playable character from `packages\generated\characters` in `assetsfb.wad` and place them in a folder somewhere.
         * Pick only the playable character packages. This is any `(internal name)_(skin number).fb`, `(internal name)_(skin number)_nc.fb`, and `(internal name)_xml.fb` files. Do not pick any NPC or map packages.
       2. Enter the path to this folder in the program and then press Enter.
       3. The program will verify that there are `.fb` files in the entered folder. If not, you'll be asked to enter the path again.
       4. Each package will be extracted. All files be copied to the character's folder in the X2UP, and so will the .xml files for the package.
     * For PC and consoles, after all files have been copied, the data files will all be decompiled.
   3. After all files have been copied over and decompiled, the data files will be moved to the `1. Base Assets` folder.
     * If no console assets were decompiled, this step is skipped.
     * If assets for only one console were decompiled, then that console is automatically picked.
     * If assets for multiple consoles were decompiled, then you will be given the option for which console to use as the source for data files.
       * If you pick a specific console, then those files will be moved to the `1. Base Assets` folder, and all others will be deleted.
       * If you choose to skip this step, all data files will be kept, allowing you to evaluate them yourself and pick which to use later.
   4. Next, you'll be given the option to create empty data file entries for the character. Press Y or Enter to do so, or N to skip.
     * This is recommended, as it will give you the file with the correct name and format.
     * Only skip this step if the character will not have a data entry of that type.
   5. Lastly, you'll be walked through the process of setting up a compileInfo.xml. Proceed below to learn how to do that. 
# Setting Up a CompileInfo.xml File
x
# Converting Old Style Characters
x
# Modifying Character Files
x
# Updating Character Files
x
# Compiling Individual Characters
x